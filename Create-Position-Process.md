## Deposit & Create a Position Process

This is a foundational step in the Optimex L2 Lending protocol, which allows users to deposit collateral (primarily Bitcoin) and create a position that can later be used for borrowing through Morpho's lending protocol. The process involves multiple stages with strict validation and security measures.

<img 
width="900"
height="600"
alt="CreatePosition" 
src="https://github.com/user-attachments/assets/502f1a14-580d-4d71-9cc9-fbfb554c0789" 
/>


##### Involved Participants and Modules

- **Optimex DApp**: Handles the deposit process to the Bitcoin Script Vault and prepares metadata to create a position.
- **Lending Solver**: Initiates the position creation process and submits the initial deposit metadata.
- **MPC**: Approves a position or reports an error through threshold signatures.
- **MorphoAdapter**: Acts as the central coordinator, routing operations to the appropriate handlers.
- **MorphoCollateralTracker**: Manages collateral-related operations and position lifecycle.

##### Prerequisite

- The `positionId` associated with the position must be in the `CREATE_POSITION` stage.

##### Process Flow

- Step 1: The user connects to the `Optimex DApp` and deposits `BTC` into the Bitcoin Script Vault.
- Step 2: The DApp:
  - Prepares the required metadata and generates a `positionId`.
  - Forwards a position creation request to the `Lending Solver`.
- Step 3: The Solver calls the `MorphoAdapter` contract to initiate position creation.
- Step 4: Contract's execution:
  - The request is forwarded to the `MorphoCollateralTracker` contract, where pre-checks are executed.
  - If successful, the `MorphoCollateralTracker` contract updates the position’s stage to `POSITION_CREATED` and emits an event to notify the `MPC Nodes`.
- Step 5: The MPC Nodes validate the position metadata and submit the result:
  - Step 5a (Approve):
    - The MPC Node calls the `MorphoAdapter` contract to approve the position with a threshold signature.
    - The approval is forwarded to the `MorphoCollateralTracker` contract for validation.
    - Upon success, the position’s stage is updated to `POSITION_APPROVED`, and relevant data is recorded.
    - Once approved, the user can submit a loan request.
  - Step 5b (Reject): If an error is detected, the MPC Node reports it with a threshold signature.
    - The error report is forwarded to the `MorphoCollateralTracker` contract for verification.
    - Upon success, the position’s stage is updated to `ERROR`, and relevant data is recorded.

Note: If the error occurs at the `POSITION_CREATED` stage, the user can submit a cancellation request for a refund.

