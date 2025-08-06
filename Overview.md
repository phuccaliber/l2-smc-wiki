## Optimex Lending Protocol

### Introduction

The `Optimex Lending Protocol` is a cross-chain lending framework designed to facilitate secure, efficient, and scalable lending operations within the decentralized finance (DeFi) ecosystem. Built on the foundation of the broader `Optimex Protocol` and leveraging the security of MPC-based operations, it specifically focuses on enabling users to borrow against their Bitcoin (BTC) collateral. To achieve this, the protocol leverages Morpho Blue's lending infrastructure, delivering efficient, secure, and transparent lending services. With integrated liquidation mechanisms through `Optimex Swap`, the protocol ensures robust risk management and efficient liquidation processes, making it a comprehensive solution for the evolving DeFi landscape.

### Core Features

- Bitcoin-Backed Lending: Users can deposit BTC as collateral and borrow stablecoins or other supported assets.
- Automated Liquidation: Built-in mechanisms ensure protocol solvency by liquidating positions:
  - When the borrowing reaches the market-defined liquidation threshold, or
  - When the loan term expires.

### Smart Contract Architecture

<img width="1200" 
height="600" 
alt="Optimex-Lending" 
src="https://github.com/user-attachments/assets/a8e63a5c-c333-4d1a-a759-e564195258b3" 
/>

#### Optimex Lending (Ethereum)

The `Optimex Lending` protocol on Ethereum consists of several key contracts:

1. `OptimexProtocol` – Manages roles and access control.
2. `MorphoManagement` – Handles APM creation and validator assignments.
3. `AccountPositionManager (APM)` – Manages individual user positions.
4. `OW_BTC` - The wrapped Bitcoin token used as collateral.
5. `LendingLiquidation` - Handles liquidation processes.
6. `OptimexBundle` - Manages the process of supplying collateral.

#### Optimex Lending (Optimex)

The `Optimex Lending` protocol on Optimex consists of several key contracts:

1. `Management` – Manages access permissions, protocol status, supported tokens, and networks.
2. `MorphoAdapter` – Acts as the primary interface and orchestrator for all lending operations.
3. `MorphoCollateralTracker` – Handles all collateral-related operations.
3. `MorphoPositionTracker` – Manages loan-specific operations and integrates with the Morpho protocol.

#### Optimex Swap (Optimex)

The Optimex Swap protocol on Optimex consists of several key contracts. In this context, we highlight the main contract that serves as the gateway:

1. `Router` – Serves as the primary interface and orchestrator for all Optimex swap operations.