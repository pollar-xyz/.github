<div align="center">

<img src="https://www.pollar.xyz/logo_pollar.png" alt="Pollar" width="96" />

# Pollar

### Let users pay, not learn crypto.

Multichain embedded wallets and onboarding for consumer apps.
One SDK to onboard your users and get them paying, on whichever chain you ship on.

<a href="https://docs.pollar.xyz"><strong>Documentation</strong></a> ·
<a href="https://demo.pollar.xyz"><strong>Live demo</strong></a> ·
<a href="https://www.pollar.xyz/interactive-demo"><strong>Interactive demo</strong></a> ·
<a href="https://www.pollar.xyz"><strong>Website</strong></a>

</div>

---

## Supported chains

| | Chain | Status |
|:-:|:--|:--|
| <img src="https://www.pollar.xyz/chains/stellar.png" width="22" /> | **Stellar** | Live |
| <img src="https://www.pollar.xyz/chains/solana.png" width="22" /> | **Solana** | Live |
| <img src="https://www.pollar.xyz/chains/polygon.png" width="22" /> | **Polygon** | Coming soon |
| <img src="https://www.pollar.xyz/chains/cardano.png" width="22" /> | **Cardano** | Coming soon |

Need a chain that is not on the list? Tell us at [hello@pollar.xyz](mailto:hello@pollar.xyz).

## What Pollar does

- **One integration, every chain.** Ship on Stellar or Solana today and add a chain later without changing your integration path. Each chain gets its own independent keypair; your code does not care.
- **Chain quirks, solved.** Stellar trustlines and reserves, Solana token accounts and rent, Polygon gas and allowances. Pollar handles the per-chain setup so your users never meet blockchain friction.
- **Funding modes for real funnels.** Immediate, Deferred and Manual activation let you control when you spend activation budget, so you do not fund inactive users.

## Quickstart

```bash
npm install @pollar/core @pollar/react
```

```tsx
import { PollarProvider } from '@pollar/react';

export default function Layout({ children }) {
  return (
    <PollarProvider client={{ apiKey: process.env.NEXT_PUBLIC_POLLAR_API_KEY! }}>
      {children}
    </PollarProvider>
  );
}
```

Your users sign in with social auth or a wallet, and Pollar creates, activates and funds their wallet according to the policy you set in the dashboard. Full guides and API reference in the [documentation](https://docs.pollar.xyz).

## Templates

Production-shaped starting points, ready to clone:

- [pollar-neobank-template](https://github.com/pollar-xyz/pollar-neobank-template)
- [pollar-commerce-template](https://github.com/pollar-xyz/pollar-commerce-template)
- [pollar-crowdfunding-template](https://github.com/pollar-xyz/pollar-crowdfunding-template)
- [pollar-telegram-shop-template](https://github.com/pollar-xyz/pollar-telegram-shop-template)

## Get in touch

- Docs: [docs.pollar.xyz](https://docs.pollar.xyz)
- Email: [hello@pollar.xyz](mailto:hello@pollar.xyz)
- X: [@pollar_xyz](https://x.com/pollar_xyz)
- Telegram: [Pollar Community](https://t.me/+UNn4rRkjk1Q2YjI5)

<div align="center">
<sub>Pollar: inspired by Stellar. Pronounced "po-lar" (single L). Built for a multichain world.</sub>
</div>
