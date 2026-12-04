# MetaSupply: architecture, explained simply

This page explains what MetaSupply does and how it is built, in plain words. It also keeps a log of the work done on the project and lists ideas for upgrading it. For setup steps and the full API reference, see the [README](../README.md).

## What MetaSupply does

MetaSupply proves where a file came from.

Your browser turns a file into a **fingerprint**, a 64-character SHA-256 code. If anyone changes even one letter of the file, the fingerprint changes completely. The file itself is never uploaded, so it stays private.

A smart contract on the **Internet Computer (ICP)** blockchain then saves that fingerprint along with who registered it, when, and (for AI-generated content) which model, tool, prompt and dataset were used. Nobody can edit or delete the record afterwards. Anyone can later drop the same file into the Verify page to check it.

A simple way to think of it: MetaSupply is a notary office.

- The website is the front desk.
- Internet Identity is your ID card.
- The canister is the notary's locked book.
- The fingerprint is a unique stamp made from your file.

## Architecture

```mermaid
flowchart LR
    subgraph pc["Your computer"]
      file["Your file<br/>(never uploaded)"] --> hash["SHA-256 fingerprint<br/>made in the browser"]
    end
    ii["Internet Identity<br/>passkey login"]
    fe["React website<br/>GitHub Pages"]
    be[("Backend canister<br/>Rust smart contract<br/>stable memory")]
    v["Anyone verifying<br/>no login needed"]

    hash -- "fingerprint only" --> fe
    ii -- "signed identity" --> fe
    fe -- "register" --> be
    be -- "record" --> fe
    v -- "get_history(hash)" --> be
```

### The four parts

| Part | What it is | Where it lives |
|---|---|---|
| **Fingerprint** | SHA-256 hash made with the browser's Web Crypto API. Only this leaves your computer. | `src/metasupply_frontend/src/services/documents.ts` |
| **Website** | React 18, TypeScript, Vite and Tailwind. It has five pages: Home, Login, Register, My documents and Verify. GitHub Actions builds it and publishes it to GitHub Pages. | `src/metasupply_frontend/` |
| **Login** | Internet Identity, ICP's passkey login with no passwords. It gives each creator a *principal* (a blockchain account ID), which is stored as the record's owner. | `src/metasupply_frontend/src/contexts/AuthContext.tsx` |
| **Smart contract** | A Rust canister of about 480 lines (`ic-cdk` 0.12, `ic-stable-structures`). It checks every request and keeps records in stable memory, which survives upgrades. It has no edit or delete function, and 11 unit tests cover it. | `src/metasupply_backend/src/lib.rs` |

### How a creator registers a file

1. Log in with Internet Identity.
2. Drop the file. The browser makes its fingerprint.
3. Fill in the title, author and type, and the AI details if the content is AI-generated.
4. The website calls `register` on the canister, signed by your identity.
5. The canister checks the input, refuses duplicates, stamps the record with blockchain time and saves it. You get a QR code and a share link.

### How anyone verifies a file

1. Open the Verify page, or scan the QR code. No login is needed.
2. Drop the file or paste its fingerprint.
3. The website calls `get_history`. If the fingerprint is found, the page shows who registered it, when, and every version. If it isn't found, the file was either changed or never registered.

**Versions:** the owner can register an edited file as the next version of the latest one. That builds a chain (v1 → v2 → v3) that anyone can follow starting from any version.

### What is saved on-chain

| Field | Meaning |
|---|---|
| `hash` | The file's fingerprint, which is the record's key |
| `title`, `author`, `description` | Typed in by the creator |
| `file_name`, `file_size`, `content_type` | Basic file info (Document, Image, Code, Dataset and so on) |
| `ai` | Optional: model, tool, prompt, dataset and dataset licence |
| `owner` | The creator's Internet Identity principal |
| `registered_at` | Blockchain time, which can't be faked |
| `previous_hash`, `version` | Link to the earlier version |

### Rules the canister enforces

- You must be logged in to register.
- Each fingerprint can be registered only once, so the first registration proves who had the file first.
- Text fields have length limits, for example 200 characters for a title and 4,000 for a prompt.
- Only the owner can add a new version, and only to the latest version.
- Each account can register up to 1,000 records.

## Status (4 December 2026)

