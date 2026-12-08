# StreamPay

### Real-time payroll and token vesting, powered by Stellar.
**StreamPay is an open-source payroll and payment streaming platform built on Stellar and Soroban.** It enables startups, DAOs, and distributed organizations to pay employees and contributors through programmable payment streams, allowing funds to vest progressively and recipients to withdraw what they have earned.
We are building a more transparent and flexible approach to global payroll by combining blockchain-based payments, automated vesting, and practical payroll management tools.

## The Problem We're Solving
Traditional payroll systems are built around fixed payment cycles. Employees and contributors often have to wait until payday to access money they have already earned.
For startups, DAOs, and globally distributed teams, managing payroll and token vesting introduces additional challenges:
- **Delayed payments:** Contributors wait for scheduled payment dates instead of accessing earned funds progressively.
- **Expensive transfers:** International payments involve intermediary fees, exchange-rate costs, and unnecessary delays.
- **Manual vesting management:** Organizations rely on spreadsheets to track token allocations, vesting schedules, and employee departures.
- **Limited transparency:** Employees cannot independently verify their accrued compensation or remaining vested balances.
- **Complex payroll operations:** Paying multiple contributors requires repetitive transactions and manual financial record-keeping.


## Our Solution
StreamPay transforms traditional payroll into programmable payment streams.
Organizations deposit funds into Soroban smart contracts, which manage payment schedules and enforce vesting conditions. Contributors can monitor their streams and withdraw available funds without waiting for a conventional payday.

Our platform brings together three essential components:
- **Smart Contracts:** Manage payment streams, token vesting, escrow, withdrawals, and cancellations directly on Stellar.
- **Backend Infrastructure:** Handles wallet authentication, payroll processing, blockchain event indexing, organization management, and accounting reports.
- **Web Application:** Provides the interface through which employers and contributors interact with the StreamPay ecosystem.

## Key Features
### Continuous Payment Streaming
Payments accumulate progressively over time, allowing contributors to withdraw vested funds whenever they choose.

### Programmable Token Vesting
Organizations can establish vesting schedules with configurable start dates, end dates, and cliffs.

### Batch Payroll
Create up to 20 payment streams in a single Soroban transaction, simplifying payroll distribution across multiple contributors.

### Transparent Withdrawals
Recipients can independently access and verify their available balances through on-chain contract operations.

### Flexible Stream Management
Support for stream cancellations, top-ups, and recipient transfers, with contract-enforced authorization rules.

### Wallet-Based Authentication
Users authenticate through their Stellar wallets rather than traditional password-based authentication.

### Payroll Analytics and Reporting
Organizations can monitor payment activity, track accrued compensation, and export accounting reports.

### Non-Custodial Architecture
Employers authorize transactions through their wallets, and the backend does not hold user private keys or custody payment funds.

---

## How StreamPay Works

```mermaid
flowchart TD
    A[Organization] --> B[Creates Payroll]
    B --> C[Uploads Payroll CSV]
    C --> D[Backend Validates Recipients]
    D --> E[Builds Batch Transactions]
    E --> F[Employer Signs with Stellar Wallet]
    F --> G[Soroban Smart Contract]
    G --> H[Funds Escrowed]
    H --> I[Payments Vest Over Time]
    I --> J[Contributor Withdraws Funds]
    G --> K[Contract Events]
    K --> L[Backend Indexer]
    L --> M[Dashboards and Accounting Reports]
```

The Soroban smart contract serves as the source of truth for payment streams. The backend indexes contract events and makes the information available to the web application for monitoring and reporting.

---

## Our Technology Stack

We leverage the Stellar ecosystem and modern development technologies to build a reliable and accessible payment infrastructure.

| Technology | Role |
|---|---|
| Stellar | Blockchain and payment infrastructure |
| Soroban | Smart contract execution |
| Rust | Smart contract development |
| TypeScript | Backend and application development |
| NestJS | Backend API framework |
| Next.js | Web application |
| PostgreSQL | Application and indexing database |
| Prisma | Database ORM |
| Stellar SDK | Wallet authentication and blockchain interaction |
| Docker | Development and deployment infrastructure |

---

## Our Repositories

StreamPay is organized into three core repositories, each responsible for a different part of the ecosystem.

### 1. Smart Contracts

**[`streampay-contracts`](https://github.com/streampay/streampay-contracts)**

<badge color="success">Rust · Soroban</badge>

The on-chain foundation of StreamPay.

This repository contains the Soroban `stream` contract responsible for managing payment streams and enforcing vesting rules.

Key responsibilities:

- Create individual payment streams.
- Process batch payroll transactions.
- Calculate vested and withdrawable balances.
- Enforce configurable vesting cliffs.
- Handle withdrawals and stream cancellations.
- Support stream top-ups and recipient transfers.
- Emit events for backend indexing.

### 2. Backend API

The backend infrastructure connecting the web application to Stellar.
Key responsibilities:

- Wallet-based authentication.
- Organization and membership management.
- Payroll CSV imports and validation.
- Unsigned batch transaction generation.
- Soroban event indexing.
- Stream and payroll analytics.
- Accounting reports and exports.

### 3. Web Application
The user-facing application through which organizations and contributors interact with StreamPay.
Its role includes:
- Employer payroll management.
- Contributor payment dashboards.
- Stellar wallet connectivity.
- Payroll transaction signing.
- Stream monitoring and vesting information.
- Payment history and balance visibility.

---



| Area | Contribution Opportunities |
|---|---|
| Soroban Development | Rust smart contracts, contract optimization, authorization, and security. |
| Backend Engineering | API development, payroll processing, indexing, and database improvements. |
| Frontend Engineering | Dashboard development, wallet integration, and user experience improvements. |
| Testing | Unit tests, integration tests, contract testing, and edge-case validation. |
| Documentation | Developer guides, API references, architecture documentation, and tutorials. |
| Developer Experience | CI/CD improvements, tooling, and local development workflows. |

Whether you are experienced with Rust and Soroban or interested in learning about Stellar development, there are opportunities to contribute.

**Start here:**
- Explore our repositories.
- Check open issues and contribution guidelines.
- Pick up a scoped issue.
- Submit a pull request.
- Participate in discussions and improve the ecosystem.

---

## Our Vision

We believe money should move as freely as the people who earn it.

Our vision is to make continuous payments and programmable compensation accessible to organizations of all sizes, enabling a future where salaries, contributor rewards, and token vesting are transparent, flexible, and built around the people receiving them.

StreamPay is working toward a more accessible global payment infrastructure where earning and accessing money are no longer restricted by traditional payroll cycles.

---
