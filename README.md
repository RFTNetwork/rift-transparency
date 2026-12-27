# RIFT Network (RFT) — Public Transparency & Evidence

**Project-published evidence | Review: 27 December 2026 (UTC date of observations is specified below)**

RIFT Network is an independent TON-based Telegram Mini App project with gaming, missions and a planned community airdrop. Its official website is [riftapp.click](https://riftapp.click/), and its Telegram Mini App is [@RFTminerbot](https://t.me/RFTminerbot). This repository records dated, reproducible public evidence; it is not an independent security audit or an endorsement.

## Token identity and observed on-chain state

| Field | Recorded observation |
| --- | --- |
| Network | TON mainnet |
| Name / symbol | RIFT Network / RFT |
| Jetton master | `EQA72UIDA4REjGypgMWngKM_Ey_llvd_GplVY10yOvA80Z9H` |
| Decimals | 9 |
| Observed total supply | 1,000,000,000 RFT (1,000,000,000,000,000,000 base units) |
| Master getter mintable flag | 0 / false |
| Master getter admin | Empty / null |
| Next admin (27 December 2026 follow-up) | Empty / null |
| TON Verifier code hash status (27 December 2026 follow-up) | verified / true |
| Masterchain block | 114403066 |
| TON API recorded token-level verification label | none |

Following an operator-reported ownership revocation in TON Minter, the recorded TON Center direct getter `get_jetton_data` completed successfully (exit code 0) and returned a zero mintable flag, an empty admin value and the supply above. The later TON API response also reported `mintable: false`; an earlier indexer response reported true before the later observation. These are dated public-chain observations, not a proof of all possible contract behavior. **Update (27 December 2026):** The recorded RFT master code hash exactly matches the independently calculated root cell hash of the official TON Minter Jetton v2.1 compiled artifact. [Read the dated code-match report, pinned upstream source links and reproducible hash check](contract-code-match-2026-12-27.md). The artifact-to-recorded-hash match was followed by a successful operator-run official TON Verifier status query on 27 December 2026: HTTP 200, `verified: true`, `status: verified` for the same code hash. TON Center’s `get_next_admin_address` also returned an empty value (exit code 0, masterchain block 114440663), with the same last master transaction as the prior getter. See the [dated registry and successor-admin evidence](ton-verifier-status-2026-12-27.json) and [TON Verifier record](https://verifier.ton.org/6bf8f48ca97d3fd9c8e553344efe7af030c322459e2ee2197a052162f1961bfb). This is source-code verification for the matching code hash, not a token listing approval, audit, financial backing, or guarantee.

**Reproduce the check:** [TON Minter](https://minter.ton.org/jetton/EQA72UIDA4REjGypgMWngKM_Ey_llvd_GplVY10yOvA80Z9H) · [TON Viewer](https://tonviewer.com/EQA72UIDA4REjGypgMWngKM_Ey_llvd_GplVY10yOvA80Z9H) · [TON API JSON](https://tonapi.io/v2/jettons/EQA72UIDA4REjGypgMWngKM_Ey_llvd_GplVY10yOvA80Z9H) · [Project transparency record](https://riftapp.click/transparency/#onchain-observation)

Read-only getter request (no wallet connection or signing needed):

```bash
curl -fsS --max-time 30 https://toncenter.com/api/v2/runGetMethod \
  -H 'Content-Type: application/json' \
  -d '{"address":"EQA72UIDA4REjGypgMWngKM_Ey_llvd_GplVY10yOvA80Z9H","method":"get_jetton_data","stack":[]}'
```

Compare the successful getter's supply, mintable indicator and administrator field with the dated record. Live state and indexer responses can change; confirm the exact contract address before interpreting any token result.

## Preliminary community snapshot

The project published a **PRELIMINARY aggregate-only report**, captured at **2026-12-26 21:39:55 UTC**. The report is available on the [official airdrop page](https://riftapp.click/airdrop/#preliminary-snapshot) and as [machine-readable aggregate JSON](preliminary-snapshot-2026-12-26.json).

| Report field | Value |
| --- | --- |
| Accounts at capture | 228 |
| Eligible accounts at capture | 11 |
| Planned community allocation | 700,000,000 RFT (70% of observed supply) |
| Allocation algorithm version | alloc-v1.1 |
| Cohort minimum | 10 |

Aggregate SHA-256 (canonical UTF-8 JSON, sorted keys, compact separators):

`9480b34b27445935a73883d2ee24b67e613f38d8d3dfea07f80c6901b4705ebe`

This digest enables checking the published aggregate's consistency. It does not prove individual eligibility, a beneficiary Merkle root, an on-chain commitment, completed transfers, or independent validation of the database. The final vesting snapshot remains **NOT_PUBLISHED**. The preliminary figures are historical and may change before final allocation.

## Distribution plan and status

The published plan targets a community allocation of 700 million RFT, with TGE planned for 21 February 2027 UTC and planned vesting of 50% at TGE followed by six equal monthly releases of the remaining 50%. These are plans, not proof of completed distribution or guaranteed outcomes. The Jetton's existing on-chain supply and the future TGE are distinct. An observed RFT holding is not proof of cash reserves, locked liquidity, or locked allocations. No independent audit, liquidity backing, external approval, or investment return is claimed.

- [Tokenomics](https://riftapp.click/tokenomics/)
- [Whitepaper](https://riftapp.click/whitepaper/)
- [Security](https://riftapp.click/security/)
- [Risks](https://riftapp.click/risks/)
- [Official project references](https://riftapp.click/llms.txt)
- [TON Assets listing request #7103](https://github.com/tonkeeper/ton-assets/pull/7103) (a request is not an approval; consult its current status)

## Official identity

- Website: https://riftapp.click/
- Telegram app: https://t.me/RFTminerbot
- Announcements: https://t.me/RFTminer
- Community: https://t.me/RFTOfficialChat
- X: https://x.com/RFT_Official

The exact domain, Telegram handles, and master address distinguish this project from unrelated projects using RIFT or RFT names. This is a project-maintained public documentation repository; no private application source, user identities, tokens, credentials or database are published here.


## Dated checkpoint-relative account-state evidence (27 December 2026)

The operator reported a successful official TON lite-client proof run anchored to official init_block 46894135. At authenticated masterchain block 114550222, the reported RFT supply and treasury holding were each 1,000,000,000 RFT, with empty admin and successor and mintability derived false from matching code. The historical DropMinterAdmin transaction was included and reported successful. This is a dated first-party report, not a current balance, independent audit, locked escrow, liquidity, final snapshot or distribution proof. The raw account proofs were checked in memory; the published JSON is an operator-report transcription.

- [Technical report and reproduction commands](https://github.com/RFTNetwork/rift-transparency/blob/d1c8bece45f0acc942bca4b1e658e2264525c84c/rft-account-state-2026-12-27.md)
- [Machine-readable report](https://github.com/RFTNetwork/rift-transparency/blob/d1c8bece45f0acc942bca4b1e658e2264525c84c/rft-account-state-2026-12-27.json)
- [Read-only reproduction ZIP](https://github.com/RFTNetwork/rift-transparency/blob/d1c8bece45f0acc942bca4b1e658e2264525c84c/rft-account-state-reproduction-2026-12-27.zip)
