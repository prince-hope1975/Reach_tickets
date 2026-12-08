# Reach Tickets

On-chain event ticketing protocol on Algorand built with Reach smart contracts, Next.js, and TypeScript.

## Overview

Reach Tickets issues and transfers event tickets as on-chain assets on Algorand. The Reach smart contract enforces ticket allocation and transfer state transitions, paired with a Next.js web interface for event organizers and attendees.

## Architecture

- **Smart contracts (`smartcontract/`, `build/`):** Reach smart contract definitions and compiled backend modules connected via `@reach-sh/stdlib`.
- **Frontend (`pages/`, `Components/`, `context.tsx`, `helpers/`):** Next.js 12, React 18, TypeScript, Material UI, Tailwind CSS, and Firebase for event metadata.

## Local setup

```bash
yarn install
yarn dev
```
