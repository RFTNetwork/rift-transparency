# RFT — Dated authenticated account-state and ownership-revocation report

**27 December 2026 | Project-published operator execution report, not an independent security audit.**

Token identity: TON mainnet Jetton Master `EQA72UIDA4REjGypgMWngKM_Ey_llvd_GplVY10yOvA80Z9H` (RIFT Network, RFT, 9 decimals). Do not confuse this with unrelated tokens with the same symbol.

In the Phase 20 operator run, a hash-pinned official TON lite-client v2026.12 reported successful block-proof chains from official init_block 46894135 to reference block 114550222 and from that authenticated reference block to historical block 104802858. The native client checked shard/account proofs at reference block 114550222. The project wrapper checked code/data, wallet derivation, historical block linkage and the transaction's inclusion and execution fields. The packaging environment received the operator's CLI output; it did not independently rerun the native proof or inspect the raw proof artifacts. The [machine-readable report](rft-account-state-2026-12-27.json) is a transcription, not a signed attestation or a self-authenticating offline proof.

| Field | Reported value at the specified block |
| --- | --- |
| Observed total supply | 1,000,000,000 RFT |
| Admin / next admin | null / null |
| Mintable | false (derived from matching code; getter not executed by this wrapper) |
| Treasury Jetton wallet | `0:d7708ee2ce55cf5755609b868e47994c069fb74e7dc6eef62c721fb0a8939d68` |
| Observed RFT holding | 1,000,000,000 RFT at block 114550222 |
| Planned community allocation | 700,000,000 RFT; not locked or distributed by this proof |
| Historical transaction | LT `116006257000003`; hash `5599a918b80db13510d710b27dea524e846d60350ddb292b97ca21327910f4ef` |
| Revocation execution | DropMinterAdmin `0x7431f221`; compute and action success; exit/result 0; not aborted |
| Historical transaction UTC | 2026-11-11 17:26:35 UTC (not the December observation date) |

The authenticated reference state was reported to have the exact same last master transaction. Historical pre-state was not reconstructed. The matching Jetton v2.1 implementation and empty administrative addresses support disabled admin-controlled minting; supply may decrease through burns. The observed RFT balance numerically covers the planned pool, but is not evidence of locked escrow, TON liquidity, cash backing, financial solvency or final allocations. No independent audit, safety rating, confirmed listing or terminal settlement is claimed. No deployment authorization is granted.

## Reproduce the read-only verification

The [reproduction ZIP](rft-account-state-reproduction-2026-12-27.zip) includes the retained Phase 19/20 read-only verification tooling and public pins. Only the public Jetton wallet BOC fixture is included at the historical path expected by the parser; no RIFT claim contract, private backend, user records, credentials or runtime logs are distributed.

Review the scripts and the official source before execution. Use an isolated Linux x86-64 environment with Python 3 and outbound access to TON Center, the official TON config/release, and official liteservers. No wallet, seed phrase or signing required. Use an ordinary unprivileged user in a separate workspace; the native client has a privilege-drop path if run as root. The binary download is checked against the pinned SHA-256 before execution. The original source wrapper runs the AppImage with extract-and-run (no FUSE mounting). These commands create local files only and make read-only network queries. Extract the reproduction ZIP into a new private directory. From that directory:

```bash
sha256sum -c SHA256SUMS
python3 tools/phase20_account_state.py check
python3 tools/phase19_root_auth.py prepare --runtime "$PWD/runtime"
python3 tools/phase19_root_auth.py prove --runtime "$PWD/runtime" --evidence "$PWD/phase19-evidence" --server-index 0 --timeout 600
python3 tools/phase20_account_state.py prove --runtime "$PWD/runtime" --phase19-evidence "$PWD/phase19-evidence" --evidence "$PWD/phase20-evidence" --server-index 0 --timeout 600
```

Use new output directories if rerunning. The check command only validates pins/artifact structure. Prepare only downloads. A successful fresh prove command must finish with exact target and reference block, zero native exit code and the expected status `AUTHENTICATED_RFT_STATE_AND_REVOKE_LAST_TRANSACTION`, with `reviewed_observations_match=true`. Inspect the actual output and compare the block IDs, master, wallet and transaction to the dated report. Config/liteserver availability may change; historical states may be pruned. If a node cannot supply the needed proof or the pinned official policy changes, reproduction fails closed. Do not substitute an unverified RPC observation, a new trust anchor or an imported log for a completed proof.

Original account proofs were checked in memory by the native client and were not exported as raw proof BOCs. Exported code/data BOC checksums are recorded in the JSON but those bytes alone would not prove inclusion. The historical full-block BOCs can be freshly retrieved by the Phase 19 verifier and are checked against the authenticated target before parsing. Report reproduction requires real execution with access to suitable liteservers, not merely checking this manifest.

## Trust assumptions and upstream references

- [Official TON global config](https://ton.org/global-config.json) and pinned trust policy included in the reproduction ZIP.
- [TON v2026.12 release](https://github.com/ton-blockchain/ton/releases/tag/v2026.12) (exact binary hash in JSON).
- [Reference lite-client source](https://github.com/ton-blockchain/ton/blob/v2026.12/lite-client/lite-client.cpp) and [block proof validation source](https://github.com/ton-blockchain/ton/blob/v2026.12/crypto/block/check-proof.cpp).
- [Pinned official minter artifact](https://github.com/ton-blockchain/minter/blob/07d363d1cb602a0176c57cee0cb9d6381c7d989a/src/lib/contracts/jetton-v2-minter.compiled.json) and [Jetton v2.1 storage](https://github.com/ton-blockchain/acton-contracts/blob/92225ba47468edde6c86e0a68218b27f4b721890/jetton-v2.1/contracts/storage.tolk), [minter logic](https://github.com/ton-blockchain/acton-contracts/blob/92225ba47468edde6c86e0a68218b27f4b721890/jetton-v2.1/contracts/JettonMinter.tolk).
- [TON Viewer master record](https://tonviewer.com/EQA72UIDA4REjGypgMWngKM_Ey_llvd_GplVY10yOvA80Z9H) and [TON Verifier source record](https://verifier.ton.org/6bf8f48ca97d3fd9c8e553344efe7af030c322459e2ee2197a052162f1961bfb).

The official init_block and official release publisher are trust assumptions. This is checkpoint-relative verification, not synchronization from genesis. The later reference block is not assumed trusted; it is authenticated in the first chain. For fresh balance or supply, verify a newly authenticated block. Final snapshot NOT_PUBLISHED; the separate preliminary aggregate remains PRELIMINARY. A token-listing request is not an approval. The [project transparency page](https://riftapp.click/transparency/) is first-party documentation.
