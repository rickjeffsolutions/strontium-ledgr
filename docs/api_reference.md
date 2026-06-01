# StrontiumLedger REST API Reference

**Version:** 2.3.1 (last real update was 2.1.0, the changelog is lying, I'll fix it eventually)
**Base URL:** `https://api.strontiumledgr.io/v2`
**Auth:** Bearer token in `Authorization` header. Don't use API keys in query strings, yes I know the old docs said you could, they were wrong.

---

## Authentication

All endpoints require a valid bearer token issued from `/auth/token`. Tokens expire in 3600s. If you're getting 401s intermittently it might be the clock skew issue Benedikt found in March — add a 30s buffer on your refresh logic.

```
POST /auth/token
Content-Type: application/json

{
  "client_id": "your_client_id",
  "client_secret": "your_secret",
  "scope": "custody:read custody:write manifest:generate nrc:push"
}
```

Response:
```json
{
  "access_token": "eyJhb...",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

---

## Chain of Custody Endpoints

### GET /custody/chain/{isotope_lot_id}

Returns the full chain-of-custody for a given lot. This is the one the NRC auditors actually care about. Don't mess with the response schema here — see ticket #CR-1147.

**Path Parameters:**
| Parameter | Type | Description |
|---|---|---|
| `isotope_lot_id` | string | Unique lot identifier, format `SR90-YYYYMMDD-NNNN` |

**Query Parameters:**
| Parameter | Type | Default | Description |
|---|---|---|---|
| `include_transfers` | bool | true | Include all transfer events |
| `include_assays` | bool | false | Include assay measurement records |
| `from_date` | ISO8601 | null | Filter events after this date |
| `to_date` | ISO8601 | null | Filter events before this date |

**Example Request:**
```
GET /custody/chain/SR90-20240315-0042?include_assays=true
Authorization: Bearer eyJhb...
```

**Example Response:**
```json
{
  "lot_id": "SR90-20240315-0042",
  "isotope": "Sr-90",
  "total_activity_mCi": 847.3,
  "custody_events": [
    {
      "event_id": "evt_8x9qR2mP",
      "event_type": "ACQUISITION",
      "timestamp": "2024-03-15T08:22:11Z",
      "facility_from": null,
      "facility_to": "FAC-NW-004",
      "activity_mCi": 850.0,
      "authorized_by": "L. Ostrowski",
      "signature_hash": "sha256:a3f9c2..."
    },
    {
      "event_id": "evt_Kp3nV8wQ",
      "event_type": "TRANSFER",
      "timestamp": "2024-03-22T14:05:44Z",
      "facility_from": "FAC-NW-004",
      "facility_to": "FAC-SE-011",
      "activity_mCi": 847.3,
      "decay_correction_applied": true,
      "authorized_by": "M. Vasquez",
      "signature_hash": "sha256:c1e8b4..."
    }
  ],
  "current_custodian": "FAC-SE-011",
  "nrc_license_ref": "29-30578-01"
}
```

**Error Responses:**
- `404` — lot not found or you don't have access to it (we return the same code for both, this was a deliberate decision, fight me)
- `403` — your token scope is missing `custody:read`
- `410` — lot has been fully disposed/decommissioned

---

### POST /custody/transfer

Record a new transfer event. Both facilities must be registered in the system. The receiving facility's license must cover Sr-90 at the activity level being transferred — we validate this server-side and return 422 if it fails. Ask Yuki about the edge case with research exemptions, there's a known issue I haven't documented yet.

**Request Body:**
```json
{
  "lot_id": "SR90-20240315-0042",
  "from_facility": "FAC-NW-004",
  "to_facility": "FAC-SE-011",
  "activity_mCi": 847.3,
  "transport_window_start": "2024-03-22T12:00:00Z",
  "transport_window_end": "2024-03-22T18:00:00Z",
  "carrier_id": "TRANSCO-881",
  "authorized_by_user_id": "usr_LM9cP2",
  "notes": "expedited per protocol 7.3.b"
}
```

**Response:** `201 Created` with the new custody event object.

**Notes:**
- `activity_mCi` must account for decay since last measurement. We have a helper endpoint for this: `GET /decay/calculate`
- Transport windows cannot exceed 72 hours. NRC requirement. Don't ask for exceptions, the answer is no.
- If the carrier is a new entity you'll get a 422 asking you to register them first via `/carriers/register`

---

### DELETE /custody/transfer/{event_id}

Voids a transfer event. This does NOT delete it from the audit log — it marks it as voided with a reason. You cannot void events older than 24 hours without a supervisor override token. I know this is annoying. Blame 10 CFR Part 20.

**Path Parameters:**
| Parameter | Type | Description |
|---|---|---|
| `event_id` | string | The `event_id` from the custody event |

**Request Body:**
```json
{
  "reason": "data entry error — wrong receiving facility",
  "supervisor_override_token": null
}
```

---

## Manifest Generation

### POST /manifest/generate

Generates a shipping manifest. This hits like 4 different internal services and can be slow (up to 8s on a cold cache). Don't call this in a hot loop. Seriously. You'll get rate-limited at 10/min anyway but just... don't.

The PDF returned is compliant with NRC Form 540/541 requirements as of the 2022 revision. If you need the old format for some legacy reason talk to us directly.

**Request Body:**
```json
{
  "lot_id": "SR90-20240315-0042",
  "transfer_event_id": "evt_Kp3nV8wQ",
  "format": "pdf",
  "include_qr_code": true,
  "language": "en"
}
```

`format` accepts `pdf` or `json`. The `json` format is undocumented because it changes constantly — use at your own risk. Benedikt uses it internally but we don't guarantee stability.

**Response:** `200 OK`

For `pdf`: binary response with `Content-Type: application/pdf`
For `json`: structured manifest object (seriously, no SLA on this schema)

**Headers on response:**
```
X-Manifest-ID: mnf_9Xw2kR5
X-NRC-Form-Version: 540-2022
X-Generated-At: 2024-03-22T14:11:03Z
```

---

### GET /manifest/{manifest_id}

Retrieve a previously generated manifest. Manifests are cached for 90 days then purged. The audit record persists forever (or until we have a very bad day — TODO: document the disaster recovery guarantees here, ask Fatima).

---

## NRC Push Routes

> ⚠️ These endpoints are for certified integrations only. You need to have completed the NRC Electronic Reporting Agreement (ERA) process and have `nrc:push` scope. If you're trying to use these endpoints without going through that process, stop, go read 10 CFR 20.2108, then come back.

### POST /nrc/push/transfer-report

Pushes a completed transfer report to the NRC NMED system. We handle the EDI formatting and HTTPS transport requirements — you just send us the event ID.

**Request Body:**
```json
{
  "custody_event_id": "evt_Kp3nV8wQ",
  "reporting_facility_id": "FAC-NW-004",
  "confirm_accuracy": true
}
```

`confirm_accuracy: true` is required. If you're setting it to `true` without actually confirming accuracy you're committing a federal records violation. I'm not your lawyer but I'm just saying.

**Response:**
```json
{
  "push_id": "nrc_push_cX7mP9kQ",
  "nrc_acknowledgement_id": "NMED-2024-0322-88821",
  "submitted_at": "2024-03-22T14:15:09Z",
  "status": "ACCEPTED",
  "nrc_timestamp": "2024-03-22T14:15:11Z"
}
```

**Status values:** `ACCEPTED`, `PENDING` (NRC side delay, poll `/nrc/push/{push_id}/status`), `REJECTED` (see `rejection_reason` field, usually a license number mismatch)

---

### GET /nrc/push/{push_id}/status

Poll for push status. Poll interval should be no less than 30s. The NRC system has its own internal latency that we can't control — sometimes `PENDING` for 10+ minutes. This is not our fault. We have an SLA with them but it's... aspirational.

---

## Decay Calculator (Helper)

### GET /decay/calculate

Simple Sr-90 decay calculator endpoint. Useful before submitting transfer records.

**Query Parameters:**
| Parameter | Type | Description |
|---|---|---|
| `initial_activity_mCi` | float | Activity at reference date |
| `reference_date` | ISO8601 | Date of initial measurement |
| `target_date` | ISO8601 | Date to calculate activity at |

Sr-90 half-life used internally: **28.8 years** (10516.8 days). This is the IAEA value, not the old NBS one. If your numbers don't match it's because you're using the wrong half-life.

**Response:**
```json
{
  "initial_activity_mCi": 850.0,
  "reference_date": "2024-03-15",
  "target_date": "2024-03-22",
  "calculated_activity_mCi": 847.3,
  "decay_days": 7,
  "decay_fraction": 0.002683
}
```

---

## Rate Limits

| Endpoint Group | Requests/min |
|---|---|
| `/custody/*` | 60 |
| `/manifest/generate` | 10 |
| `/nrc/push/*` | 5 |
| `/decay/calculate` | 120 |

429 responses include a `Retry-After` header. Please respect it.

---

## Errors

All errors follow the same shape:

```json
{
  "error": "TRANSFER_WINDOW_EXCEEDED",
  "message": "Transport window duration 96h exceeds maximum 72h",
  "request_id": "req_Xp9mK2wR",
  "docs_url": "https://docs.strontiumledgr.io/errors/TRANSFER_WINDOW_EXCEEDED"
}
```

We try to have docs pages for every error code. We probably don't for all of them. Sorry. Open an issue if you find a missing one.

---

## Changelog

**2.3.1** — added `decay_correction_applied` field to custody events (it was always there on the backend, we just forgot to document it, noticed during the Q1 audit review)

**2.3.0** — NRC push routes moved from `/v2/reporting/nrc/` to `/v2/nrc/`. Old paths return 301 until end of year.

**2.1.0** — Initial public release of v2

---

*Questions: api-support@strontiumledgr.io. For NRC compliance questions specifically do not email that alias, contact compliance@strontiumledgr.io and CC Yuki.*