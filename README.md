# clone-lin-spark-psm-quote

Experimental **LIN** clone of Spark `PSM3` `_getSwapQuote`
USDC/USDS/sUSDS (uint64-scale). Exact-in floors; exact-out ceils.

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [sparkdotfi/spark-psm](https://github.com/sparkdotfi/spark-psm) `2b1a72a7c24f95db0c4bda13ea9062ce9824577b`
  - `src/PSM3.sol` sha256 `3cba3f2a68149d6f486b20cd28a374c4f8c254f3c17f67bec90c41a98cdd7e3d` blob `3298e9734a5012220e0e6ed0bff17df89285ef27`
  - License AGPL-3.0-or-later. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_spark_psm_quote.lin`](src/lin_spark_psm_quote.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/spark_psm_quote_c11.c`](test/oracles/spark_psm_quote_c11.c)
- **Transpilable kernel:** [`test/oracles/spark_psm_quote_kernel.c`](test/oracles/spark_psm_quote_kernel.c)
- **Proofs (lin-open only):** `examples/spark_psm_quote/` and `make spark-psm-quote-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256. Not a production PSM.

Named goldens (uint64-scale, `USDC=1e6`, `USDS/sUSDS=1e9`, `RAY=1e9=1.0`):

| id | inputs | result |
|---|---|---|
| 1 USDC → USDS | exact-in | **1000000000** |
| 1 USDS → USDC | exact-in | **1000000** |
| 1500 USDS' → USDC | floor / ceil | **1** / **2** |
| 1 USDS → sUSDS @ 1.05 | exact-in floor | **952380952** |
| 1 sUSDS → USDS @ 1.05 | exact-in | **1050000000** |
| 1 USDC → sUSDS @ 1.05 | exact-in | **952380000** |
| 1 sUSDS out, USDC in @ 1.05 | exact-out ceil | **1050000** |
| amount=0 / rate=0 | | **ok=0** |

Amounts / chi / asset tags are arguments
(`IERC20.balanceOf`, pocket, `getConversionRate`, `Math.ceilDiv` not executed).
`7e18+3e18` fail-closes while naive i64 wraps. Distinct from Maker LitePSM and sUSDS convert.

## Reproduce proofs (in lin-open)

```
make spark-psm-quote-proof
```

## Not claimed

IERC20 / SafeERC20 / pocket / `getConversionRate` / `Math.ceilDiv` / 1e27 RAY / 1e18 decimals.
LIN replacing Spark, Sky, Maker PSM, or the EVM. TVL or dollar savings. zk soundness.
Hidden PSM3 SLOADs. Deposit/withdraw beyond explicit `convertToShares`.
