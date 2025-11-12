# Nexus Protocol

## Advanced Liquidity Infrastructure for Bitcoin DeFi**

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Stacks](https://img.shields.io/badge/Built%20on-Stacks-purple.svg)](https://stacks.co)
[![Clarity](https://img.shields.io/badge/Language-Clarity-orange.svg)](https://clarity-lang.org)

## Overview

Nexus Protocol is a next-generation decentralized exchange protocol that revolutionizes Bitcoin DeFi by providing comprehensive trading and liquidity infrastructure. Built on the Stacks blockchain, it combines traditional Automated Market Maker (AMM) functionality with advanced features including flash loans, time-weighted average pricing, multi-hop routing, and governance-driven yield farming.

## Key Features

### 🔄 **Advanced AMM Engine**

- Capital-efficient liquidity management
- Dynamic slippage protection mechanisms
- Multi-asset pool support with optimized pricing

### ⚡ **Flash Loan System**

- Instant, uncollateralized loans with callback mechanisms
- Atomic arbitrage opportunities
- Fee-based sustainability model

### 📊 **Price Oracle Infrastructure**

- Time-Weighted Average Price (TWAP) oracles
- Staleness protection and validation
- Real-time price impact monitoring

### 🌾 **Yield Farming Ecosystem**

- Liquidity incentive programs
- Compound reward mechanisms
- Stake-weighted distribution system

### 🏛️ **Governance Framework**

- Token-based voting system
- Parameter adjustment proposals
- Delegation and voting power management

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Nexus Protocol                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐  │
│  │   AMM Engine    │    │  Flash Loans    │    │ Governance  │  │
│  │                 │    │                 │    │             │  │
│  │ • Pool Mgmt     │    │ • Loan Tracking │    │ • Voting    │  │
│  │ • Swaps         │    │ • Callbacks     │    │ • Proposals │  │
│  │ • Liquidity     │    │ • Fee Collection│    │ • Staking   │  │
│  └─────────────────┘    └─────────────────┘    └─────────────┘  │
│                                                                 │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐  │
│  │ Price Oracles   │    │  Yield Farming  │    │ Emergency   │  │
│  │                 │    │                 │    │ Controls    │  │
│  │ • TWAP Calc     │    │ • Reward Dist   │    │ • Shutdown  │  │
│  │ • Price Updates │    │ • Stake Mgmt    │    │ • Circuit   │  │
│  │ • Validation    │    │ • Farm Creation │    │   Breakers  │  │
│  └─────────────────┘    └─────────────────┘    └─────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Contract Architecture

The protocol follows a modular architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Contract Structure                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Trait Definitions                                          │
│  ├── ft-trait (Fungible Token Interface)                   │
│  └── flash-loan-callback-trait (Flash Loan Callbacks)      │
│                                                             │
│  Core Data Storage                                          │
│  ├── pools (Pool Information & Reserves)                   │
│  ├── liquidity-providers (LP Positions & Rewards)          │
│  ├── governance-stakes (Voting Power & Delegation)         │
│  ├── flash-loans (Active Loan Tracking)                    │
│  └── yield-farms (Farming Pool Configuration)              │
│                                                             │
│  Function Categories                                        │
│  ├── Pool Management (Creation, Liquidity)                 │
│  ├── Trading Engine (Swaps, Multi-hop)                     │
│  ├── Flash Loan System (Borrowing, Callbacks)              │
│  ├── Yield Farming (Staking, Rewards)                      │
│  ├── Oracle System (Price Updates, TWAP)                   │
│  ├── Governance (Voting, Proposals)                        │
│  └── Emergency Controls (Shutdown, Safety)                 │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow

### 1. Pool Creation & Liquidity Provision

```mermaid
graph TD
    A[User] -->|create-pool| B[Nexus Protocol]
    B --> C[Validate Tokens]
    C --> D[Transfer Initial Liquidity]
    D --> E[Initialize Pool State]
    E --> F[Mint LP Tokens]
    F --> G[Update Provider Records]
    
    H[LP Provider] -->|add-liquidity| I[Calculate Shares]
    I --> J[Transfer Tokens]
    J --> K[Update Pool Reserves]
    K --> L[Mint Additional Shares]
```

### 2. Swap Execution Flow

```mermaid
graph TD
    A[Trader] -->|swap-exact-x-for-y| B[Validate Input]
    B --> C[Calculate Output]
    C --> D[Check Price Impact]
    D --> E[Execute Transfer In]
    E --> F[Update Pool State]
    F --> G[Execute Transfer Out]
    G --> H[Update Fee Metrics]
    H --> I[Emit Events]
```

### 3. Flash Loan Mechanism

```mermaid
graph TD
    A[Borrower] -->|flash-swap| B[Create Loan Record]
    B --> C[Transfer Tokens]
    C --> D[Execute Callback]
    D --> E[Validate Repayment]
    E --> F[Update Pool State]
    F --> G[Collect Fees]
    
    D --> H[Callback Contract]
    H --> I[Custom Logic]
    I --> J[Repay + Fee]
    J --> E
```

### 4. Governance Process

```mermaid
graph TD
    A[Token Holder] -->|stake-governance| B[Lock Tokens]
    B --> C[Calculate Voting Power]
    C --> D[Update Stake Record]
    
    E[Proposer] -->|propose-parameter-change| F[Verify Threshold]
    F --> G[Create Proposal]
    G --> H[Community Vote]
    H --> I[Execute Changes]
```

## Technical Specifications

### Core Constants

| Parameter | Value | Description |
|-----------|--------|-------------|
| `FEE-DENOMINATOR` | 10,000 | Basis points for fee calculations |
| `MAX-PRICE-IMPACT` | 200 | Maximum 2% price impact threshold |
| `FLASH-LOAN-FEE` | 10 | 0.1% flash loan fee |
| `ORACLE-VALIDITY-PERIOD` | 150 blocks | ~25 minutes oracle staleness limit |

### Error Codes

| Code | Error | Description |
|------|-------|-------------|
| `u1000` | `ERR-NOT-AUTHORIZED` | Unauthorized access attempt |
| `u1001` | `ERR-INSUFFICIENT-BALANCE` | Insufficient token balance |
| `u1003` | `ERR-POOL-NOT-FOUND` | Pool does not exist |
| `u1006` | `ERR-PRICE-IMPACT-HIGH` | Price impact exceeds threshold |
| `u1009` | `ERR-FLASH-LOAN-FAILED` | Flash loan repayment failed |

## Getting Started

### Prerequisites

- [Stacks CLI](https://docs.stacks.co/build-apps/getting-started/install-cli)
- [Clarinet](https://github.com/hirosystems/clarinet)
- Node.js 16+

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/nexus-protocol

# Install dependencies
npm install

# Run tests
clarinet test

# Deploy to testnet
clarinet deploy --testnet
```

### Basic Usage

#### Creating a Pool

```clarity
(contract-call? .nexus-protocol create-pool 
  .token-a 
  .token-b 
  u1000000    ;; Initial token A amount
  u2000000    ;; Initial token B amount
)
```

#### Adding Liquidity

```clarity
(contract-call? .nexus-protocol add-liquidity 
  u0          ;; Pool ID
  .token-a 
  .token-b 
  u500000     ;; Token A amount
  u1000000    ;; Token B amount
  u100        ;; Minimum shares
)
```

#### Executing Swaps

```clarity
(contract-call? .nexus-protocol swap-exact-x-for-y 
  u0          ;; Pool ID
  .token-a 
  .token-b 
  u100000     ;; Input amount
  u95000      ;; Minimum output
)
```

## Security Features

### 🛡️ **Built-in Protections**

- **Slippage Protection**: Automatic revert on excessive price impact
- **Oracle Validation**: Staleness checks prevent stale price manipulation
- **Emergency Shutdown**: Circuit breaker for critical situations
- **Access Controls**: Multi-level authorization system

### 🔒 **Flash Loan Security**

- **Atomic Execution**: All operations must complete in single transaction
- **Fee Requirements**: Mandatory fees prevent spam attacks
- **Callback Validation**: Strict callback contract verification

### ⚖️ **Governance Security**

- **Threshold Requirements**: Minimum stake requirements for proposals
- **Time Locks**: Delayed execution for critical changes
- **Delegation System**: Secure vote delegation mechanism

## API Reference

### Core Functions

| Function | Parameters | Returns | Description |
|----------|------------|---------|-------------|
| `create-pool` | `token-x`, `token-y`, `initial-x`, `initial-y` | `pool-id` | Creates new liquidity pool |
| `add-liquidity` | `pool-id`, `token-x`, `token-y`, `amount-x`, `amount-y`, `min-shares` | `shares` | Adds liquidity to pool |
| `swap-exact-x-for-y` | `pool-id`, `token-x`, `token-y`, `amount-x`, `min-y` | `output-amount` | Executes token swap |
| `flash-swap` | `pool-id`, `token-x`, `token-y`, `amount-x`, `callback-contract` | `loan-id` | Executes flash loan |

### Read-Only Functions

| Function | Parameters | Returns | Description |
|----------|------------|---------|-------------|
| `get-pool-details` | `pool-id` | `pool-info` | Returns comprehensive pool data |
| `get-twap-price` | `pool-id` | `price` | Returns time-weighted average price |
| `calculate-swap-output` | `pool-id`, `input-amount`, `is-x-to-y` | `output-info` | Calculates expected swap output |
| `calculate-rewards` | `pool-id`, `staker` | `rewards` | Returns pending yield rewards |

## Contributing

We welcome contributions! Please read our [Contributing Guidelines](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Stacks Foundation for the robust blockchain infrastructure
- Clarity language team for the secure smart contract environment
- Community contributors and early adopters
