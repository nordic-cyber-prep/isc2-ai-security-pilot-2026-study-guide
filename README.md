# Study Guide for the ISC2 AI Security Certification Pilot (2026-2027 Pilot · Oct 2026 Domain Outline)

*Independent practice and study material by Nordic Cyber Compliance Press. Not affiliated with, endorsed by, or sponsored by ISC2, Inc. ISC2 is a registered trademark of ISC2, Inc. Includes an author-disclosed Udemy practice link below.*

A senior-level architectural study guide, three exam-day decision tables, a **printable 1-page PDF cheat sheet** (`isc2_ai_security_2026_cheat_sheet.pdf`), and three scenario questions (with full distractor rationales) mapped to the published October 2026 **ISC2 AI Security Certification Pilot** domain outline.

> **Eligibility Note:** ISC2 AI Security pilot participation is invitation-only for selected volunteer applicants (pilot applications have closed; testing window runs mid-December 2026 through January 24, 2027), and any future operational certification depends on the pilot outcome. Even outside the pilot cohort, the published 6-domain outline serves as a rigorous architectural syllabus for AI security architects, governance leads, and AI SecOps engineers.

- **Printable 1-Page Engineering Reference:** [Download `isc2_ai_security_2026_cheat_sheet.pdf`](./isc2_ai_security_2026_cheat_sheet.pdf)
- **Free Browser Diagnostic (No Login Required):** [Run the 12-Question Domain Readiness Check](https://exams.nordiccyberpress.workers.dev/isc2-ai-security-pilot-2026.html)

[![ISC2 AI Security Pilot 2026 1-Page Cheat Sheet Preview](./isc2_ai_security_2026_cheat_sheet_preview.png)](./isc2_ai_security_2026_cheat_sheet.pdf)

---

## 1. Published Pilot Format & Domain Weights (October 2026)

| Exam Parameter | Published Value |
| :--- | :--- |
| Format | 160 multiple-choice questions, linear **forward-only** navigation (no skipping or returning to prior items) |
| Time Limit | 180 minutes (avg. 67.5 seconds per item) |
| Delivery | In-person at Pearson Professional Centers (English) |
| Scoring | Pilot pass/fail evaluation (700/1,000 operational scale benchmark) |

### Six Published Domains

| Domain | Weight | Core Architectural & Risk Focus |
| :--- | :---: | :--- |
| **Domain 3:** AI Data Management, Privacy, and Model Security | **19%** | Local differential privacy (NIST SP 800-226), signed digest bindings, point-of-use verification, physical residency enforcement |
| **Domain 5:** Secure AI Operations and Incident Response (IR) | **19%** | Dedicated full-capture privileged audit streams (AU-2/AU-12), rolling failure-rate triggers, MCP gateway isolation, validated rollback baselines |
| **Domain 4:** Secure AI Architecture, Engineering, and IAM | **18%** | Delegated OAuth scope intersection (RFC 8693 / OWASP Agentic ASI03), offboarding grant revocation, shared accelerator sanitization (SC-4) |
| **Domain 2:** AI Governance, Ethics, Risk, and Compliance | **17%** | NIST AI RMF 1.0, ISO/IEC 42001:2023, blocking release gates, named risk-limit owners, multi-jurisdictional baseline + statutory overlays |
| **Domain 6:** AI Threats, Testing, and Lifecycle Management | **17%** | Detached whole-file C2PA v2.1 / FIPS 186-5 signatures, recurring labeled probes, MITRE ATLAS, AIDLC change gates |
| **Domain 1:** Artificial Intelligence (AI) Concepts and Security Fundamentals | **10%** | Zero-trust per-request service boundaries (NIST SP 800-207), AI vs. classic software failure modes, deterministic vs. probabilistic boundaries |

---

## 2. High-Yield Decision Boundaries (Exam-Day Traps)

### A. Artifact Integrity, Release Gates & Governance

| Scenario Pattern | Trap Option (Sounds Good, Fails Root Cause) | Strongest Senior Control | Primary Standard |
| :--- | :--- | :--- | :--- |
| **Supplier Rebuilds a Vision Release** | Repeat functional acceptance tests or review declared dependency lists | Require rebuilds to match **approved executable component digests** | NIST SP 800-218A PW.4; NIST AI RMF GOVERN 6.1 |
| **Approval Reused on Substituted Checkpoint** | Verify upstream training container signatures or pin serving to dated tags | Validate **signed digest bindings** on release approval attestations | ISO/IEC 42001:2023 A.6.2.3 & A.6.2.5 |
| **Cached Volume Mounted During Recovery** | Verify cache objects before attachment or trust mount labels | Verify **mounted configuration bytes** against signed digests at the point of use | OWASP LLM03:2025; NIST SP 800-53 SI-7 |
| **Committee Review Bypassed Before Launch** | Require deployment-owner attestation or post-hoc suspension authority | Make documented **multidisciplinary committee approval a blocking release gate** | NIST AI RMF 1.0 GOVERN 2.1 & MANAGE 1.1 |

### B. Delegated Agent IAM, Memory & Shared Compute

| Scenario Pattern | Trap Option | Strongest Senior Control | Primary Standard |
| :--- | :--- | :--- | :--- |
| **Read-Only User + Write-Capable Agent** | Add mTLS sender binding, single-audience claims, or payload confirmation | Mint delegated tokens carrying the **strict scope intersection** held by both principals | OWASP Agentic 2026 ASI03; RFC 8693 Sec. 2.1 |
| **Departing Sponsor Whose Agents Serve Others** | Deny access to all workloads she commissioned, or only disable renewal | **Revoke the departing user's grants** at the delegation broker (preserves active peers' grants) | ISO/IEC 27001:2022 A.5.18; OWASP ASI03 |
| **Cross-Tenant GPU Partition Reuse** | Separate fault domains or authenticate with short-lived mTLS | **Zero reusable accelerator buffers** before cross-tenant handoff | NIST SP 800-53 Rev. 5 SC-4 |
| **Preference Memory Influencing Refund Policy** | Restrict stored fields via allowlist or confirm memory writes with the shopper | **Exclude preference memory** from policy-governed refund eligibility decisions | OWASP Agentic 2026 ASI06 |

