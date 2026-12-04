# Sprint Plan – Digital Student ID using Verifiable Credentials

Method: Scrum, **3 sprints × 3 weeks** (9 weeks total), team of **4**.
Replace "Member 1–4" with your names.

| Role | Person |
|------|--------|
| Scrum Master / backend lead | Member 1 |
| Security and cryptography | Member 2 |
| Frontend (wallet and verifier UI) | Member 3 |
| Testing and documentation | Member 4 |

---

## Product backlog (user stories)

| ID | User story | Priority | Sprint |
|----|------------|----------|--------|
| US1 | As a university admin, I want to issue a signed digital ID to a student | High | 1 |
| US5 | As an admin, I want issuing to be protected so only staff can issue IDs | Medium | 1 |
| US2 | As a student, I want to store my ID in a wallet and show it as a QR code | High | 2 |
| US3 | As a verifier, I want to check an ID is genuine, trusted and not expired | High | 2 |
| US4 | As a university admin, I want to revoke an ID if a student leaves or loses it | High | 3 |
| US6 | As a team, we want automated tests to prove fake or tampered IDs are rejected | Medium | 2–3 |
| US7 | As a student, I want to reveal only the information that's needed (selective disclosure) | Low | Future |
| US8 | As a verifier, I want proof the person showing the ID owns it (holder binding) | Low | Future |

---

## Sprint 1 (Weeks 1–3) – Research, setup and issuing

**Goal:** understand verifiable credentials, set up the project, and let the university issue signed IDs.
**Stories:** US1, US5

| Week | Task | Owner |
|------|------|-------|
| 1 | Research the W3C VC model, DIDs and VC-JWT | All |
| 1 | Create the GitHub repo and add collaborators | Member 1 |
| 1 | Wireframes for the Issuer, Wallet and Verifier pages | Member 3 |
| 1 | Project plan and README outline | Member 4 |
| 2 | Set up Node.js and the Express project structure | Member 1 |
| 2 | Issuer key generation (Ed25519) and did:key (`keys.js`, `did.js`) | Member 2 |
| 2 | Shared page style and layout (`style.css`, `common.js`) | Member 3 |
| 2 | Set up the test framework (`node:test`) | Member 4 |
| 3 | Credential creation and signing (`issuer.js`) | Member 1 |
| 3 | Admin-key protection on the issue endpoint | Member 2 |
| 3 | Issuer web page (issue form) | Member 3 |
| 3 | Input validation and did:key tests | Member 4 |

**Deliverable:** admin can issue a signed VC-JWT from the browser.

---

## Sprint 2 (Weeks 4–6) – Wallet and verification

**Goal:** the student holds the ID and a verifier can check it.
**Stories:** US2, US3, US6 (part)

| Week | Task | Owner |
|------|------|-------|
| 4 | Design the verification steps (format, signature, trust, expiry) | Member 2 |
| 4 | `/api/verify` endpoint | Member 1 |
| 4 | Wallet page: store credentials in the browser, show the ID card | Member 3 |
| 4 | Write test cases for valid and tampered IDs | Member 4 |
| 5 | Verification logic (`verifier.js`) | Member 2 |
| 5 | QR code endpoint (`/api/qr`) | Member 1 |
| 5 | QR display in the wallet; Verifier page | Member 3 |
| 5 | Tests for untrusted issuer and expired IDs | Member 4 |
| 6 | Security headers (CSP) and error handling | Member 2 |
| 6 | Integration: issue → wallet → verify | Member 1 |
| 6 | UI polish, mobile layout | Member 3 |
| 6 | End-to-end manual test, bug list | Member 4 |

**Deliverable:** full issue → wallet → verify demo working.

---

## Sprint 3 (Weeks 7–9) – Revocation, testing and final delivery

**Goal:** revocation works; the project is tested, documented and presented.
**Stories:** US4, US6 (complete)

| Week | Task | Owner |
|------|------|-------|
| 7 | Bitstring status list for revocation (`status.js`) | Member 2 |
| 7 | Revoke and reinstate endpoints, issued-credential list | Member 1 |
| 7 | Revoke button and status badges on the Issuer page | Member 3 |
| 7 | Revocation tests | Member 4 |
| 8 | Revocation check in the verifier (fails closed) | Member 2 |
| 8 | Fix bugs from the Sprint 2 review | Member 1 |
| 8 | Final UI fixes | Member 3 |
| 8 | Security review, final README | Member 4 |
| 9 | Presentation slides and script (`presentation-script.md`) | All |
| 9 | Demo rehearsal | All |
| 9 | Final submission | Member 1 |

**Deliverable:** finished system, 8 passing tests, presentation.

---

## Ceremonies

- **Sprint planning:** first day of each sprint. Pick stories from the backlog.
- **Stand-up (10 min, 2–3 times a week):** what I did, what I'll do, what's blocking me.
- **Sprint review:** end of each sprint (weeks 3, 6 and 9). Demo what was built.
- **Retrospective:** after each review. What went well and what to improve.

## Definition of done

- Code is pushed to GitHub on `main`
- `npm test` passes
- Feature works in the browser
- README is updated if anything changed

## Future backlog

- US7 selective disclosure (SD-JWT / BBS+)
- US8 holder binding (the student signs a Verifiable Presentation)
- Database instead of JSON files; issuer key in an HSM or KMS
- OpenID4VCI and OpenID4VP support for standard wallet apps
