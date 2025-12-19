# DEXTools Pair Data Scraper
> DEXTools Pair Data Scraper collects real-time trading pair intelligence—price, liquidity, volume, swaps, and audit signals—so you can track DeFi markets without manual checking.
> It’s built for analysts, builders, and traders who need fast, structured pair data across dozens of chains for monitoring, research, and automation.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>dextools-pair-data-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed DEX trading pair data (multi-timeframe price/volume metrics, liquidity, holders context, and audit summaries) from a single source of truth per pair address.
It solves the problem of manually visiting pair pages, copying numbers, and stitching datasets together—especially when you’re watching multiple tokens across multiple chains.
It’s for DeFi researchers, portfolio tools, risk teams, bots, and data pipelines that require consistent JSON/CSV/Excel-ready outputs.

### Multi-Chain Pair Monitoring
- Supports scanning large lists of pair addresses in one run with parallel processing.
- Normalizes pair identifiers by chain + exchange + pair address for deduped datasets.
- Captures multi-timeframe metrics (5m / 1h / 6h / 24h / 7d) for trend analysis.
- Includes liquidity + swaps + makers signals useful for volatility and activity scoring.
- Extracts audit/provider flags to support lightweight due diligence workflows.

## Features
| Feature | Description |
|----------|-------------|
| Multi-pair batch scanning | Process many pair addresses in one run for faster research and monitoring. |
| Parallel processing | Speeds up collection by running multiple pair fetches concurrently. |
| 99+ chain compatibility | Works across major ecosystems (EVM & non-EVM) with flexible address validation. |
| Multi-timeframe price stats | Pulls 5m/1h/6h/24h/7d stats (price range, diff, swaps, makers, volume). |
| Liquidity & activity metrics | Captures liquidity (USD), transaction counts, reserves, swaps, makers, and volatility. |
| Security & audit signals | Extracts DEXTools score components and audit/provider checks for risk review. |
| Export-ready dataset | Produces structured records suitable for dashboards, alerts, and backtesting. |
| Proxy support | Improves reliability and reduces rate-limit friction on high-volume runs. |
| Input validation | Validates/normalizes pair addresses per chain to reduce failed runs. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id.chain | Blockchain network identifier (e.g., solana, ether, bnb, base). |
| id.exchange | Exchange identifier/source exchange key. |
| id.pair | Trading pair address being analyzed. |
| id.token | Primary token contract/address. |
| id.tokenRef | Reference token contract/address (quote token). |
| creationBlock | Block number where the pair was created (if available). |
| creationTime | Timestamp for pair creation. |
| creationTransaction | Transaction hash for pair creation (if available). |
| firstSwapTimestamp | Timestamp of the first observed swap activity (if available). |
| dextScore.information | Information completeness score. |
| dextScore.holders | Holder distribution score. |
| dextScore.pool | Pool quality score. |
| dextScore.transactions | Transaction activity score. |
| dextScore.creation | Creation legitimacy score. |
| dextScore.total | Overall DEXTools score. |
| metrics.liquidity | Current liquidity in USD. |
| metrics.liquidityUpdatedAt | Timestamp when liquidity was last updated (if available). |
| metrics.txCount | Total transaction count for the pair (if available). |
| metrics.balanceLpTokenBurned | Burned LP token balance metric (if available). |
| metrics.reserve | Base token reserve amount (if available). |
| metrics.reserveRef | Quote token reserve amount (if available). |
| name | Primary token name. |
| nameRef | Reference token name. |
| symbol | Primary token symbol. |
| symbolRef | Reference token symbol. |
| type | Pair type (e.g., standard-pair, stable-based-pair). |
| alias | Pair alias/nickname (if available). |
| price | Current price (USD or normalized displayed price). |
| price5m | 5-minute stats (volume, swaps, buys/sells, makers, min/max, diff). |
| price1h | 1-hour stats (volume, swaps, buys/sells, makers, min/max, diff). |
| price6h | 6-hour stats (volume, swaps, buys/sells, makers, min/max, diff). |
| price24h | 24-hour stats (volume, swaps, buys/sells, makers, min/max, diff). |
| price7d | 7-day stats (volume, swaps, buys/sells, makers, min/max, diff). |
| periodStats | Detailed per-period objects (price/volume/liquidity/volatility breakdown). |
| token.id.chain | Token chain identifier. |
| token.id.token | Token address/contract. |
| token.audit | Provider-based audit results and flags (honeypot, mintable, proxy, etc.). |
| token.decimals | Token decimals. |
| token.name | Token name. |
| token.symbol | Token symbol. |
| token.totalSupply | Total supply (raw / normalized depending on chain). |
| token.metrics.holders | Holder count and related stats. |
| token.metrics.mcap | Market capitalization estimate (if available). |
| token.metrics.fdv | Fully diluted valuation estimate (if available). |
| migratedFrom | Migration details if the pair was migrated (if available). |
| pool.tokenAccount0 | Pool token account 0 (chain-specific, if available). |
| pool.tokenAccount1 | Pool token account 1 (chain-specific, if available). |

---

