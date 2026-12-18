# What Can They See? — AnomaPay Privacy Receipt Simulator

An educational, mobile-first web simulator built for the **BNB Chain Privacy Hackathon**, **AnomaPay track** ("privacy education or onboarding").

**Privacy is not magic. It has edges.**

One example payment (50 USDT from Rani to Budi) is shown in three modes — Transparent, Shielded, and Shielding/Unshielding. Tap each line of the receipt to see who can see what: the public on-chain observer, the receiver, and the proving/transaction service.

## What it teaches

- **Shielded transfers hide** sender identity, transaction amount, and receiver identity.
- **The edges stay visible**: deposit/withdrawal addresses during shielding/unshielding, including addresses interacting with forwarder contracts via Permit2.
- **Proving services see metadata** (witness data during processing) but cannot steal funds — the private key stays on the user's system.
- A 30-second anti-scam checklist for first-time users in Indonesia (fake links and fake admins cause most losses).
- A 3-question comprehension check with a shareable result.

All privacy claims follow the official documentation: https://docs.anoma.net/anoma-pay-privacy-guarantees (last updated 2 Apr 2026).

## Safety by design

- No wallet connection, no login, no real funds, no transactions.
- Example data only. Nothing is collected or sent anywhere.
- English primary with an Indonesian (Bahasa Indonesia) toggle.

## Run it

Open `index.html` in any browser, or serve the folder statically (e.g. GitHub Pages). Single file, no build step, no dependencies, works offline after load.

## Author

Randy A. Syahril ([@Cot5Cot](https://x.com/Cot5Cot)) — QA tester and community moderator, Indonesia. Mobile-first on purpose: built for the phone-first users who need privacy education most.
