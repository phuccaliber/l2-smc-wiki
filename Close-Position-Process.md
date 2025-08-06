## Close a Position Process

This process allows users to close their positions after fully repaying their loans on Morpho. It is applicable to positions that have been actively used for borrowing and have reached the collateral supplied stage. The closure process consists of three main phases: request submission, approval, and execution.

<p align="center">
  <img width="850" height="500" alt="ClosePosition" 
    src="https://github.com/user-attachments/assets/d967dc77-24b6-425d-8f13-b343203d00a7"
  />
</p>

##### Involved Participants and Modules

- **Optimex DApp**: Prepares the close request metadata.
- **Lending Solver**: Initiates the close request and provides authorization.
- **MPC**: Executes the closure and releases locked funds.
- **Validator**: Verifies the loan position state and approves the close request with proof.
- **MorphoAdapter**: Acts as the central coordinator, routing operations to the appropriate handlers.
- **MorphoPositionTracker**: Handles loan position verification and approval.
- **MorphoCollateralTracker**: Handles the closure logic, collateral management, and position lifecycle.

##### Prerequisite

- The `positionId` associated with the position must meet the following conditions:
  - The loan has been fully repaid (no borrow shares or collateral remaining on Morpho), and
  - The position is in the `COLLATERAL_SUPPLIED` stage, or
  - The position is in the `ERROR` stage with `lastMainStage = COLLATERAL_SUPPLIED`.

##### Process Flow

- Step 1: The user connects to the `Optimex DApp` and submits a close request.
- Step 2: The DApp prepares the required metadata and forwards the request to the `Lending Solver`.
- Step 3: The Solver calls the `MorphoAdapter` contract to initiate the close request.
- Step 4: Contract execution:
  - The request is forwarded to the `MorphoCollateralTracker` contract, where pre-checks are executed.
  - If successful, the `MorphoCollateralTracker` contract updates the position’s stage to `CLOSE_PENDING` and emits an event to notify the `Validator Nodes`.
- Step 5: The Validator Nodes validate the close request and submit the result:
  - Approval:
    - Step 5a: The Validator Node calls the `MorphoAdapter` contract to approve the request using a threshold signature.
    - Step 6a: Contract execution:
      - The approval is forwarded to the `MorphoPositionTracker` contract for validation.
      - Upon success, the position’s stage is updated to `CLOSE_APPROVED`, and emits an event to notify the `MPC Nodes`.
    - Step 7a: The MPC Node invokes the Bitcoin Script Vault to release the locked funds back to the user.
    - Step 8a: The MPC Node calls the `MorphoAdapter` contract to finalize the close using a threshold signature.
    - Step 9a: Contract execution:
      - The request is forwarded to the `MorphoCollateralTracker` contract for validation.
      - Upon success, the position’s stage is updated to `CLOSED`, and relevant data is recorded.
      - Once closed, no further actions are allowed.
  - Reject:
    - Step 5b: The Validator Node reports an error using a threshold signature.
    - Step 6b: Contract execution:
      - The error report is forwarded to the `MorphoPositionTracker` contract for verification.
      - Upon success, the position’s stage is updated to `ERROR`, and relevant data is recorded.

Note: 
- If a close request is rejected by the Validator Nodes, the user can continue submitting new close requests until Validators approve and MPC releases the locked funds.
- If a close request is falsely submitted while the position still has outstanding debt on Morpho and the liquidation threshold is triggered, a liquidation request can be submitted after the position is marked as `ERROR`.