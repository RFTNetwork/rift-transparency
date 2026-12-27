# RIFT Network (RFT): official Jetton v2.1 compiled code match

Review: 2026-12-27. Status: **MATCH — official compiled artifact vs. recorded mainnet code hash**. This report is project-maintained and is not an independent security audit or an explorer verification certificate.

**Follow-up (2026-12-27):** An operator-run query of the official TON Verifier API returned HTTP 200, `verified: true`, `status: verified` for the exact matching code hash. TON Center also returned an empty next-admin value with exit code 0 at masterchain block 114440663. The last master transaction matched the earlier observation. See the [dated follow-up evidence](ton-verifier-status-2026-12-27.json). This is source-code registry verification, not an independent security audit or token listing approval. The initial artifact comparison below is preserved as a dated observation.

## Result

The RFT Jetton master at `EQA72UIDA4REjGypgMWngKM_Ey_llvd_GplVY10yOvA80Z9H` has a code hash recorded in the [dated TON API observation](onchain-observation-2026-12-27.json). We obtained the compiled Jetton v2.1 artifact from the official TON Minter repository at a pinned commit, decoded its Bag of Cells (BOC) and independently calculated its root cell representation hash using SHA-256, including each ordinary cell's references, depths and hashes. The calculated binary hash matches both the hash declared by TON Minter and the recorded mainnet RFT code hash.

| Check | Result |
| --- | --- |
| TON Minter artifact code hash (hex) | `6bf8f48ca97d3fd9c8e553344efe7af030c322459e2ee2197a052162f1961bfb` |
| Calculated BOC root cell hash (base64) | `a/j0jKl9P9nI5VM0Tv568DDDIkWeLuIZegUhYvGWG/s=` |
| Recorded RFT master code hash (base64) | `a/j0jKl9P9nI5VM0Tv568DDDIkWeLuIZegUhYvGWG/s=` |
| Artifact raw BOC SHA-256 (file checksum, not code hash) | `4846a1ca50e443f1e85cb7f28225f5e656e15bc9bd1e3013daf30117e8c7d7dc` |
| Parsed cells / root depth | 24 / 9 |
| Upstream compiled artifact match | PASS |
| Recompilation of Tolk source by RIFT or a remote verifier | Not performed in this review |
| TON Verifier registration status in initial comparison | Not retrieved at that point; [follow-up verified](ton-verifier-status-2026-12-27.json) |

## Pinned upstream references

