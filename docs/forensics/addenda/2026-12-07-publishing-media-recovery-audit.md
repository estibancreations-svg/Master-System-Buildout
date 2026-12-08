# Publishing & Media Studio forensic recovery audit — December 7, 2026

**Governed identity:** SYS-PUBLISH-001  
**Registry state:** SPECIFICATION_ONLY  
**Scope:** specifications, creative corpus, canon, rights/provenance, editorial/release gates, accessibility, routes, schema/RLS, Edge Functions, providers, CI, deployment and recovery.

## Evidence ladder

| Dimension | Result | Evidence boundary |
|---|---|---|
| Defined | Yes | The registry, Publishing specification and PUB-001 runbook define authority, canon, editorial gates, rights, accessibility, release and CMGIO handoff. |
| Implemented | Partial and fragmented | Creative-IP repositories, a retired VisionWeaver Prime book workspace and a VisionWeaver Studio book path exist. No independent SYS-PUBLISH-001 workspace or full domain implementation was found. |
| Connected | Not verified | No KDP, ISBN/metadata, EPUB/print, audiobook, podcast, storefront or distribution-evidence connector was found. |
| Runtime-verified | No | No authenticated publishing mission, current deployment/database binding, accessibility validation, distribution receipt or restore drill was demonstrated. |
| Production-certified | No | Required editorial, rights, provenance, accessibility and release gates are not enforced end to end. |

## Exact evidence