### C. AI SecOps, Continuity & Synthetic-Origin Forensics

| Scenario Pattern | Trap Option | Strongest Senior Control | Primary Standard |
| :--- | :--- | :--- | :--- |
| **Sampled Telemetry Drops Admin Action** | Hash-chain exported logs or propagate signed trace headers | Route privileged tool calls into a **dedicated full-capture audit log** | NIST SP 800-53 Rev. 5 AU-2 & AU-12 |
| **Intermittent Safety Screener Errors** | Fail over on consecutive failures (resets on 1 success) or fixed hourly counts | Trigger service-wide fallback on a **rolling screening failure-rate breach** (with min. sample) | ISO 22301:2019 Cl. 8.4–8.5; NIST AI RMF MANAGE 4.1 |
| **Manual Outage Missed Plant Excursion** | Verify pre-restart replay or test automated interlocks | **Rehearse unassisted hazard recognition** during scheduled drills without model guidance | ISO 22301:2019 Cl. 8.5 |
| **Transcoded AI Footage Whole-File Integrity** | Sign perceptual fingerprint or bind signature only to the video track | Sign a **detached declaration containing the final whole-file digest** after transcoding | NIST FIPS 186-5; C2PA Technical Spec v2.1 |

---

## 3. Sample Scenario Questions (From the 600-Question Practice Suite)

### Question 1 (Domain 4 — Delegated Agent OAuth Scope Intersection)

**Scenario:** An advisor can view beneficiary records but cannot change them. A wealth-management agent can update records on behalf of supervisors. The agent successfully submitted a modification using an OAuth token issued for the advisor's session. Which issuance rule **BEST** preserves authorized updates for supervisors while preventing the advisor from gaining write access through the agent?

- **A.** Bind action tokens to step-up approval of frozen request payloads.
- **B.** Constrain agent tokens with sender-bound mTLS client key proofs.
- **C.** Restrict bearer tokens to single resource server audience claims.
- **D.** Mint delegated tokens carrying scopes held by both principals.

<details>
<summary>Show Verified Answer & Distractor Breakdown</summary>

**Correct Answer:** **D** (`Mint delegated tokens carrying scopes held by both principals.`)

