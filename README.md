# CorridorReceipt

**A freelancer payout desk on Celo mainnet, built for the Celo "Agents Open for Business" hackathon (Stablecoin Corridors track, Textile FX).**

A client posts a small job with a budget in USD₮. An AI agent acts as the desk: it checks the delivered work first, and only then converts the budget into the freelancer's local stablecoin through Textile FX and pays the freelancer's wallet directly. Every step leaves an on-chain receipt that anyone can verify.

## Live run (completed on Celo mainnet)

- Agent wallet: `0x18786425fE6BeA602e1C52e8D3eC2EE370DA783b`
- Registered on ERC-8004: agent ID **10140**
- ReceiptDesk contract: `0x8cf5ead2e4a1d13135d801620c04d77dfd662353`
- Job: translation of the project announcement into Indonesian, by freelancer Akrash Imran (@M3W5l)
- Conversion: $5.00 USD₮ → 92,344.94 IDRX via Textile FX, carrying the attribution tag `celo_66b8ddd24100`
- Payment: exactly 80,000 IDRX paid to the freelancer, tx `0x90819608c2c061f0f7a36ed88f33ebbb4d51ec1c07b3d477e81d863c38d5fcee`
- Receipt #1 written on chain, tx `0xb152c418baf2b50a1bad2934b20160145db1a3d482a4903da3b571594ce92e85`

## Demo

Video walkthrough: https://youtu.be/9FLrUpR3Ios

## How it works

1. The desk takes a job with a budget cap (the live run was capped at $10).
2. The freelancer delivers the work.
3. The agent verifies the delivery before any money moves. If the work is not delivered, the funds never move.
4. The desk converts USD₮ to the local stablecoin (IDRX in this corridor) through Textile FX.
5. The freelancer is paid, and the desk writes an on-chain receipt binding the job, the conversion, and the payment.

## Honest limitations

The x402 verification leg is currently a stub; in the live run, verification was the agent's own content check of the delivered translation. This is stated openly here and in the submission.

## Built with

Celo mainnet, ERC-8004 agent identity, Textile FX, IDRX.
