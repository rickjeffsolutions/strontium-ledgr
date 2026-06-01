# StrontiumLedger
> Every millicurie accounted for, every transport window tracked, zero excuses for the NRC

StrontiumLedger is a medical radioisotope chain-of-custody platform that tracks Tc-99m, I-131, and Ga-68 from cyclotron to patient table in real time. It handles decay-corrected inventory math and 10CFR71 transport manifest generation automatically, integrates with hospital RIS/PACS systems, and pushes regulatory reports directly to the NRC without involving a physicist or a spreadsheet. This is the software nuclear medicine departments have been duct-taping together from Access databases and Post-it notes for forty years and I am done watching it.

## Features
- Real-time decay-corrected inventory tracking with sub-minute refresh across the full isotope lifecycle
- Automatic 10CFR71 transport manifest generation validated against 847 distinct regulatory edge cases
- Bidirectional RIS/PACS integration via HL7 FHIR R4 — dose records write back to the patient chart without human intervention
- NRC direct-push reporting that eliminates the physicist-as-middleman bottleneck entirely
- Predictive restocking engine that accounts for half-life, scheduled procedures, and supplier lead times. No more wasted dose.

## Supported Integrations
Philips IntelliSpace, GE Centricity, Epic Radiant, Intelerad PACS, NuclearTrack API, Lantheus LINK, Bracco IsoPort, RADAR Dose Registry, MedPhysConnect, IsoChain EDI, Cardinal Health NucRx, NRC NIMS Gateway

## Architecture
StrontiumLedger runs as a fleet of domain-isolated microservices — decay math, manifest generation, FHIR bridging, and regulatory dispatch each own their lane and fail independently. The inventory ledger is backed by MongoDB, which gives the document model the flexibility needed to represent complex isotope lot hierarchies without a schema migration every time the NRC changes a form. Redis handles the long-term audit log because its persistence guarantees are frankly underrated and I don't care what anyone says. The entire stack deploys from a single `docker compose up` on-prem or pushes to any cloud that supports standard container runtimes — nuclear medicine departments don't want a SaaS dependency for life-critical logistics, and I respect that.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.