- **Why D is right:** Intersecting the calling user's entitlement (view-only) with the agent's grant enforces least privilege across both principals. Supervisors retain write access while advisor sessions stay read-only.
- **Why A is wrong:** Step-up payload confirmation validates intent on a request without narrowing excessive write scopes already minted into the token.
- **Why B is wrong:** Sender-bound mTLS stops stolen token replay by an unauthorized workload; here the legitimate agent held overbroad write authority.
- **Why C is wrong:** Audience restrictions prevent cross-API token reuse but still allow unauthorized beneficiary writes on the target API.
- **Rule of Thumb:** Constrain delegated agent credentials to the strict scope intersection shared by the invoking user and the acting service.
- **Reference:** OWASP Agentic 2026 ASI03; RFC 8693 Section 2.1

</details>

---

### Question 2 (Domain 3 — Registry Promotion Approval Reuse)

**Scenario:** An insurer's registry promoted a replacement checkpoint under an existing release identifier. The approval record was authentic and belonged to an earlier binary, yet the promotion service accepted it because the version tag matched. Which registry control is **BEST** for preventing approval reuse across binaries?

- **A.** Verify Sigstore signatures on upstream training containers.
- **B.** Direct live serving traffic to dated registry snapshots.
- **C.** Audit serialized model weights for embedded code payloads.
- **D.** Validate signed digest bindings on approval attestations.

<details>
<summary>Show Verified Answer & Distractor Breakdown</summary>

**Correct Answer:** **D** (`Validate signed digest bindings on approval attestations.`)

- **Why D is right:** Requiring the signed approval attestation to match the cryptographic digest of the promoted binary ensures any substituted checkpoint fails the promotion gate even if a mutable release tag matches.
- **Why A is wrong:** Training container signatures authenticate build provenance, not governance signoff on one specific candidate checkpoint.
- **Why B is wrong:** Serving routing happens after promotion and cannot stop an unapproved binary from passing the registry gate.
- **Why C is wrong:** Deserialization audits detect embedded code execution payloads, not benign substituted checkpoints inheriting an old tag.
- **Rule of Thumb:** Bind registry promotion approvals to cryptographic artifact digests so mutable release tags cannot authorize substituted binaries.
- **Reference:** ISO/IEC 42001:2023 A.6.2.3 & A.6.2.5

</details>

---

### Question 3 (Domain 6 — Transcoded Synthetic Media Whole-File Integrity)

**Scenario:** A newsroom transcodes AI-generated footage for distribution, removing its visible disclosure. Partners must authenticate the publisher's synthetic-origin declaration and detect byte-level changes anywhere in the file they receive, including container metadata. Which release requirement **BEST** meets both needs?

- **A.** Sign the origin declaration with a perceptual media fingerprint.
- **B.** Bind the signed origin declaration to the video track.
- **C.** Sign a detached declaration containing the final whole-file digest.
- **D.** Sign the source footage manifest before creating distribution renditions.

<details>
<summary>Show Verified Answer & Distractor Breakdown</summary>

**Correct Answer:** **C** (`Sign a detached declaration containing the final whole-file digest.`)

- **Why C is right:** Signing a detached synthetic-origin declaration paired with the cryptographic digest of the complete transcoded file lets partners verify both publisher identity and exact byte-for-byte integrity (including container metadata).
- **Why A is wrong:** Perceptual fingerprints tolerate minor changes by design and cannot guarantee byte-level integrity.
- **Why B is wrong:** Video-track binding leaves container metadata outside the cryptographic boundary.
- **Why D is wrong:** Transcoding alters the delivered byte sequence, leaving the final distribution file unverified against the source manifest.
- **Rule of Thumb:** For exact delivered-file integrity, sign a detached declaration bound to the recomputed whole-file digest after final transcoding.
- **Reference:** NIST FIPS 186-5; C2PA Technical Specification v2.1

</details>

---

## 4. Next Steps & Full Practice Suite

1. **Printable 1-Page Reference:** [Download `isc2_ai_security_2026_cheat_sheet.pdf`](./isc2_ai_security_2026_cheat_sheet.pdf) for last-day review.
2. **Free 12-Question Domain Diagnostic:** [Run the Browser Readiness Check](https://exams.nordiccyberpress.workers.dev/isc2-ai-security-pilot-2026.html) across all 6 published domains.
3. **Full 600-Question Udemy Practice Suite (Author Referral Link):** [Open 6 Practice Tests (3 Full 160-Question / 180-Minute Timed Mocks + 3 Focused 40-Question Domain Drills)](https://www.udemy.com/course/practice-exams-for-the-isc2-ai-security-certification/?referralCode=27B1B6C6051998F2F990) *(or open via the free diagnostic hub above to auto-apply any active direct instructor discount).*
