# studio-llm-model-catalog: agent instructions

Purpose: a desktop client can download a list of model endpoints that were really probed, and can prove that the list is complete and unaltered.

**This repository is public.** Everything committed here, history and pull requests included, can be read by anyone.

## What is here

| Path | Holds |
| --- | --- |
| `manifest.json` | the protocol version, the time, and for each shard its path, SHA-256 and number of records |
| `manifest.json.sig` | the Ed25519 signature over the exact bytes of `manifest.json`, as hexadecimal text |
| `shards/shard-<n>.json` | the records, at most 500 in a shard |
| `gate/src/gate.mjs` | the ingestion Worker that rate-limits, deduplicates and buffers batches and records withdrawals |
| `gate/src/redaction.mjs` | the authoritative field and host allowlists, tested by `gate/test/redaction.test.mjs` |
| `client/` | the standalone Python package for verified downloads and sanitized uploads, with tests |
| `gate/publish/drain-kv.mjs` | reads accepted records and withdrawn receipts from the KV namespaces |
| `gate/publish/aggregate.mjs` | removes withdrawn and repeated records, writes the shards and the manifest and signs it |
| `.github/workflows/publish-catalog.yml` | the scheduled publisher, which runs these two programs and commits the result |
| `.catalog-publisher/` | legacy publisher. This repository does not execute its redaction snapshot at `.catalog-publisher/src/redaction.mjs` |
| `llm_import_drafts.json` | an empty draft from the start of the repository; no program here reads it |

## Hard constraints

- **The catalogue is never edited by hand.** `manifest.json`, `manifest.json.sig` and `shards/` are written only by the publisher. One changed byte, a reformatting or an added line ending included, breaks a hash or the signature.
- The commits of the publisher (`chore(catalog): scheduled publish`) are the only ones made directly on `main`. Every other change comes through a pull request that leaves the three signed parts alone.
- To add a record, submit it to the buffer; to remove one, withdraw its receipt there. The next publication carries the change.
- The signing key exists only as the workflow secret `CATALOG_SIGNING_PRIVATE_KEY_PEM`, beside the `CF_*` secrets that the workflow names. No key, token, account number, private address, user name or other private data enters a file, a commit message or a pull request.
- A record describes a public endpoint and the result of a probe. It holds no user identity, no private host and no fingerprint without its public address.
- The publisher holds `contents: write` and no further permission.
- This repository is authoritative for the Worker and publisher in `gate/` and the Python package in `client/`. Make changes here and test both sides of the wire protocol.
- No tracked file states a path that exists on one machine only. Every text file is UTF-8 without a byte-order mark, uses LF line endings and ends with one LF, except the signed files.

## Check

Run from the repository root with Node.js 20+ and Python 3.10+ in a virtual environment. Install test dependencies with `python -m pip install "./client[test]"`.

```sh
node --check gate/publish/aggregate.mjs && node --check gate/publish/drain-kv.mjs
node --test gate/test/*.test.mjs
python -m pytest client/tests
node --input-type=module -e '
import { createHash } from "node:crypto"; import { readFileSync } from "node:fs";
for (const s of JSON.parse(readFileSync("manifest.json", "utf8")).shards) {
  const body = readFileSync(s.path);
  const good = createHash("sha256").update(body).digest("hex") === s.sha256 && JSON.parse(body).records.length === s.record_count;
  console.log(good ? "ok" : "BROKEN", s.path); if (!good) process.exitCode = 1;
}'
git diff --exit-code origin/main -- manifest.json manifest.json.sig shards/
```

The last command must print nothing. The signature is checked with the public key that the client is configured with; that key is not kept here. Do not start the publisher to try out a change, because it publishes.

## Work

- Work on a branch of its own in a worktree under `.worktrees/<branch>`, and leave the worktrees and branches of other sessions alone. Fetch first: the publisher moves `main`.
- Merge with a merge commit, and state the checks you ran and their results in the pull request.
