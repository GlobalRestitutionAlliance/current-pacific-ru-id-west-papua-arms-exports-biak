# GOVERNANCE - Current-Events Foundation Repo (Russia)

## Track Isolation
This repository belongs to the **current-events track (Track B)** of the Global Restitution Alliance. Naming contract v1 (`<track>-<continent>-<offending-nation>-<location>-<event>`, lowercase hyphenated) is defined in `GlobalRestitutionAlliance/ops-meta-repo-registry`. It is strictly separate from the historical/reparations track (Track A).

**Theater isolation (inherited hard rule):** Indonesian-administered West Papua and the independent State of Papua New Guinea are distinct jurisdictions. This repo's PNG-theater items are explicitly labeled `PNG THEATER` and must never be conflated with West Papua items in any citation, filing, or summary.

## Offending-Nation & Provenance (owner directive 2026-12-18)
- Offending-nation slot: `RU` - the main culprit for this repo's scope: Russia-linked entities documented in the West Papua dossier (claims `RU-01..06`).
- Created by the per-nation split of `moana-melanesia-us-id-west-papua-december-2026-unrest-master-litigation`. Migrated in: actor register `00_Master_Knowledge_Base/actors/russia.md`; actors-registry rows; pipeline capture rows. **Claim IDs are stable** - the US repo's `claim_register.md` keeps pointer rows; IDs are never reused or renumbered.
- The December 2026 unrest chronology, casualties, security-response, and international-response documents remain in the US repo (the anchoring current event); this repo references them as context.

## Custodial Roles
- **Evidence Custodian:** `03_Evidentiary_Exhibits/` (captures, CITATION_INDEX (RU-WP-00XX prefix), Immutable_Ledger, hash integrity).
- **Knowledge Custodian:** `00_Master_Knowledge_Base/` (register + registry; every fact citation-backed or explicitly *user-reported/unverified*).
- **Procedural Counsel:** `01_Pleadings_and_Complaints/`, `03_Motions_and_Briefs/`, `06_Trial_and_Appellate_Prep/`.
- **Discovery Custodian:** `02_Discovery_and_Evidentiary/`.
- **Strategy/Red-Team:** `05_Strategic_Doctrines_and_Red_Team/`.
- **Pipeline Operator:** `pipeline/`.

## Verification Protocol (non-negotiable)
1. Every factual assertion must cite a locally hashed capture (`RU-WP-00XX`) or be explicitly labeled *user-reported/unverified* (`[U]`); allegations by named parties carry `[A]`.
2. Capture statuses: `NOT_STARTED` -> `MISSING_NEEDS_SOURCE_URL` / `BLOCKED` -> `CAPTURED_PENDING_REVIEW` -> `INDEXED_PENDING_REVIEW` -> `AUTHENTICATED_PENDING_REVIEW` -> `VERIFIED`.
3. `VERIFIED` requires (a) a local hashed source artifact and (b) human/legal sign-off. Automated capture alone never yields `VERIFIED`.
4. No fabricated citations, docket IDs, record-group IDs, amounts, or authenticated-evidence claims - ever.
5. Docket monitoring: none yet; register here when a forum is selected.

## Auth Discipline
- Pushes use the `GlobalRestitutionAlliance` account only; GRA-only authorship (author AND committer) enforced and verified post-push.
- Persistent `GH_TOKEN`/`GITHUB_TOKEN` user-level env overrides are prohibited.