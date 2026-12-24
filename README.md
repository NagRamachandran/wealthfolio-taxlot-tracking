# wealthfolio-taxlot-tracking

Public patch set and GitHub Actions workflow to build patched **Wealthfolio** Docker images for native **ARM64** (`ubuntu-24.04-arm`) and **AMD64** (`ubuntu-latest`) and publish them to GHCR.

## Included Patches (applied in order)

1. `patches/specific-id.patch` — Specific-ID tax-lot allocation via `brokerLotAllocation` metadata on SELL rows.
2. `patches/native-tax-lots.patch` — Native tax-lot tracking layered on top of `specific-id.patch`.
3. `patches/logical-profiles.patch` — Logical household profile selector (`X-WF-Logical-Profiles` + Unix socket).
4. `patches/account-liabilities.patch` — Holdings UI for real-estate assets, loan/credit-card liabilities, and `propertyFinancing` links.

## Build Workflow

Trigger **Build Patched Wealthfolio** manually from the Actions tab (or push to `main`). You can override the upstream tag (default: `v3.14.1`).

Built images are pushed to:
- `ghcr.io/nagramachandran/wealthfolio:<version>-arm64-patched`
