# StrontiumLedger — Internal Compliance Notes
## DO NOT SHARE OUTSIDE OF CORE TEAM. seriously. Benedikt, I'm looking at you.

Last updated: 2026-05-28 (someone remind me to update this before the June inspection)
Maintained by: Orsolya Fekete + whoever drew the short straw this quarter

---

## Background / Why This Document Exists

We got three findings from the NRC site visit in October 2025. None of them are "we're losing Sr-90," relax. Two are paperwork findings, one is a legitimate gap in our transport window logging that we are *actively* working on (see JIRA-441). This doc is the internal truth. The formal corrective action plan lives in `/compliance/CAP_2025_NRC_findings.pdf` and has been through legal review. This doc has NOT been through legal review. Keep it that way — it's more honest.

---

## 10 CFR 35 — Medical Use of Byproduct Material

### What we track
- Authorized users (AU list) last reconciled: 2026-03-11. Needs to happen quarterly, Benedikt keeps pushing it. prochaine fois I'm setting a calendar block that he physically cannot decline.
- Dosimetry records: we're compliant. Barely. The Q4 2025 badge returns were late because the courier (initials: T.M., you know who) forgot to pick up from the satellite clinic two Fridays in a row.
- Sr-90 ophthalmic applicator calibration logs — these are current. I re-did the entire spreadsheet in February after I found out Radovan had been copy-pasting values from November into December. Radovan, if you read this, please don't do that again.

### Open items
- [ ] Written directive retention: we have everything since 2019, the 2018 Q3 records are "in boxes" somewhere in the basement according to Petra. Needs physical verification before June 15.
- [ ] RSO continuing ed credits — Orsolya is 2 CE credits short for the rolling 24-month period. This is KNOWN. Being addressed. (yes I know, I know)
- [ ] AU license amendment for the new clinic at Váci utca — submitted 2026-02-01, still pending NRC acknowledgment. Tracking under CR-2291.

---

## 10 CFR 71 — Packaging and Transportation of Radioactive Material

This is where October's real finding lives. Ugh.

### Finding #3 (the bad one)
The NRC inspector found that our transport window logs for Type A packages were not being countersigned within the required timeframe in approximately 14% of shipments between January–September 2025. The root cause is embarrassingly simple: the driver attestation form was a PDF that nobody could edit on mobile, so drivers were signing it retroactively at the end of shift. We knew this was happening. We did not document that we knew. That's the finding.

**Remediation status:**
- New form deployed (web-based, mobile-first) as of 2025-11-17. See `#441` in the tracker.
- Backfill audit complete for all 2025 shipments — nothing actually shipped out of window, the paperwork was just late. This is documented in the formal CAP.
- 90-day attestation re-training done for all drivers + logistics coordinators. Sign-off sheets in `/compliance/training/2025-Q4/`.
- 30-day and 90-day verification checks: both passed. Tadeusz ran the 90-day report, it's in the shared drive.

### Remaining gaps we haven't fully solved
- The Montreal office. They're still using the old PDF. I have sent four emails. QUATRE. Miroslava said she'd handle it after the holidays and it's now nearly summer. This needs to be escalated to department head level before June 5 or we're going to look stupid in the inspection.
- Rad shipment manifests vs. DOT 49 CFR alignment: we think we're fine but nobody has done a formal line-by-line comparison since 2023. Blocked on getting outside counsel time. Reference JIRA-8827, opened March 14, no movement.

---

## Findings Summary (NRC October 2025 Visit)

| # | Description | Severity | Formal Status | Internal Status |
|---|-------------|----------|---------------|-----------------|
| 1 | AU list not reconciled within quarterly window (35.27) | Green/Non-cited | Closed in CAP | Actually closed ✓ |
| 2 | Dosimetry badge return procedure undocumented (35.2432) | Green/Non-cited | Closed in CAP | Closed, but the T.M. situation could recur — watch it |
| 3 | Transport window countersignature delays (71.5 / DOT 172.204) | White (!) | Open in CAP | Mostly closed, Montreal still an issue |

Finding #3 being White is what's keeping me up at night. Literally. It's 2:06am and I'm writing compliance docs. La vie.

---

## Pre-Inspection Checklist (June 2026)

Run this two weeks out. Do not wait until the week before like we did last time (I'm sorry but also Benedikt you knew the date in January).

- [ ] Pull current AU list and verify against NRC license
- [ ] Confirm all transport manifests from past 12 months are countersigned on-time (run `scripts/manifest_audit.py --since 2025-06-01`)
- [ ] Physical inventory reconciliation — tag every source, no exceptions, yes including the ones in the cabinet that "never move"
- [ ] Dosimetry badge custody chain for last rolling 24 months
- [ ] Confirm Montreal is on the new system (THIS IS BLOCKING. RED ITEM.)
- [ ] Legal review of JIRA-8827 status — do we need a formal gap assessment on record?
- [ ] RSO CE credits — Orsolya (see above — will be resolved by June 1, stop asking)
- [ ] Emergency response procedure last tested: 2025-09-04. Need a tabletop before inspection. Scheduling is Radovan's job this time. Not mine.

---

## Notes on NRC Inspector Behavior (for institutional memory)

The October inspector (name withheld because I don't know if I'm allowed to write it down) was thorough, not adversarial. She spent 40 minutes specifically on the transport logs. She was not surprised by the mobile form issue — she had seen it at two other sites, apparently it's a known industry failure mode. If we get the same inspector in June, lead with the remediation story and the 90-day data. She responded well to data.

If we get a different inspector: I genuinely do not know. Petra has more experience with NRC interactions than anyone on the team, loop her in before the opening meeting.

---

## Appendix: Regulatory Refs We Keep Looking Up

- 10 CFR 35.27 — supervised individuals
- 10 CFR 35.2432 — records of dosimetry
- 10 CFR 71.5 — compliance with DOT requirements (this is the one that got us)
- 49 CFR 172.204 — shipper's certification
- NUREG-1556 Vol. 9 Rev. 3 — medical use licensing guidance. Bookmark it. Print it if you have to.

---

*If you're reading this and you're not on the core compliance team: how did you get this file? Please close it and talk to Orsolya.*