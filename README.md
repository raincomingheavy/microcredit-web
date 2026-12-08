# MicroCredit — Reputation-Based Micro-Lending on Stellar

MicroCredit is a standalone Next.js frontend application for reputation-driven, decentralized micro-lending on the Stellar and Soroban network, featuring SEP-10 wallet authentication, borrower/lender/admin dashboards, trust-score analytics, and tax/receipt exports.

> Derived from the MIT-licensed [thisisouvik/trustlend-stellar](https://github.com/thisisouvik/trustlend-stellar) repository, split to a standalone Next.js frontend and rebranded as MicroCredit.

---

## Features

- **Reputation-Driven Credit Scoring** — Transparent creditworthiness grounded in verifiable repayment and activity metrics.
- **Multi-Wallet Authentication** — Connect Stellar wallets via SEP-10 challenge signing (`Varial`, `Freighter`, `xBull`, `Albedo`, WalletConnect).
- **Borrower, Lender & Admin Workspaces** — Dedicated portals for loan requests, repayments, pool liquidity, risk parameter management, and PDF tax/loan receipts.
- **Dark / Light Design System** — Built with Next.js 16 App Router, React 19, Tailwind CSS v4, and Framer Motion.

---

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

### 3. Run development server & production build

```bash
npm run dev      # Start Next.js dev server
npm run build    # Build production Next.js bundle
npm run start    # Start production server
```

---

## License

Licensed under the [MIT License](LICENSE) — © TrustLend & MicroCredit Contributors.
