# Inception Engine Systems · Micro-Tools Release Notice · `v2.1.0` (2026-12-15 14:00 UTC)

If you previously cloned any **Inception Engine Systems** or legacy **WholeTroutMedia** archive repository (`open-source-micro-tools`, `open-source-bounties`, or `oss-verification-sandbox`), pull the latest `main` branch (`git pull origin main`) or download the `v2.1.0` release tag for key upgrades:

1. **Runnable `STIR + IESCS` Agentic Wire Protocol SDK (`X-Inception-Rosetta-Upgrade: STIR-IESCS/1.0`)**:
   - Zero-dependency Python stdlib implementation of **STIR-1.0** (ternary Kleene logic `{-1, 0, +1}` and CRC32C framing) and **IESCS** (compact `&domain:op{...}` call-words that automatically expand into plain-English human audit receipts).
   - Available directly at [`apps/000-stir-iescs-protocol-sdk/engine.py`](./apps/000-stir-iescs-protocol-sdk/engine.py) and in [`open-source-bounties/kits/stir-iescs-agent-protocol/stir_iescs.py`](https://github.com/WholeTroutMedia/open-source-bounties/blob/main/kits/stir-iescs-agent-protocol/stir_iescs.py).
2. **Maintainer Bot-Shield (`v2.1`) & Public Defense Kits**:
   - The zero-dependency GitHub Actions workflow [`open-source-bot-shield.yml`](https://github.com/WholeTroutMedia/open-source-bounties/blob/main/.github/workflows/open-source-bot-shield.yml) (also mirrored at `templates/open-source-bot-shield.yml`) is live at both paths so maintainers can copy-paste it in one step to block automated spam PRs.

## Quick Upgrade Commands for Existing Clones
```bash
git fetch --all --tags
git pull origin main
python3 apps/000-stir-iescs-protocol-sdk/verify_app.py
```
