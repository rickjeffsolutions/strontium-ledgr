# Changelog

All notable changes to StrontiumLedger are noted here. I try to keep this up to date but honestly the releases come when they come.

---

## [2.4.1] - 2026-05-14

- Hotfix for the decay correction math that was silently mishandling Ga-68 half-life when a generator elution crossed midnight local time (#1337). This one was embarrassing. Thanks to the team at UCSF for catching it before it hit a manifest.
- Fixed NRC report submission failing with a cryptic 403 when the facility license number contained a hyphen. It always contained a hyphen. I have no idea how this passed QA.
- Minor fixes.

---

## [2.4.0] - 2026-04-02

- Added support for 10CFR71 Type B quantity thresholds on transport manifests — StrontiumLedger will now flag shipments that exceed limits automatically and block manifest generation until a supervisor acknowledges (#892). Probably should have been there from day one.
- Reworked the RIS/PACS integration layer to handle HL7 v2.5 sites that send malformed OBR segments, which is apparently most of them.
- Tc-99m inventory reconciliation now accounts for residual activity in the elution column rather than just writing it off as waste. Small numbers but they add up and QA keeps asking about it.
- Performance improvements.

---

## [2.3.0] - 2025-11-18

- I-131 therapy dose tracking now supports fractionated protocols. A few sites were doing creative things in the notes field to make it work before and I finally just built it properly (#441).
- Overhauled the chain-of-custody audit log viewer — filtering by isotope, technologist, and date range actually works now, and it exports to PDF without clipping the right column. The right column has always had the most important data in it.
- Cyclotron delivery manifests can now be pre-staged up to 72 hours before arrival so the receiving tech isn't doing data entry while also trying to not drop a hot vial.

---

## [2.2.3] - 2025-09-03

- Emergency patch for a race condition in the concurrent dose calibrator polling threads that could, under specific timing conditions, swap the displayed activity values between two open sessions. This was not good (#1021). If you are on any 2.2.x version prior to this please update immediately.
- Physicist sign-off workflow now correctly handles the case where the same physicist is listed as both the reviewing and authorizing user, which several smaller programs apparently do as a matter of routine.
- Minor fixes.