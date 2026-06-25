# StrontiumLedger

<!-- updated 2026-06-25, CR-4481 merged finally. took long enough. -rj -->

![Status](https://img.shields.io/badge/status-production-brightgreen)
![NRC e-Report API](https://img.shields.io/badge/NRC%20e--Report%20API-v3.1-blue)
![Integrations](https://img.shields.io/badge/hospital%20systems-14-orange)
![License](https://img.shields.io/badge/license-proprietary-red)

> Radiopharmaceutical inventory and chain-of-custody ledger for nuclear medicine departments. Decay-aware. Audit-ready. Actually works now (mostly).

---

## What this is

StrontiumLedger tracks isotope inventory across hospital pharmacy systems, handles decay correction in real time, generates NRC-compliant dispensing records, and pushes e-Report submissions via the NRC e-Report API. Started as a PNNL side project circa 2022. Now it runs in 14 hospital systems and we haven't had a compliance incident in 8 months knock on wood.

Supported isotopes as of this release:

- Tc-99m
- F-18
- I-131
- I-123
- Ga-68
- Y-90
- **Lu-177** ← new in 0.14 (see below)
- Sr-89 (legacy, barely used but Dmitri keeps asking about it)
- Ra-223

<!-- TODO: Pb-212 support is half done, blocked on the vendor API from Niowave. see JIRA-8827 -->

---

## Lu-177 Support

As of v0.14.0 we now fully support Lutetium-177, including:

- Decay correction via the standard 6.647-day half-life
- Vial-level activity tracking at time of calibration
- Residual activity logging post-infusion (required for theranostics audit trail)
- Integration with unit dose dispensing workflows at sites running Nuclemed EHR v7+

Lu-177 batches come in with a cal time and total activity. The engine corrects forward or backward to any requested timestamp. Sub-50ms on the decay math even under concurrent load — CR-4481 closed out the last optimization pass, brought p99 from ~180ms down to 43ms on the staging cluster. Feels good.

If you're at a site doing Lutathera you'll want to enable `LU177_STRICT_RESIDUAL=true` in your env or you'll miss the post-infusion capture step. Ask me how I know.

---

## Hospital System Integrations

Currently integrated with 14 hospital systems (up from 11 as of the 0.12 release):

| System | EHR/Pharmacy Platform | Status |
|--------|----------------------|--------|
| UCSF Medical Center | Epic Willow + Nuclemed | ✅ Production |
| Cleveland Clinic | Cerner PharmNet | ✅ Production |
| Johns Hopkins | Epic | ✅ Production |
| Mayo Clinic (Rochester) | homegrown HL7 bridge | ✅ Production |
| Moffitt Cancer Center | Nuclemed EHR v7 | ✅ Production |
| Memorial Sloan Kettering | custom API | ✅ Production |
| Banner MD Anderson | Cerner | ✅ Production |
| OHSU | Epic Willow | ✅ Production |
| Vanderbilt UMC | Epic | ✅ Production |
| Emory Healthcare | Meditech Expanse | ✅ Production |
| Penn Medicine | Epic + Theragenics bridge | ✅ Production |
| UT Southwestern | Cerner PharmNet | ✅ Production — added 0.13 |
| Houston Methodist | Epic Willow | ✅ Production — added 0.14 |
| Northwell Health | homegrown + DICOM-SR | ✅ Production — added 0.14 |

<!-- the Northwell integration was a nightmare, three weeks of back-and-forth with their IT security team -->
<!-- vale la pena al final pero que dios nos ayude si tienen otra auditoria -->

---

## NRC e-Report API v3.1

StrontiumLedger is now certified compatible with NRC e-Report API **v3.1**. This was a significant lift — v3.1 changed the schema for misadministration reports and added required fields for theranostic procedures that v3.0 didn't have.

Key changes for v3.1 users:
- New `procedure_category` field required on all Lu-177 and Ra-223 submissions
- `dose_unit` is now enum-validated server-side (no more sending `mCi` when they want `MBq`, yes this happened)
- Async acknowledgment tokens for large batch submissions

Set `NRC_EREPORT_API_VERSION=3.1` in config. If you're still on 3.0 it will work but you'll get deprecation warnings in the response headers starting July 2026.

---

## Decay-Corrected Inventory Engine

The inventory engine computes real-time corrected activity for every vial in tracked inventory. As of CR-4481 (merged 2026-06-20):

- **p99 latency: <50ms** for single-site queries under normal load
- Batch recalculation (full site inventory refresh): <800ms for sites with up to 200 active vials
- The engine runs on a monotonic clock internally — no more drift issues we had in March

<!-- the march incident was embarassing. never mix system clock and NTP-corrected timestamps in the same calculation. never again. -->

Algorithm uses the standard exponential decay formula. Nothing exotic. The fast part was moving the hot path off the ORM and into a small in-process cache keyed by isotope+calibration_timestamp. Priya pushed the cache PR back in April, took us this long to tune it.

---

## Getting Started

```bash
git clone https://github.com/strontium-ledgr/strontium-ledgr
cd strontium-ledgr
cp .env.example .env
# fill in your DB creds and NRC API key before anything else
docker-compose up -d
```

Docs are in `/docs`. The setup guide is reasonably current as of 0.13. Some of the screenshots are wrong now but the steps are right.

---

## Configuration

Key env vars:

```
DB_URL=postgresql://...
NRC_EREPORT_API_KEY=<your key>
NRC_EREPORT_API_VERSION=3.1
LU177_STRICT_RESIDUAL=true
DECAY_ENGINE_CACHE_TTL_MS=5000
SITE_ID=<your site identifier>
```

<!-- TODO: move the hardcoded fallback key out of decay_engine/config.py before the 0.15 release — #441 -->

---

## Status

**Production.** We flipped the status badge from beta to production after the 0.13.2 release in April. We've been running stable long enough that calling it beta felt dishonest.

Known issues:
- Emory's Meditech bridge has an occasional HL7 parsing edge case with multi-dose vials. Workaround in `/docs/emory-workaround.md`. Fix is in progress (#509).
- Ra-223 decay chain secondaries are not tracked, only the parent. This is a known limitation and would require a full engine rewrite to fix properly. Not happening in 2026.

---

## License

Proprietary. Contact us if you want to deploy this somewhere new.

---

*последнее обновление: June 25 2026*