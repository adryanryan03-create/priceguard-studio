# PriceGuard Studio

The public app for **PriceGuard**, a GenLayer Intelligent Contract that
attests whether a Polyester testnet DEX spot price tracks an independent
market reference (Kraken), recording both prices and the exact deviation
in basis points — computed deterministically on-chain — with a 48-hour
public challenge window before finalization.

- **Live app:** https://adryanryan03-create.github.io/priceguard-studio/
- **Contract (StudioNet):** `0x155bb4CEd4F067fc104ee71B82c314612cC6D704`
- **Explorer:** https://explorer-studio.genlayer.com/address/0x155bb4CEd4F067fc104ee71B82c314612cC6D704
- **Contract source:** https://github.com/adryanryan03-create/priceguard-genlayer

The page is a single static `index.html` (plus `logo.svg`). It reads the
contract live in the browser with genlayer-js — no backend, no build
step, no caching — and renders every recorded price check with its two
source prices, deviation in bps, band verdict (INSIDE_BAND /
DEVIATION_FLAGGED / EXTRACTION_FAILED), lifecycle status, and any
challenges filed against it.