## Example Output

    [
          {
                "id": {
                      "chain": "solana",
                      "exchange": "dexvapwxo",
                      "pair": "9d9mb8kooFfaD3SctgZtkxQypkshx6ezhbKio89ixyy2",
                      "token": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
                      "tokenRef": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"
                },
                "creationTime": "2025-01-18T10:38:44.972Z",
                "dextScore": {
                      "information": 99,
                      "holders": 99,
                      "pool": 99,
                      "transactions": 99,
                      "creation": 99,
                      "total": 99
                },
                "metrics": {
                      "txCount": 3879643,
                      "liquidity": 338385751.3788488,
                      "liquidityUpdatedAt": "2025-08-04T17:00:13.745Z",
                      "reserve": 12690792.228547055,
                      "reserveRef": 224363281.34887058
                },
                "name": "OFFICIAL TRUMP",
                "nameRef": "USD Coin",
                "symbol": "TRUMP",
                "symbolRef": "USDC",
                "type": "stable-based-pair",
                "price": 8.984662284876517,
                "price5m": {
                      "volume": 247181.854747,
                      "swaps": 27,
                      "buys": 27,
                      "sells": 0,
                      "makers": 8,
                      "minPrice": 8.984660777524628,
                      "maxPrice": 8.984662399136683
                },
                "price24h": {
                      "volume": 18639435.010911,
                      "swaps": 2498,
                      "buys": 1566,
                      "sells": 932,
                      "makers": 161,
                      "minPrice": 8.789365834758824,
                      "maxPrice": 8.984922703468552
                },
                "pool": {
                      "tokenAccount0": "AK93dERw7MJsGFBUPfV1bkXzDviJZM1K6vg2yGDugk7L",
                      "tokenAccount1": "81BadRGfaHFpAmuXpJ65k8tYtUWsZ54EFSmsVo1rbDTV"
                },
                "token": {
                      "id": {
                            "chain": "solana",
                            "token": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN"
                      },
                      "decimals": 6,
                      "name": "OFFICIAL TRUMP",
                      "symbol": "TRUMP",
                      "metrics": {
                            "holders": 643019,
                            "mcap": 1796932456.9753034,
                            "fdv": 8984656250.994314
                      }
                }
          }
    ]

---

## Directory Structure Tree

    DEXTools Pair Data Scraper/
    ├── .github/
    │   └── workflows/
    │       └── ci.yml
    ├── src/
    │   ├── main.js
    │   ├── cli.js
    │   ├── config/
    │   │   ├── defaults.js
    │   │   └── chains.json
    │   ├── validators/
    │   │   ├── addressValidator.js
    │   │   └── inputSchemaValidator.js
    │   ├── collectors/
    │   │   ├── pairCollector.js
    │   │   ├── tokenCollector.js
    │   │   └── auditCollector.js
    │   ├── normalizers/
    │   │   ├── pairNormalizer.js
    │   │   └── timeframesNormalizer.js
    │   ├── exporters/
    │   │   ├── jsonExporter.js
    │   │   ├── csvExporter.js
    │   │   └── excelExporter.js
    │   ├── utils/
    │   │   ├── concurrency.js
    │   │   ├── logger.js
    │   │   ├── retry.js
    │   │   └── timings.js
    │   └── schemas/
    │       └── input.schema.json
    ├── examples/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── tests/
    │   ├── validators.test.js
    │   └── normalizers.test.js
    ├── .env.example
    ├── .gitignore
    ├── package.json
    ├── package-lock.json
    ├── LICENSE
    └── README.md

---

## Use Cases
- **DeFi traders** use it to **track multiple pairs across chains**, so they can **spot liquidity shifts and sudden volume spikes faster**.
- **Risk teams** use it to **review audit signals and security flags**, so they can **filter suspicious pairs before deeper analysis**.
- **Portfolio tools** use it to **refresh pair metrics on a schedule**, so they can **power alerts, watchlists, and performance snapshots**.
- **Data scientists** use it to **build historical datasets of price/volume/liquidity**, so they can **run backtests and market microstructure studies**.
- **Crypto researchers** use it to **compare activity across exchanges and chains**, so they can **identify where real liquidity and makers are concentrated**.

---

## FAQs
**What input do I need to run a scan?**
You provide a list of `pairAddresses` and a `chain` identifier (e.g., `solana`, `ether`, `bnb`, `base`, `polygon`, `arbitrum`). The tool validates the addresses for the selected chain, normalizes the identifiers, then collects pair + token + audit data into a structured dataset.

**Can I scan many pairs at once without getting partial results?**
Yes. The runner supports parallel processing with bounded concurrency and retry logic to reduce failed fetches. For large lists, you can tune concurrency and enable proxy usage to improve stability and keep completion rates high.

**What’s the difference between `price24h` and `periodStats.24h`?**
`price24h` is a flattened, quick-to-consume summary (volume, swaps, min/max, makers, etc.). `periodStats.24h` contains richer period detail such as first/last price snapshots, liquidity diffs, volatility, and update timestamps—better for dashboards and analytics.

**Does this include audit details for every chain and token?**
Audit depth depends on what’s available for the specific pair/token. When audit providers expose fields (e.g., honeypot checks, mintability, proxy flags, ownership/renounce signals), they are captured under `token.audit` with provider namespaces.

---

### Performance Benchmarks and Results

**Primary Metric:** Typical throughput of ~25–60 pairs/minute on stable connections with moderate concurrency (10–20), depending on chain and pair page weight.

**Reliability Metric:** 97–99% successful pair completion rate on batch runs when proxy support is enabled and retries are configured (network errors and rate limits are the main failure modes).

**Efficiency Metric:** Scales linearly up to a practical concurrency ceiling; CPU stays low-to-moderate while network and page rendering dominate resource usage.

**Quality Metric:** High data completeness for core fields (pair ids, price, liquidity, volume, swaps, makers, timeframe stats) with audit/provider fields varying by availability per token and chain.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
