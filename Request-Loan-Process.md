## Request Loan Process

This process enables users to borrow against their deposited collateral via Morpho's lending protocol. It applies to positions that have been approved and are ready for borrowing. The process consists of four main phases: request submission, approval, request fulfillment, and supply confirmation.

<img 
width="1000" 
height="500" 
alt="LoanRequest" 
src="https://github.com/user-attachments/assets/41b44573-b519-4e02-ace7-7f96df4d7863" 
/>


##### Involved Participants and Modules

- **Optimex DApp**: Prepares the loan request metadata.
- **Lending Solver**: Initiates the loan request and provides authorization.
- **Validator**: Approves the loan request, executes collateral supply on Morpho, and finalizes the request.
- **MorphoAdapter**: Acts as the central coordinator, routing operations to the appropriate handlers.
- **MorphoPositionTracker**: Manages loan positions and validation.
- **MorphoCollateralTracker**: Handles collateral operations and position lifecycle management.

##### Prerequisite

- The `positionId` associated with the position must meet one of the following conditions:
  - The position is in the `POSITION_APPROVED` stage, or
  - The position is in the `ERROR` stage with `lastMainStage = POSITION_APPROVED`.

##### Process Flow

- Step 1: The user connects to the `Optimex DApp` and submits a loan request.
- Step 2: The DApp prepares the required metadata and forwards the request to the `Lending Solver`.
- Step 3: The Solver calls the `MorphoAdapter` contract to initiate the loan request.
- Step 4: Contract execution:
  - The request is forwarded to the `MorphoPositionTracker` contract, where pre-checks are executed.
  - If successful, the `MorphoPositionTracker` contract updates the position’s stage to `LOAN_PENDING` and emits an event to notify the `Validator Nodes`.
- Step 5: The Validator Nodes validate the loan request and submit the result:
  - Approval:
    - Step 5a: The Validator Node calls the `MorphoAdapter` contract to approve the request using a threshold signature.
    - Step 6a: Contract execution:
      - The approval is forwarded to the `MorphoPositionTracker` contract for validation.
      - Upon success, the position’s stage is updated to `LOAN_APPROVED`, and emits an event to notify the `Validator Nodes`.
    - Step 7a: The Validator node calls the `OptimexBundle` contract (deployed on the Ethereum) to supply collateral on Morpho.
    - Step 8a: Contract execution:
      - `OptimexBundle` invokes the `OW_BTC` contract to transfer tokens to the `APM` contract.
      - `OptimexBundle` invokes the `APM` contract to request collateral supply.
      - The `APM` performs pre-checks, then calls the `Morpho` contract to supply OW_BTC as collateral and emits an event to notify `Validator Nodes`.
    - Step 9a: The Validator Node calls the `MorphoAdapter` contract to confirm collateral supply.
    - Step 10a: Contract execution:
      - The confirmation is forwarded to the `MorphoPositionTracker` contract for validation.
      - Upon success, the position’s stage is updated to `COLLATERAL_SUPPLIED`, and relevant data is recorded.
      - Once confirmed, the user can request to borrow assets on Morpho.
  - Reject:
    - Step 5b: The Validator Node reports an error using a threshold signature.
    - Step 6b: Contract execution:
      - The error report is forwarded to the `MorphoPositionTracker` contract for verification.
      - Upon success, the position’s stage is updated to `ERROR`, and relevant data is recorded.

Note: When a loan request is rejected by the validators, the user can either:
- Continue submitting requests until a validator approves the loan, or
- Submit a cancellation request for a refund.