## Borrow Process

This process allows users to borrow loan tokens against their supplied collateral on Morpho's lending protocol. It is available for positions that have successfully supplied collateral and are in the active lending stage.
<p align="center">
  <img width="700" height="350" alt="Borrow" 
    src="https://github.com/user-attachments/assets/ce7c3f2e-21db-4b0c-aaf1-59cf27bc6f10" 
  />
</p>

##### Involved Participants and Modules

- **Optimex DApp**: Prepares the borrow request metadata.
- **APM**: Validates the borrow request before invoking the Morpho contract to complete the process.
- **Morpho**: Checks the position's health factor before approving and transferring loan tokens to the `Recipient`.
- **Validator**: Collects data events and tracks the user's position state on Morpho.

##### Prerequisite

- The `positionId` associated with the position must be in the `COLLATERAL_SUPPLIED` stage.

##### Process Flow

- Step 1: The user connects to the `Optimex DApp` and submits a borrow request.
- Step 2: The DApp prepares the required metadata, then prompts the user to sign and send the transaction to the `APM` contract.
- Step 3: Contract execution:
  - The `APM` performs pre-checks and then invokes the `Morpho` contract to borrow the loan tokens.
  - Upon success, the `Morpho` contract transfers the loan tokens to the specified `Recipient` and emits an event to notify the `Validator Nodes`.