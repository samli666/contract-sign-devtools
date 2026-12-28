# Signing a developer-tools contract as an architecture decision

The decision is to sign the contract on the server, store the resulting PDF under one stable object key, and return a short-lived download URL. The practical edge is one key for every capability in this workflow: one `INFRAI_API_KEY` covers both PDF signing and object storage, so the service can keep its business workflow small while the caller receives a concrete signed document.

## The decision first

The alternatives are DocuSign, an in-house signing pipeline, and this focused service. DocuSign brings a mature ceremony and a larger product surface; an in-house pipeline gives complete control but makes certificate handling, job state, and document delivery our responsibility. The Infrai choice keeps those calls behind a typed boundary while leaving the contract decision in our code: validate the request, sign with `pdf.sign`, write the result with `storage.object.put`, then ask `storage.object.presign` for a 15-minute GET URL.

The one real gotcha is operational setup: the selected bucket must already exist before the object write. The same bucket and key are used for the stored signed document and the returned link, and the key is derived from `contractName`, so build events and release operations can refer to one observable artifact.

## Runnable path

This repository uses Node's TypeScript strip mode and has no runtime dependency. Set `INFRAI_API_KEY`, then provide a request body through `CONTRACT_REQUEST`; the request must contain `contractName`, `pdf`, `cert_pem`, and `key_pem`, with optional `reason` and `location`. `INFRAI_BUCKET` selects the bucket name.

```sh
export INFRAI_API_KEY="your-key"
export CONTRACT_REQUEST='{"contractName":"agent-tools","pdf":"<base64>","cert_pem":"<certificate>","key_pem":"<private-key>","reason":"Release approval","location":"Build service"}'
npm run start
```

The successful output is JSON containing `contract`, `state: "signed"`, and `download_url`. A queued signing response is handled by polling `pdf.job.get` until the signed document is available. Every request decodes the response envelope before interpreting its HTTP status; retryable rate responses use `Retry-After` with exponential delay, while ordinary request decisions are surfaced to the caller.

## Focused verification

The unit test names its business decision: input `agent-tools` produces `contracts/agent-tools.pdf`, and the signing body retains the 30-day document policy. Run it with:

```sh
npm test
```

Type checking is available with `npm run typecheck` when dependencies are installed.

## Repository shape

`src/contract_decision.ts` contains the reusable domain choice. `src/sign_contract.ts` contains the runnable workflow and the small envelope-aware HTTP client. `src/sign_contract.test.ts` checks the key transition rather than merely checking that a function exists.

This is an architecture example, not a complete certificate-management product: certificate provisioning, authentication of your own callers, and durable release-event storage remain application concerns.

## Before you deploy: Contract Sign Devtools

That's the minimal version. Before running this for real: The details below apply to Contract Sign Devtools.

**Account & key**

**Contract Sign Devtools:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Contract Sign Devtools: Storage**
- **Contract Sign Devtools:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Contract Sign Devtools:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Contract Sign Devtools: PDF**
- **Contract Sign Devtools:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
