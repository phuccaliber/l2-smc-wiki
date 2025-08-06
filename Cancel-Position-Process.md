## Cancel a Position Process

This process allows users to cancel their positions before they enter the lending phase. It is available for positions that are still in the early stages and have not been used for borrowing. The cancellation process consists of two main phases: request submission and execution.

Additionally, if a position is marked as ERROR due to malicious or incorrect deposit/position metadata reported by MPC Nodes, cancellation becomes the only available option for users to request a refund of their deposited collateral.

<p align="center">
  <img width="900" height="500" alt="CancelPosition" 
    src="https://github.com/user-attachments/assets/a73dc118-b615-4c5b-be56-8faf303e709c" 
  />
</p>

##### Involved Participants and Modules

- **Optimex DApp**: Prepares the cancellation request metadata.
- **Lending Solver**: Initiates the cancellation request and provides authorization.
- **MPC**: Executes the cancellation and releases locked funds.
- **MorphoAdapter**: Acts as the central coordinator, routing operations to the appropriate handlers.
- **MorphoCollateralTracker**: Handles the cancellation logic, collateral management, and position lifecycle.

##### Prerequisite

- The `positionId` associated with the position must meet one of the following conditions:
  - The position is in the `POSITION_APPROVED` stage, or
  - The position is in the `ERROR` stage with `lastMainStage = POSITION_CREATED || POSITION_APPROVED`.

##### Process Flow

- Step 1: The user connects to the `Optimex DApp` and submits a cancellation request.
- Step 2: The DApp prepares the required metadata and forwards the request to the `Lending Solver`.
- Step 3: The Solver calls the `MorphoAdapter` contract to initiate the cancellation request.
- Step 4: Contract execution:
  - The request is forwarded to the `MorphoCollateralTracker` contract, where pre-checks are executed.
  - If successful, the `MorphoCollateralTracker` contract updates the position’s stage to `CANCEL_PENDING` and emits an event to notify the `MPC Nodes`.
- Step 5: The MPC Nodes validate the cancellation request and submit the result:
  - Approval:
    - Step 5a: The MPC Node invokes the Bitcoin Script Vault to release the locked funds back to the user.
    - Step 6a: The MPC Node calls the `MorphoAdapter` contract to close the position using a threshold signature.
    - Step 7a: Contract execution:
      - The close request is forwarded to the `MorphoCollateralTracker` contract for validation.
      - Upon success, the position’s stage is updated to `CLOSED`, and relevant data is recorded.
      - Once closed, no further actions are allowed.
  - Reject:
    - Step 5b: The MPC Node reports an error using a threshold signature.
    - Step 6b: Contract execution:
      - The error report is forwarded to the `MorphoCollateralTracker` contract for verification.
      - Upon success, the position’s stage is updated to `ERROR`, and relevant data is recorded.

Note: There are three possible scenarios related to position cancellation:
- If a position is marked as `ERROR` with `lastMainStage = POSITION_CREATED`, cancellation is the only option. If MPC Nodes report an error for a cancellation request, the user can continue submitting requests until MPC approves the release of locked funds.
- If a position is marked as `POSITION_APPROVED` and a cancellation request is reported as an error by MPC Nodes, User can either:
  - Submit another cancellation request, or
  - Proceed to request a loan.