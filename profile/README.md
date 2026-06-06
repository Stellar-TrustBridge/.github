<div align="center">

<img src="https://img.shields.io/badge/Stellar-Soroban-7B2FBE?style=for-the-badge&logo=stellar&logoColor=white" />
<img src="https://img.shields.io/badge/Open%20Source-Contribution-00B4D8?style=for-the-badge" />
<img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" />

# 🛰️ TrustBridge

### Preventing `PAYMENT_NO_TRUST` failures in Stellar-powered open source contribution workflows.

**TrustBridge** is an open source toolchain that ensures contributors in Stellar-funded open source programs — such as [Stellar Community Fund](https://communityfund.stellar.org/) waves and [Soroban Quest](https://quest.stellar.org/) bounties — have valid USDC trustlines and sufficient XLM reserves **before** payout time.

We eliminate the silent failure: contributor gets assigned, does the work, wave ends — and the payout bounces.

</div>

---

## 🧭 The Problem

Stellar-based open source incentive programs (like **SCF Dev Waves**) pay contributors in USDC at the end of each wave. But a Stellar payment fails with a `PAYMENT_NO_TRUST` error if the recipient hasn't manually established a USDC trustline on their account.

This creates a painful, invisible failure mode:

```
❌  Wave ends
❌  Automated payout triggered  
❌  tx fails → PAYMENT_NO_TRUST
❌  Contributor goes unpaid
❌  Maintainer has to manually chase and retry
```

No error is surfaced to the contributor. No warning is given at assignment time. The problem only surfaces *after* the work is done.

**TrustBridge fixes this at the source** — the moment a contributor is assigned to an issue.

---

## 🧱 Repositories

This organisation hosts three repositories that work together as a complete system:

| Repository | Description | Stack |
|---|---|---|
| [`trustbridge-action`](https://github.com/trustbridge-stellar/trustbridge-action) | GitHub Action — checks trustlines and XLM reserves at issue assignment | TypeScript, Node.js |
| [`trustbridge-dashboard`](https://github.com/trustbridge-stellar/trustbridge-dashboard) | Web dashboard — contributor registration, maintainer payout readiness view | Next.js 14, Tailwind, Prisma |
| [`trustbridge-contract`](https://github.com/trustbridge-stellar/trustbridge-contract) | Soroban smart contract — on-chain GitHub ↔ Stellar address registry | Rust, Soroban SDK |

---

## 🔁 How It Works

```
┌─────────────────────────────────────────────────────┐
│              Contributor Flow                        │
│                                                      │
│  1. Contributor registers their Stellar G-address    │
│     via trustbridge-dashboard (GitHub OAuth)         │
│                                                      │
│  2. Address is saved to Soroban contract on-chain    │
│     (trustbridge-contract)                           │
│                                                      │
│  3. Contributor is assigned to a GitHub issue        │
│                                                      │
│  4. trustbridge-action fires automatically           │
│     → Queries Horizon API for their account          │
│     → Checks: account funded? trustline set? XLM ok? │
│                                                      │
│  5a. ✅ All good → issue comment: "Ready for payout" │
│  5b. ❌ Issue found → issue comment with exact steps │
│       to fix (add trustline, fund account, etc.)     │
└─────────────────────────────────────────────────────┘
```

The maintainer never has to chase contributors manually. The contributor knows exactly what to fix, right on the issue — at the time of assignment, not the time of payment.

---

## 📦 Repository Breakdown

### [`trustbridge-action`](https://github.com/trustbridge-stellar/trustbridge-action)

The core product. A GitHub Action written in TypeScript that integrates directly into any repository's CI.

**What it does:**
- Triggers on `issues: [assigned]` events
- Looks up the contributor's registered Stellar address from `trustbridge-contract` or a configured input
- Calls the Stellar Horizon API to validate the account
- Checks for USDC trustline existence
- Checks for minimum XLM reserve (default: 1.5 XLM)
- Posts a formatted Markdown comment on the issue with status badges and remediation links
- Optionally fails the CI (`fail_on_missing: true`) to block assignment until the contributor is ready

**Quick setup in your repo:**

```yaml
# .github/workflows/trustline-check.yml
name: Trustline Pre-Flight Check

on:
  issues:
    types: [assigned]

jobs:
  check-trustline:
    runs-on: ubuntu-latest
    steps:
      - uses: trustbridge-stellar/trustbridge-action@v1
        with:
          stellar_address_input: ${{ steps.lookup.outputs.address }}
          github_token: ${{ secrets.GITHUB_TOKEN }}
          fail_on_missing: true
```

---

### [`trustbridge-dashboard`](https://github.com/trustbridge-stellar/trustbridge-dashboard)

A Next.js web application with two audiences: **contributors** who register their Stellar address, and **maintainers** who monitor wave payout readiness.

**Contributor view:**
- GitHub OAuth login
- Register or update your Stellar G-address
- Live trustline status checker with real-time Horizon API feedback
- Step-by-step guide to create a USDC trustline (Lobstr, Stellar Lab)

**Maintainer view:**
- Full table of all registered contributors
- Colour-coded payout readiness: ✅ Ready / ⚠️ Low Reserve / ❌ Not Ready
- "Re-check all" button for batch Horizon queries
- CSV export for wave payout preparation

**Live instance:** `https://trustbridge.stellar.community` *(coming soon)*

---

### [`trustbridge-contract`](https://github.com/trustbridge-stellar/trustbridge-contract)

A Soroban smart contract deployed on Stellar that serves as the decentralised, on-chain registry mapping GitHub usernames to Stellar G-addresses.

This is the trust layer. Instead of relying on a centralised database, the mapping lives on-chain — verifiable, permissionless, and permanent.

**Contract functions:**
- `register(github_username, stellar_address)` — contributor registers their address (proves ownership via signature)
- `get_address(github_username)` → returns the registered Stellar address
- `verify(github_username)` — admin marks a contributor as identity-verified
- `get_all_registered()` — admin batch lookup for the dashboard
- `get_stats()` — total and verified contributor counts

**Deployed on:**
- Testnet: `C...` *(address TBD on deployment)*
- Mainnet: `C...` *(address TBD on deployment)*

---

## 🚀 Getting Started

### For Contributors (register your address)

1. Visit the [TrustBridge Dashboard](https://trustbridge.stellar.community)
2. Sign in with your GitHub account
3. Enter your Stellar G-address
4. Check your trustline status — fix any issues shown
5. You're ready for automated payouts ✅

### For Maintainers (add to your repo)

1. Add the action to your `.github/workflows/` directory (see snippet above)
2. Configure inputs for your asset (USDC by default)
3. Point `stellar_address_input` at your registry of choice (on-chain contract or dashboard API)
4. That's it — contributors get alerted automatically on assignment

### For Developers (run locally)

See individual repository READMEs for full local development setup:

- [trustbridge-action — local dev guide](https://github.com/trustbridge-stellar/trustbridge-action#development)
- [trustbridge-dashboard — local dev guide](https://github.com/trustbridge-stellar/trustbridge-dashboard#development)
- [trustbridge-contract — local dev guide](https://github.com/trustbridge-stellar/trustbridge-contract#development)

---

## 🌐 Stellar Ecosystem Context

TrustBridge was built specifically to support the **Stellar Soroban open source contribution ecosystem**, including:

- [Stellar Community Fund (SCF)](https://communityfund.stellar.org/) — wave-based grants paid in USDC
- [Stellar Quest](https://quest.stellar.org/) — bounty-style learning rewards
- Any GitHub-integrated project paying contributors via Stellar

The `PAYMENT_NO_TRUST` error is [documented in the Stellar developer docs](https://developers.stellar.org/docs/data/horizon/api-reference/errors/result-codes/transactions) but has no automated prevention mechanism in existing tooling. TrustBridge fills that gap.

---

## 🤝 Contributing

We welcome contributions to any of the three repositories. TrustBridge itself is built with the same open-source contributor workflow it is designed to protect.

**Before contributing:**
1. Register your Stellar address on the [TrustBridge Dashboard](https://trustbridge.stellar.community) so you're ready for any future USDC bounties
2. Read the `CONTRIBUTING.md` in the relevant repository
3. Look for issues tagged `good first issue` or `help wanted`

**Contribution areas:**
- 🐛 Bug fixes and edge case handling in the Horizon API integration
- 🌍 Support for assets beyond USDC (e.g. EURC, AQUA, yXLM)
- 🔌 Integrations with other GitHub project management tools (ZenHub, Linear)
- 📖 Documentation and translated guides for non-English contributors
- 🧪 Test coverage improvements across all three repos

---

## 🛡️ Security

If you discover a security vulnerability in any TrustBridge repository, **do not open a public issue**. Please email `security@trustbridge.dev` with details. We follow responsible disclosure and will acknowledge reports within 48 hours.

---

## 📜 License

All TrustBridge repositories are released under the **MIT License** unless stated otherwise in the individual repo.

---

## 🙏 Acknowledgements

Built with and for the Stellar developer community. Thanks to the [Stellar Development Foundation](https://stellar.org) for Soroban, the Horizon API, and the open infrastructure that makes projects like this possible.

---

<div align="center">

Made with ☀️ for the Stellar ecosystem

[Dashboard](https://trustbridge.stellar.community) · [Docs](https://docs.trustbridge.dev) · [Twitter / X](https://x.com/trustbridge_xyz) · [Discord](https://discord.gg/trustbridge)

</div>
