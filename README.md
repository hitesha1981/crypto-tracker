# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-24 04:24 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | vvv | 11.62% | $48,388,636 | $32.4800 |
| 2 | sn51 | 10.42% | $2,809,446 | $17.7700 |
| 3 | diem | 8.53% | $1,167,698 | $2,390.0900 |
| 4 | pump | 8.50% | $110,985,398 | $0.0028 |
| 5 | useless | 7.49% | $8,745,733 | $0.1171 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | skyai | -18.17% | $61,779,813 | $0.1034 |
| 2 | icnt | -7.18% | $5,618,439 | $0.3800 |
| 3 | btw | -6.76% | $48,546,247 | $1.0750 |
| 4 | gomining | -5.90% | $16,614,987 | $0.3036 |
| 5 | cap | -5.57% | $9,817,249 | $0.0919 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.00% | $34,789,009,601 | $0.9991 |
| 2 | btc | 0.27% | $21,703,254,249 | $47,170.0000 |
| 3 | usdc | 0.01% | $10,251,369,161 | $0.9996 |
| 4 | eth | 0.74% | $8,018,812,574 | $1,530.4400 |
| 5 | sol | 1.12% | $2,772,753,241 | $59.1200 |


<!-- END_DYNAMIC_CONTENT -->

## How to generate the coingecko demo public api key

[coingecko-api-key-docs](https://support.coingecko.com/hc/en-us/articles/21880397454233-User-Guide-How-to-sign-up-for-CoinGecko-Demo-API-and-generate-an-API-key)

## Requirements to setup
## 1. Install uv

```bash
brew install uv
✔︎ JSON API cask.jws.json                                                                                                                                                       [Downloaded   15.1MB/ 15.1MB]
✔︎ JSON API formula.jws.json                                                                                                                                                    [Downloaded   32.1MB/ 32.1MB]
# or Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## 2. Setup Python Environment (uv)

From the project root:

```bash
uv python install 3.12
uv venv --python 3.12
source .venv/bin/activate
```

Install dependencies (locked):
```bash
uv add pandas requests matplotlib python-dotenv
```


---

## 4. Update coingecko demo key in .env ( I have provided in .env.sample)
```bash
cat .env
CGK_API_DEMO_KEY="Your-coingecko-demo-api-key-here"
```

---

## 3. To manually run the script
```bash
python3.12 main.py
```
---
