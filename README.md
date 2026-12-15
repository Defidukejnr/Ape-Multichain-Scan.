# Ape Scan

A quick risk checker for crypto tokens on any supported blockchain. Paste a token address, pick a chain (or use Auto-detect), enter an amount, and get a plain-language risk report covering:

- A verdict and rug-pull risk score
- Honeypot and sell-route checks
- Liquidity, holder concentration, and pool age
- Price history, possible outcomes, and a short forecast

Not financial advice. Memecoins are very risky, and this tool cannot guarantee a token is safe or sellable.

## Configuration

The app needs one secret, set as an environment variable on the server:

- `COINGECKO_API_KEY`: your CoinGecko API key

Optional:

- `COINGECKO_PLAN`: `demo` (default) or `analyst` for the Pro API

Never commit API keys to the repository.

## Files

- `index.html`: the website (single file)
- `netlify/functions/check.js`: the backend that fetches and analyses token data
- `netlify.toml`: build and redirect settings
- `assets/radar-sweep.svg`: the radar graphic

## Data sources

- Token, pool, price, and network data: CoinGecko On-chain DEX API
- Sell-route test (Solana only): Jupiter quote API
