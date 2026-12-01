# Live addresses

Fill this in as you deploy. This is the file judges open first.

| Thing | Network | Address | Notes |
|---|---|---|---|
| **Atlas SingleFeed — BNB/USD** | BSC mainnet (56) | **`0x9C0517F5b4c8657c7F18D68d2d79e2b3b1cd6438`** | Used for BNB calls. `description()` = `bnb/usd`, `latestRoundData()` → $551.35 @18dp, block 135890573. Chainlink-compatible; no `fetch()` and no feedId |
| **Atlas SingleFeed — BTC/USD** | BSC mainnet (56) | **`0x4f6c53fb9cdd46269d24bca4e68bb680879132fc`** | Used for BTC calls (catalogue #626). `description()` = `btc/usd`, 18 dp, checked 2026-12-01. ETH, SOL, XRP, DOGE, ADA, LINK, TRX and LTC: see `ATLAS_FEEDS` in `server/atlas.ts` |
| Atlas MultiFeed | BSC mainnet (56) | `0xeace519ebb14fb8404fa6ddd23c3b34abade44aa` | Verified: `contractType()`=2, `decimals()`=18, `isOpenRead()`=true. Serves the tokenized-asset feeds |
| Atlas feedId — #1164 (EWTB/USD) | BSC mainnet (56) | **`0x0000048c`** | Works today, keyless. Kept as the MultiFeed example — **not** the feed for a BNB call |
| **`CallRegistry` (Plan A, referenced)** | BSC testnet (97) | **[`0x6860e45d869cb42d3552bd67aecc9d6fe4bf0360`](https://testnet.bscscan.com/address/0x6860e45d869cb42d3552bd67aecc9d6fe4bf0360)** | Deployed 2026-11-27, block 145032286, [deploy tx](https://testnet.bscscan.com/tx/0x8a1770c03320cd8343b9dbd7aaaaa318d18f6153860f3768dd34d7af6de6b201). Backend reads Atlas on mainnet; receipt stores the price + mainnet block |
| Deployer / recorder wallet | BSC testnet (97) | [`0xC73256E295B7C64C38C99CD519f206FA36695717`](https://testnet.bscscan.com/address/0xC73256E295B7C64C38C99CD519f206FA36695717) | Dedicated wallet; key only in server env |
| `CallRegistry` (Plan B, verified) | BSC mainnet (56) | _TBD_ | contract reads the feed itself; only if time allows |
| CMC symbol watchlist | — | `BNB` | The content endpoint takes one symbol per call; our calls are BNB, so no further symbol is needed |

**How the BNB feed was found** (no key, no account, and nobody had to be asked): `atlasoracle.io/feeds`
has a *Search by pair or ID* box; searching `BNB/USD` returns `#633 BNB/USD`, whose detail page carries a
per-network contract address. `#633` is the global catalogue number — the on-chain contract for BSC is the
SingleFeed above. The MultiFeed's `fetch(bytes4)` returns zeros for it, which is what sent us looking.

## Atlas-probe commands anyone can re-run (no key needed)
```bash
FEED=0xeace519ebb14fb8404fa6ddd23c3b34abade44aa      # MultiFeed
BNB=0x9C0517F5b4c8657c7F18D68d2d79e2b3b1cd6438        # BNB/USD SingleFeed
RPC=https://bsc-dataseed.binance.org
# MultiFeed: isOpenRead() 0xba94e9ff · decimals() 0x313ce567 · contractType() 0xcb2ef6f7
#            fetch(bytes4) 0x7ffc4b97 + the feedId RIGHT-PADDED to 32 bytes (a bare 4 bytes reverts)
curl -s -X POST $RPC -H 'content-type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"eth_call\",\"params\":[{\"to\":\"$FEED\",\"data\":\"0x7ffc4b97<feedId>\"},\"latest\"]}"
# SingleFeed: description() 0x7284e416 · decimals() 0x313ce567 · latestRoundData() 0xfeaf968c
curl -s -X POST $RPC -H 'content-type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"eth_call\",\"params\":[{\"to\":\"$BNB\",\"data\":\"0x7284e416\"},\"latest\"]}"
curl -s -X POST $RPC -H 'content-type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"eth_call\",\"params\":[{\"to\":\"$BNB\",\"data\":\"0xfeaf968c\"},\"latest\"]}"
```
Or in one line, through our own reader: `npm run smoke` prints
`atlas.read singlefeed "bnb/usd" price=… block=…`.

## On-chain proof to cite in the submission
- `recordCallReferenced` tx (call #0, BNB bearish below $500 by 1 Dec, Cournot p = 0.2902): [`0x25270499…dd9a4a80`](https://testnet.bscscan.com/tx/0x252704994cb18087439d79462ce8ffbd1079135c71028f1aae29b901dd9a4a80) — block 145045939, status success
- **Withdrawn: call #1** — GOLDENBULLCRYPTOS on CMC Community, "$BTC next slip to 55k" (posted 2026-11-27 05:01 Bangkok): BTC bearish to $55,000, Cournot market #1341 "Bitcoin price below $55,000 at any time before 2027-01-01" p = **0.491** (Polymarket 0.485), read 31 min after posting and flagged as such. [`0x891502e0…2bff1739`](https://testnet.bscscan.com/tx/0x891502e0658e667b9917904ff88e5ae7acd9a27931f0c4529cf764b32bff1739) — block 145060027, status success; `getCall(1)` returns cournotBps 4910, deadline 2027-01-01. **Erratum (2026-12-01): `atlasPrice` holds BNB/USD ($554.03), not BTC/USD. The claim, Cournot probability and CMC price are correct. The record cannot be edited on chain; it is excluded from every total, and `assertRecordable()` in `server/registry.ts` now refuses it.**
- The `CallRecorded` event it emitted: id 0, `cournotBps` 2902, `atlasVerified` = false (referenced read, Plan A) — readable with `getCall(0)` on the registry
- Atlas BNB/USD read on BSC mainnet at block **135913072** ($555.62), stored in the receipt as `atlasRefBlock`
- Cournot: market #111338, probability **0.2902** (free quota, 1 of 3 used). The response carries no request id, so the receipt cites `sha256:c7f95d41…2c561c9b` of the raw response kept verbatim in `evidence/cournot/success-raw.json`
- Living Brain capture id: `9b5828f0-f691-44dc-9a1e-bfa542e9c318` (`status=completed after 19.1s`)
