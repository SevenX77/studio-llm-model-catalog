# Community catalog client

Verify a complete catalog in memory and optionally contribute local probe
results. From the repository root, install with `python -m pip install ./client`
in a virtual environment. For tests, install `"./client[test]"` instead.

```python
from community_catalog_client.sync import make_httpx_fetcher, sync_verified_catalog
from community_catalog_client.upload import CommunityUploadClient, batch_idempotency_key
from community_catalog_client.wire import EvidenceRecord, build_upload_record


async def download(root: str, trusted_key_hex: str):
    root = root.rstrip("/")
    result = await sync_verified_catalog(
        manifest_url=f"{root}/manifest.json",
        signature_url=f"{root}/manifest.json.sig",
        shard_base_url=root,
        public_key_hex=trusted_key_hex,
        client_protocol_major=1,
        fetch=make_httpx_fetcher(),
    )
    return result.records


async def contribute(gate_url: str, probe: EvidenceRecord, public_url: str):
    batch = [build_upload_record(probe, base_url=public_url)]
    return await CommunityUploadClient(gate_url=gate_url).upload_batch(
        batch, idempotency_key=batch_idempotency_key(batch)
    )
```

Supply the trusted Ed25519 public key independently. A bad signature,
incompatible protocol or shard digest mismatch aborts the download. Treat
community records as advisory and keep them separate from local probes.

Call `contribute` only after opt-in with a verified local probe. Use public
identifiers and paths free of secrets. The builder copies only permitted fields
and omits endpoint identity for private hosts or URLs with user information.
The [gate](../gate/) additionally restricts hosts to its allowlist. Check the
accepted and rejected counts and keep the withdrawal receipt private.
Retries use the same batch key. The client stores no queue.