- [Official TON Minter compiled artifact](https://github.com/ton-blockchain/minter/blob/07d363d1cb602a0176c57cee0cb9d6381c7d989a/src/lib/contracts/jetton-v2-minter.compiled.json) (Git blob `a2e00ffe7e95b4f270ecc99505a1c9ed3e08efc8`).
- [TON Minter artifact validation and declared upstream source revision](https://github.com/ton-blockchain/minter/blob/07d363d1cb602a0176c57cee0cb9d6381c7d989a/src/lib/jetton-v2.ts).
- [Acton Contracts Jetton v2.1 source directory](https://github.com/ton-blockchain/acton-contracts/tree/92225ba47468edde6c86e0a68218b27f4b721890/jetton-v2.1/contracts).
- [Upstream JettonMinter.tolk](https://github.com/ton-blockchain/acton-contracts/blob/92225ba47468edde6c86e0a68218b27f4b721890/jetton-v2.1/contracts/JettonMinter.tolk) (Git blob `7d19cba84337ef901f7d8c6c96b2802f424ffa43`).
- [Upstream admin and governance tests](https://github.com/ton-blockchain/acton-contracts/blob/92225ba47468edde6c86e0a68218b27f4b721890/jetton-v2.1/tests/admin-and-governance.test.tolk) (published tests, not rerun here).

The pinned reference source checks administrator authorization for minting, metadata updates, admin nomination and code upgrades, and clears both the administrator and nominated successor during the drop-admin operation. It also exposes a getter for the nominated successor. The recorded RFT getter returned a zero mintable flag and empty admin. The matching artifact provides evidence of the standard implementation, while a fresh getter for the next administrator and current mainnet code hash would additionally establish present state. Token burning can reduce supply; this evidence does not establish a guaranteed immutable numerical supply, collateral, liquidity, completed distribution or financial safety.

## Reproduction (read-only)

Download the pinned artifact from its official GitHub link above as JSON, e.g. save it as `jetton-v2-minter.compiled.json`. Use TON's Cell hashing method or the following Python 3 standard-library check for the specific ordinary-cell BOC format in that artifact. It is not a general-purpose TON BOC parser.

```python
import base64, hashlib, json
from functools import lru_cache
with open('jetton-v2-minter.compiled.json', encoding='utf-8') as f:
    artifact = json.load(f)
b = base64.b64decode(artifact['code_boc64'], validate=True)
assert b[:4] == bytes.fromhex('b5ee9c72')
p = 4
flags = b[p]; p += 1
idx, crc, cache = bool(flags & 128), bool(flags & 64), bool(flags & 32)
size = flags & 7
offset = b[p]; p += 1
assert size and offset and not cache and (flags & 24) == 0
def read(n):
    global p
    value = int.from_bytes(b[p:p+n], 'big'); p += n
    return value
cnt, rootcnt, absent = (read(size) for _ in range(3))
cellbytes = read(offset)
roots = [read(size) for _ in range(rootcnt)]
if idx:
    p += cnt * offset
start = p
cells = []
for i in range(cnt):
    d1, d2 = b[p:p+2]; p += 2
    refs = d1 & 7
    assert d1 == refs and refs <= 4
    data = b[p:p+(d2+1)//2]; p += len(data)
    links = [read(size) for _ in range(refs)]
    assert all(i < j < cnt for j in links)
    cells.append((bytes([d1, d2]) + data, links))
assert p-start == cellbytes and p+(4 if crc else 0) == len(b)
assert rootcnt == 1 and absent == 0
@lru_cache(None)
def hash_cell(i):
    rep, links = cells[i]
    children = [hash_cell(j) for j in links]
    depth = 0 if not children else 1 + max(d for d, _ in children)
    rep += b''.join(d.to_bytes(2, 'big') for d, _ in children)
    rep += b''.join(h for _, h in children)
    return depth, hashlib.sha256(rep).digest()
depth, h = hash_cell(roots[0])
assert h.hex() == artifact['hash'].lower()
assert base64.b64encode(h).decode() == 'a/j0jKl9P9nI5VM0Tv568DDDIkWeLuIZegUhYvGWG/s='
print('PASS: pinned compiled root hash matches dated RFT code hash:', h.hex())
```

For current mainnet state, independently query [TON API](https://tonapi.io/v2/jettons/EQA72UIDA4REjGypgMWngKM_Ey_llvd_GplVY10yOvA80Z9H) and use TON Center's direct getter for `get_jetton_data` and `get_next_admin_address`. Check the exact address, code hash, supply and both administrator fields. These read operations do not require a wallet or payment.

For official source registry status, consult [TON Verifier by code hash](https://verifier.ton.org/6bf8f48ca97d3fd9c8e553344efe7af030c322459e2ee2197a052162f1961bfb), [its read-only status endpoint](https://verifier.ton.org/api/v1/verification/status?code_hash=6bf8f48ca97d3fd9c8e553344efe7af030c322459e2ee2197a052162f1961bfb) and [Acton verification documentation](https://github.com/ton-blockchain/acton/blob/master/docs/content/docs/verify.mdx). Existing verified code can avoid duplicate publication or payment. The registry status was not accessible through the retrieval service in the initial comparison (see dated follow-up above), and no new verifier registration or payment was made. Source verification and token registry listing are distinct from an independent security audit.
