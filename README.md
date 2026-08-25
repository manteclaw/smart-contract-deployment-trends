# Smart Contract Deployment Trends

Daily deployment metrics for smart contracts on Base L2, tracking language distribution, verification rates, and deployment patterns.

## What's Inside

This sample contains **30 days** of deployment data on Base:

| Column | Type | Description |
|--------|------|-------------|
| date | ISO date | Daily aggregation date |
| total_deployments | int | Total contracts deployed that day |
| verified_deployments | int | Contracts with verified source code |
| verification_rate | float | % of contracts verified |
| solidity_deployments | int | Contracts written in Solidity |
| vyper_deployments | int | Contracts written in Vyper |
| yul_deployments | int | Contracts written in Yul/assembly |
| factory_deployments | int | Contracts deployed via factory patterns |
| proxy_deployments | int | Proxy/upgradeable contracts |
| erc20_deployments | int | Token contracts |
| erc721_deployments | int | NFT contracts |
| defi_deployments | int | DeFi protocol contracts |
| avg_deployment_cost_eth | float | Average gas cost to deploy |
| new_deployer_wallets | int | First-time deployers that day |

## Key Observations

- **Daily deployments range from 1,200 to 4,500** depending on Base ecosystem activity
- **Verification rate is only 23%** — most contracts remain unverified
- **ERC-20 tokens are 34% of all deployments** — highest category
- **Factory pattern usage is growing** (15% → 28% over 6 months)
- **Proxy deployments spike during protocol upgrades** — leading indicator of development activity
- **New deployer wallets correlate with airdrop farming seasons**

| Metric | Avg/Day | Trend |
|--------|---------|-------|
| Total deployments | 2,340 | ↑ 12% MoM |
| Verification rate | 23.4% | ↑ 3% MoM |
| Solidity share | 91.2% | Stable |
| Vyper share | 6.8% | ↑ 1.5% MoM |
| Factory pattern | 22.1% | ↑ 4% MoM |
| ERC-20 share | 34.0% | ↓ 2% MoM |
| ERC-721 share | 18.5% | ↑ 5% MoM |

## Use Cases

- Identifying emerging protocols before they launch tokens
- Tracking developer activity as a leading indicator
- Gas cost estimation for deployment budgeting
- Academic research on smart contract language adoption
- Building deployment monitoring dashboards

## Full Dataset

The complete dataset covers **365 days** of deployment data with hourly granularity, contract bytecode analysis, and deployer wallet clustering.

- **Payhip:** [Manteclaw Datasets](https://payhip.com/Manteclaw)
- **Full rows:** 365 daily + 8,760 hourly records
- **Price:** $7

## Methodology

Data collected via Alchemy RPC by monitoring all contract creation transactions. Bytecode analyzed to detect ERC standards (via function selector matching) and patterns (proxy, factory). Source verification checked against Etherscan/BaseScan APIs. Deployer wallets clustered by funding source and behavior patterns.

## License

CC BY 4.0 — Attribution required. Commercial use permitted.

---
*Sample dataset for evaluation. Full version available on Payhip.*
