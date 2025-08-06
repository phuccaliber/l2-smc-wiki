## Repay Process

This process allows users to repay their borrowed loan tokens on Morpho's lending protocol, reducing their debt and improving their position’s health factor. It is available for positions that have active borrows and are in the collateral supplied stage.

<p align="center">
  <img width="560" height="320" alt="Repay" src="https://github.com/user-attachments/assets/c0fecd71-ee62-45a2-ac9c-ebaa6c8cb1b9" />
</p>

##### Involved Participants and Modules

- **Optimex DApp**: Prepares the repay request metadata.
- **APM**: Validates the repay request before invoking the Morpho contract to complete the process.
- **Morpho**: Processes the repayment and updates the position’s health factor.
- **Validator**: Collects data events and tracks the user's position state on Morpho.

##### Prerequisite

- The `positionId` associated with the position must be in the `COLLATERAL_SUPPLIED` stage.

##### Process Flow

- Step 1: The user connects to the `Optimex DApp` and submits a repay request.
- Step 2: The DApp prepares the required metadata, then prompts the user to sign and send the transaction to the `APM` contract.
- Step 3: Contract execution:
  - The `APM` performs pre-checks and then invokes the `Morpho` contract to repay the loan tokens.
  - Upon success, the `Morpho` contract updates the position’s state and emits an event to notify the `Validator Nodes`.