| Item | Status |
|---|---|
| Backend logic and 11 tests | ✅ Done. All tests pass in GitHub Actions. |
| Website (5 pages) and walkthrough video | ✅ Done. Live at https://shivaraaman.github.io/Metasupply/ |
| Security fix for npm advisories | 🔄 [PR #1](https://github.com/shivaraaman/Metasupply/pull/1) is waiting for review. |
| Site reads the canister ID from `canister_ids.json` | 🔄 [PR #2](https://github.com/shivaraaman/Metasupply/pull/2) is waiting for review. |
| Backend deployed to ICP mainnet | ⏳ To do. The owner must run this with their own dfx identity and cycles. |
| Instagram link | Optional. It's empty in `config.ts`, so the site shows "coming soon". |

## Activity log

All of this work was done with Claude in December 2026.

**4 Dec 2026: project review**
- Read the whole repo. MetaSupply is an Internet Computer app (Rust canister plus a React frontend), not an EVM project.
- Backend: 11 of 11 tests pass, and the canister builds to wasm. Frontend: builds cleanly.
- Main gap found: the backend was never deployed to mainnet. There is no `canister_ids.json`, and the repo variable `CANISTER_ID_METASUPPLY_BACKEND` isn't set, so the live site shows "The backend canister ID is not configured" and can't register or verify anything.
- Other findings: no frontend tests, an empty Instagram link, and certified query responses still on the roadmap.

**4 Dec 2026: security fix ([PR #1](https://github.com/shivaraaman/Metasupply/pull/1))**
- Upgraded `react-router-dom` from v6 to v7 and ran `npm audit fix`.
- npm audit issues dropped from 18 to 2. The remaining 2 come from Vite/esbuild, only affect the local dev server, and need a major Vite upgrade (5 → 8).

**4 Dec 2026: connecting the live site to the canister ([PR #2](https://github.com/shivaraaman/Metasupply/pull/2))**
- `vite.config.js` now falls back to the mainnet ID in `canister_ids.json` when building for mainnet. After the backend is deployed, committing that file connects the live site, and the repo variable becomes an optional override.
- Tested three builds: with a test `canister_ids.json`, where the ID lands in the bundle; without the file, where the build works as before; and with the env variable set, where the variable wins. The README and the `deploy.yml` comment were updated to match.

**4 Dec 2026: documentation**
- Published an explainer page with an architecture diagram and upgrade ideas, then added it to the repo as this file, `docs/ARCHITECTURE.md` ([PR #3](https://github.com/shivaraaman/Metasupply/pull/3)).

### Next step for the owner: deploy the backend

1. In Ubuntu/WSL, run `bash scripts/setup-mainnet.sh`. It creates the `metasupply` dfx identity and redeems a cycles coupon.
2. Run `dfx deploy --network ic metasupply_backend`.
3. Commit the new `canister_ids.json`, or set the repo variable `CANISTER_ID_METASUPPLY_BACKEND`. Then re-run the **Build and deploy** workflow.
4. Register one sample file, and put its verify link in the README as live proof.

## Upgrade ideas

The list runs from "do first" to "big ideas". Effort is a rough guess for one developer.

### Finish it
| # | Idea | Why | Effort |
|---|---|---|---|
| 1 | Deploy the backend to mainnet | Without it, the live site can't register or verify. | 1 evening |
| 2 | Merge the security fix (PR #1) | Clears the high-severity react-router advisories. | 30 min |

### Safer and sturdier
| # | Idea | Why | Effort |
|---|---|---|---|
| 3 | Certified verification answers | A query answer comes from one node. Certified data (a signed Merkle tree) lets the browser prove the "verified" answer really came from the blockchain. | 2–4 days |
| 4 | Load "My documents" a page at a time | `get_my_documents` returns everything at once. With long AI prompts, 1,000 records can go over ICP's response size limit. Returning 50 at a time with a cursor fixes this. | 1 day |
| 5 | Frontend tests | There are none yet. Add Vitest for hashing and forms, plus a Playwright test of register → verify in CI. | 2 days |
| 6 | Host the website on ICP too | `dfx.json` already defines an asset canister. This would make the whole app run on-chain. | Half a day |

### New features
| # | Idea | Why | Effort |
|---|---|---|---|
| 7 | Downloadable certificate | A PDF or image with the fingerprint, time, owner and QR code, ready to attach to a paper or portfolio. | 1–2 days |
| 8 | Embeddable "Verified on MetaSupply" badge | A badge that blogs and portfolios can paste, linking to the verify page. | 1 day |
| 9 | Search and public stats | Search by title or author, and show totals and the top AI models. This needs an extra index in the canister. | 2–3 days |
| 10 | Co-authors and ownership transfer | Teams could own a record, and ownership could be handed over without breaking the version chain. | 3 days |

### Bigger web3 ideas
| # | Idea | Why | Effort |
|---|---|---|---|
| 11 | Anchor to Bitcoin or Ethereum | Use ICP chain-key signing or the EVM RPC canister to post a daily Merkle root of all records, so the proof lives on two chains. | 1–2 weeks |
| 12 | Authorship NFT (ICRC-7) | Mint an NFT for each registered work, so creators can show it in their wallets. | 1 week |
| 13 | C2PA content credentials | Read the industry-standard "how this image was made" data and fill in the AI fields automatically. | 1 week |
| 14 | Lock the canister for good | Hand control to a blackhole canister or an SNS DAO so the rules can never change. Do this only after the code is final. | Half a day |