- [Publishing specification](https://github.com/estibancreations-svg/Master-System-Buildout/blob/6fe4d8a645ef9e0f21b0d775cb4fefe944d49907/02-SYSTEM-SPECIFICATIONS/Publishing-Media-Studio/README.md), blob 300d327fe1fd893562e797b6ed374be59a3f82ae.
- [PUB-001 runbook](https://github.com/estibancreations-svg/Master-System-Buildout/blob/6fe4d8a645ef9e0f21b0d775cb4fefe944d49907/07-DOCUMENTATION/Runbooks/PUB-001-BOOK-SERIES-PUBLICATION-TRANSMEDIA.md), blob 4f20375de47ad99b941571cba264a30954add969.
- [VisionWeaver Studio function](https://github.com/estibancreations-svg/MASTER_CEO_DASHBOARD/blob/5a5d039fb84107db2ecda56489d8193f13cde785/supabase/functions/visionweaver-studio/index.ts), blob 0f593ce1265221b54f993292afac301ae04b9613.
- [Prime foundation schema](https://github.com/estibancreations-svg/VisionWeaver-Prime/blob/8302cf28a722b94348859ed92d92162199e6928f/supabase/migrations/prime_01_foundation_schema_rls.sql), blob ac840bccfc3b222e640b02afb23eca1667dea3c4; [live-workspace migration](https://github.com/estibancreations-svg/VisionWeaver-Prime/blob/8302cf28a722b94348859ed92d92162199e6928f/supabase/migrations/prime_03_live_workspace.sql), blob c0887a0226d50926016c6b021ae70effe20bd1bb.
- [Prime retirement notice](https://github.com/estibancreations-svg/VisionWeaver-Prime/blob/8302cf28a722b94348859ed92d92162199e6928f/PRIME-RETIRED-2026-11-09.md), blob 7f1f1265515063bb06349df02774030eda75a5d7.
- Corpus repositories: [52 Books](https://github.com/estibancreations-svg/52-Books-in-52-Weeks), [Crossroads](https://github.com/estibancreations-svg/Crossroads-of-Identity), [This Is Your Life](https://github.com/estibancreations-svg/This-Is-Your-Life), [Content That Builds](https://github.com/estibancreations-svg/content-that-builds).

## F-40 — No independent executable Publishing product

**Severity: Critical for identity and release authority.** SYS-PUBLISH-001 is correctly separate and SPECIFICATION_ONLY. Dashboard navigation has no launch route. Prime contains Book Creation, Media Library and release concepts but is explicitly retired. The dashboard's book function belongs to VisionWeaver and does not implement the independent Publishing authority contract.

**Action:** establish a dedicated Publishing workspace/domain and governed handoffs from corpus and VisionWeaver to Publishing, then Publishing to CMGIO. Preserve all 18 identities.

## F-41 — AI book generation declares completion before required gates

**Severity: Critical — premature completion/publication risk.** VisionWeaver Studio asks a model for an outline, one sample chapter, cover prompt, audiobook direction and checklist, then marks the generation and book project complete. It does not require author approval, canon sync, editing, proofreading, accessibility, rights/provenance or final release evidence. Imported books are active chapter rows without equivalent gate state. This conflicts with PUB-001.

**Action:** use draft/package-ready, implement deterministic gate records, and block publish/release until evidence and CEO/author approval exist.

## F-42 — Schemas cannot prove edition, canon, rights, accessibility or release lineage

**Severity: High.** Prime uses generic projects/records/audit events, free-text rights_state and JSON. No dedicated work/series, manuscript edition, canon assertion, source fingerprint, contributor/right, license, editorial review, accessibility check, release candidate, distribution target or receipt entities were found. VisionWeaver imports chapters into scene JSON and accepts client metadata.

**Action:** normalize Publishing entities and immutable evidence; bind every derivative to an exact approved edition/chapter/scene; require hashes, authority, gate outcomes and receipts.

## F-43 — Corpus authority is fragmented and rights restrictions are not enforced

**Severity: High.** Crossroads and This Is Your Life keep source manuscripts/assets in Drive while GitHub holds indexes. The inspected trees do not provide hash-complete external manifests. 52 Books has unresolved pre-repository manuscript reconciliation. Content That Builds is co-owned, private, non-commercial and pre-release, requiring both co-creators' consent, but no automated release block was found.

**Action:** inventory every source with stable ID, hash, owner, authority, storage/recovery references; encode restricted and co-owner conditions as hard gates.

## F-44 — CI lacks publishing conformance tests

**Severity: High before release automation.** Creative repositories run generic integrity/syntax checks; Prime verifies its manifest/build. No EPUBCheck, print/PDF preflight, accessibility, ISBN/metadata, audio manifest/loudness, canon-diff, rights completeness, distributor sandbox or restore test was found.

**Action:** add exact-SHA format/evidence tests, negative release-block cases, authenticated staging and restore proof.

## F-45 — Deployment/recovery evidence conflicts with the hosting cutover

**Severity: High.** Prime points to Vercel but is retired. The enterprise directive retires Vercel January 1, 2027. No Render service, canonical Publishing URL, database binding, callback/CORS proof, rollback or recovery drill was found. VisionWeaver Studio still has Vercel-specific CORS defaults.

**Action:** bind exact commit, Render service, domain, Supabase project, secrets and rollback; run authenticated draft-to-release and restore tests. Keep production-certified false until receipts exist.

## Hash comparison and reconciliation

All 24 tracked repository trees were compared by path/blob SHA against the November 30 inventory. No source changed after that baseline outside the forensic branch's intentionally excluded inventory self-reference. Master-System-Buildout main had two November 30 cutover files absent from the forensic branch; this update reconciles them and records main commit 6fe4d8a645ef9e0f21b0d775cb4fefe944d49907 as a merge parent.

This tree/source audit does not prove Drive contents, live databases, credentials, deployments or runtime behavior.

## Next verification

1. Audit SYS-IAM-001 IAM / Self-Help next: providers, callbacks, roles, recovery, token/revocation, audit, CI, deployment and failure recovery.
2. Assign F-40–F-45 owners before connecting distributors.
3. Change book completion to draft/package-ready and enforce evidence-backed author, editorial, rights, accessibility and release gates.
4. Build a hash-complete external corpus/rights manifest.
5. Complete Render evidence before January 1, 2027.
6. Preserve all 18 identities and keep repository count separate.

No application, database, provider, credential, publishing or deployment mutation was performed. No production certification is claimed.
