# Digital Student ID using Verifiable Credentials

A working prototype of a digital student ID card based on the **W3C Verifiable Credentials** model.

| Role | Who | What it does |
|------|-----|--------------|
| **Issuer** | University | Signs a `StudentIDCredential` with its Ed25519 private key; can revoke it |
| **Holder (Wallet)** | Student | Stores the credential in the browser; shows it as an ID card and QR code |
| **Verifier** | Library, exam hall, shop | Checks signature, trusted issuer, expiry and revocation |

```
 University (Issuer) ──signed VC-JWT──▶ Student (Wallet) ──presents──▶ Verifier
          │                                                               │
          └──── publishes did:key + revocation status list ◀─────────────┘
```

## Technologies

- **Credential format:** VC Data Model 2.0, encoded as a VC-JWT (`typ: vc+jwt`)
- **Signatures:** EdDSA / Ed25519 (`jose` library)
- **Issuer identity:** `did:key`, which contains the public key, so verifiers need no lookup
- **Revocation:** bitstring status list (simplified W3C Bitstring Status List), gzipped and base64url-encoded
- **Backend:** Node.js and Express
- **Frontend:** plain HTML, CSS and JavaScript (no build step)

## Getting started

Requires Node.js 18 or newer.

```bash
npm install
ADMIN_KEY=choose-a-long-secret npm start
```

On Windows (PowerShell):

```powershell
npm install
$env:ADMIN_KEY="choose-a-long-secret"; npm start
```

Open http://localhost:3000.

1. **Issuer page:** enter the admin key, fill in the student details, then click **Issue credential**. Click **Add to this browser's wallet**.
2. **Wallet page:** shows the ID card and a QR code. Click **Open in verifier**.
3. **Verifier page:** shows PASS or FAIL for each check.
4. Back on the Issuer page, click **Load list** and then **Revoke**. Verify again and it fails the revocation check.

Run the tests:

```bash
npm test
```

The tests cover: valid credential, tampered credential, untrusted issuer, revoked and reinstated, expired, malformed input, and input validation.

## Configuration

Copy `.env.example` and set the values as environment variables.

| Variable | Default | Purpose |
|----------|---------|---------|
| `PORT` | 3000 | HTTP port |
| `BASE_URL` | `http://localhost:PORT` | Public URL, used in the status list link |
| `UNIVERSITY_NAME` | Demo University | Issuer name on the credential |
| `ADMIN_KEY` | `change-me` | Secret required to issue and revoke |
| `TRUSTED_ISSUERS` | (empty) | Extra issuer DIDs the verifier accepts |
| `DATA_DIR` | `./data` | Where the key, registry and status list are stored |

## API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/issuer` | none | Issuer DID and public key |
| POST | `/api/credentials` | admin | Issue a credential `{studentId, givenName, familyName, programme, email?, validUntil?, holderDid?}` |
| GET | `/api/credentials` | admin | List issued credentials |
| POST | `/api/credentials/revoke` | admin | `{id, revoked: true/false}` |
| GET | `/api/status/1` | none | Revocation status list |
| POST | `/api/verify` | none | `{jwt}` returns `{valid, checks[], credential}` |
| POST | `/api/qr` | none | `{text}` returns a QR code PNG data URL |

Admin requests send the key in the `x-admin-key` header.

## Project structure

```
src/
  server.js     Express app and routes
  issuer.js     Builds and signs Student ID credentials
  verifier.js   Five-step verification (format, signature, trust, validity, revocation)
  did.js        did:key encode/decode (Ed25519, base58btc)
  keys.js       Issuer key generation and loading
  status.js     Bitstring revocation list
  store.js      JSON file storage
public/         Issuer, wallet and verifier web pages
test/           Unit tests (node:test)
```

## Security notes

- The issuer **private key** is created on first run in `data/issuer-key.json`. `data/` is in `.gitignore`, so never commit it.
- Admin key comparison is constant-time. Pages send a strict Content-Security-Policy with no inline scripts.
- Verification **fails closed**: if the revocation list can't be fetched, the credential is treated as invalid.
- Using a status list means verifiers download the whole list, so the issuer can't see which student is being checked.

## Limitations and possible extensions

- **Holder binding:** credentials aren't yet tied to a key held by the student, so a copied QR code would still verify. Next step: the wallet generates its own key (`holderDid`), and the student signs a Verifiable Presentation with a verifier-supplied nonce.
- **Selective disclosure:** use SD-JWT VC or BBS+ so a student can prove "enrolled student" without revealing their name or ID number.
- **Photo:** add a hash of the student photo to the credential.
- **Storage:** replace JSON files with a database, and keep the issuer key in an HSM or KMS.
- **Interoperability:** support OpenID4VCI and OpenID4VP for issuing to, and presenting from, standard wallets.
