## Contract Interfaces

### Morpho Adapter

#### Query functions

##### getCollateralTracker

```solidity
function getCollateralTracker() external view returns (address tracker)
```

Returns the latest address of the MorphoCollateralTracker contract.

**Return Values:**

| Name    | Type    | Description                                         |
| ------- | ------- | --------------------------------------------------- |
| tracker | address | The address of the MorphoCollateralTracker contract |

##### getPositionTracker

```solidity
function getPositionTracker() external view returns (address tracker)
```

Returns the latest address of the MorphoPositionTracker contract.

**Return Values:**

| Name    | Type    | Description                                       |
| ------- | ------- | ------------------------------------------------- |
| tracker | address | The address of the MorphoPositionTracker contract |

##### getHandlerOf

```solidity
function getHandlerOf(bytes32 positionId) external view returns (
    address cTracker,
    string memory typeOfCollateral,
    address pTracker,
    string memory typeOfPosition
)
```

Returns the handlers and their types associated with a given `positionId`.

**Parameters:**

| Name       | Type    | Description                                   |
| ---------- | ------- | --------------------------------------------- |
| positionId | bytes32 | The unique identifier of the Optimex position |

**Return Values:**

| Name             | Type    | Description                                         |
| ---------------- | ------- | --------------------------------------------------- |
| cTracker         | address | The address of the MorphoCollateralTracker contract |
| typeOfCollateral | string  | The type of the MorphoCollateralTracker as a string |
| pTracker         | address | The address of the MorphoPositionTracker contract   |
| typeOfPosition   | string  | The type of the MorphoPositionTracker as a string   |

##### getPositionIdByAccount

```solidity
function getPositionIdByAccount(bytes32 marketId, bytes calldata account) external view returns (bytes32 positionId)
```

Returns the `positionId` associated with a given `marketId` and `account`.

**Parameters:**

| Name     | Type    | Description                                                      |
| -------- | ------- | ---------------------------------------------------------------- |
| marketId | bytes32 | The unique identifier of the market                              |
| account  | bytes   | The address of the account for which to retrieve the position ID |

**Return Values:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |

##### getOptimexPosition

```solidity
function getOptimexPosition(bytes32 positionId) external view returns (OptimexPosition memory metadata)
```

Returns the Optimex position details for a given `positionId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |

**Return Values:**

| Name     | Type            | Description                                                     |
| -------- | --------------- | --------------------------------------------------------------- |
| metadata | OptimexPosition | An OptimexPosition struct containing the position's stored data |

##### getPositionStage

```solidity
function getPositionStage(bytes32 positionId) public view returns (uint256 stage)
```

Returns the current stage of a specified `positionId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |

**Return Values:**

| Name  | Type    | Description                       |
| ----- | ------- | --------------------------------- |
| stage | uint256 | The current stage of the position |

##### getLastMainStage

```solidity
function getLastMainStage(bytes32 positionId) external view returns (uint256 stage)
```

Returns the last main stage of a specified `positionId`.

Note: When a position is `CLOSED` or `LIQUIDATED`, the `lastMainStage` will be clear.

**Parameters:**

| Name       | Type    | Description                                |
| ---------- | ------- | ------------------------------------------ |
| positionId | bytes32 | A unique identifier assigned to a position |

**Return Values:**

| Name  | Type    | Description                         |
| ----- | ------- | ----------------------------------- |
| stage | uint256 | The last main stage of the position |

##### getSettlementPresigns

```solidity
function getSettlementPresigns(bytes32 positionId) external view returns (SettlementPresign[] memory presigns)
```

Retrieves the submitted settlement presigns for a specific `positionId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |

**Return Values:**

| Name     | Type                | Description                                                               |
| -------- | ------------------- | ------------------------------------------------------------------------- |
| presigns | SettlementPresign[] | An array of `SettlementPresign` structs containing settlement information |

##### getRequestStatus

```solidity
function getRequestStatus(bytes32 positionId, bytes32 requestId, uint8 typeOfRequest) external view returns (uint256 state)
```

Returns the status of a specific request type for a given `positionId` and `requestId`.

**Parameters:**

| Name          | Type    | Description                                                                        |
| ------------- | ------- | ---------------------------------------------------------------------------------- |
| positionId    | bytes32 | The unique identifier assigned to the Optimex position                             |
| requestId     | bytes32 | The unique identifier of the request                                               |
| typeOfRequest | uint8   | The request type (1 = Close Request, 2 = Liquidation Request, 3 = Loan Request)    |

**Return Values:**

| Name  | Type    | Description                      |
| ----- | ------- | -------------------------------- |
| state | uint256 | The current state of the request |

##### getDepositCount

```solidity
function getDepositCount(bytes32 positionId) external view returns (uint256 numOfDeposits)
```

Returns the number of deposits associated with a given `positionId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |

**Return Values:**

| Name          | Type    | Description                                         |
| ------------- | ------- | --------------------------------------------------- |
| numOfDeposits | uint256 | The total number of deposits linked to the position |

##### getDepositIds

```solidity
function getDepositIds(bytes32 positionId, uint256 startIdx, uint256 endIdx) external view returns (bytes32[] memory depositIds)
```

Returns a list of `depositId` associated with a given `positionId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |
| startIdx   | uint256 | The starting index (inclusive)                         |
| endIdx     | uint256 | The ending index (exclusive)                           |

**Return Values:**

| Name       | Type      | Description                                                       |
| ---------- | --------- | ----------------------------------------------------------------- |
| depositIds | bytes32[] | An array of deposits' identifier within the specified index range |

##### getDeposit

```solidity
function getDeposit(bytes32 positionId, bytes32 depositId) external view returns (Deposit memory metadata)
```

Returns deposit details for a given `depositId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |
| depositId  | bytes32 | A unique identifier assigned to a deposit              |

**Return Values:**

| Name     | Type    | Description                                            |
| -------- | ------- | ------------------------------------------------------ |
| metadata | Deposit | A Deposit struct containing the stored deposit details |

##### getCloseRequest

```solidity
function getCloseRequest(bytes32 positionId, bytes32 closeId) external view returns (CloseRequest memory request)
```

Returns close request details for a given `closeId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |
| closeId    | bytes32 | A unique identifier assigned to a close request        |

**Return Values:**

| Name    | Type         | Description                                                       |
| ------- | ------------ | ----------------------------------------------------------------- |
| request | CloseRequest | A CloseRequest struct containing the stored details               |

##### getLiquidationRequest

```solidity
function getLiquidationRequest(bytes32 positionId, bytes32 liquidationId) external view returns (LiquidationRequest memory request)
```

Returns liquidation details for a given `liquidationId`.

**Parameters:**

| Name          | Type    | Description                                            |
| ------------- | ------- | ------------------------------------------------------ |
| positionId    | bytes32 | The unique identifier assigned to the Optimex position |
| liquidationId | bytes32 | A unique identifier assigned to a liquidation request  |

**Return Values:**

| Name    | Type               | Description                                                                   |
| ------- | ------------------ | ----------------------------------------------------------------------------- |
| request | LiquidationRequest | A LiquidationRequest struct containing the stored details                     |

##### getMorphoPosition

```solidity
function getMorphoPosition(bytes32 positionId) external view returns (MorphoPosition memory metadata)
```

Returns information related to a Morpho loan position associated with the given `positionId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |

**Return Values:**

| Name     | Type           | Description                                         |
| -------- | -------------- | --------------------------------------------------- |
| metadata | MorphoPosition | A MorphoPosition struct containing the related info |

##### getLoanCount

```solidity
function getLoanCount(bytes32 positionId) external view returns (uint256 numOfRequests)
```

Returns the number of loan requests associated with a given `positionId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |

**Return Values:**

| Name          | Type    | Description                                              |
| ------------- | ------- | -------------------------------------------------------- |
| numOfRequests | uint256 | The total number of loan requests linked to the position |

##### getLoanIds

```solidity
function getLoanIds(bytes32 positionId, uint256 startIdx, uint256 endIdx) external view returns (bytes32[] memory loanIds)
```

Returns a list of `loanId` associated with a given `positionId`.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |
| startIdx   | uint256 | The starting index (inclusive)                         |
| endIdx     | uint256 | The ending index (exclusive)                           |

**Return Values:**

| Name    | Type      | Description                                                            |
| ------- | --------- | ---------------------------------------------------------------------- |
| loanIds | bytes32[] | An array of loan requests' identifier within the specified index range |

#### getLoanRequest

```solidity
function getLoanRequest(bytes32 positionId, bytes32 loanId) external view returns (LoanRequest memory request)
```

Returns the details of a specific loan request.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |
| loanId     | bytes32 | The unique identifier of the loan request              |

**Return Values:**

| Name    | Type        | Description                                          |
| ------- | ----------- | ---------------------------------------------------- |
| request | LoanRequest | A LoanRequest struct containing loan request details |

#### Position Related Functions

##### createPosition

```solidity
function createPosition(
    bytes32 positionId,
    BasePosition calldata position,
    Deposit calldata deposit,
    bytes calldata authSig
) external
```

Creates a new position and records the initial deposit. Requirements:
- Caller must have the `Solver` role. 
- The position must be at the `CREATE_POSITION` stage.

**Parameters:**

| Name       | Type         | Description                                                                    |
| ---------- | ------------ | ------------------------------------------------------------------------------ |
| positionId | bytes32      | The unique identifier assigned to the Optimex position                         |
| position   | BasePosition | Struct containing all position-specific data, including metadata and loan term |
| deposit    | Deposit      | Struct containing details about the deposit, including amount, and metadata    |
| authSig    | bytes        | Signature, signed by `ephemeralL2Key`, used to authorize a position's creation |

##### approvePosition

```solidity
function approvePosition(
    bytes32 positionId,
    bytes32 depositId,
    bytes calldata signature
) external
```

Approves the validity of the provided `positionId` and its related details. Requirements:
- Caller must be authorized `MPC Node`. 
- The position must be at the `POSITION_CREATED` stage.

**Parameters:**

| Name       | Type    | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| positionId | bytes32 | The unique identifier assigned to the Optimex position |
| depositId  | bytes32 | Identifier of the deposit associated with the position |
| signature  | bytes   | The signature generated using MPC's threshold key      |

##### requestLoan

```solidity
function requestLoan(
    bytes32 positionId,
    LoanRequest calldata request,
    bytes calldata authSig
) external
```

Submits a loan request to supply additional collateral on Morpho's loan position. 
- Caller must have the `Solver` role. 
- The current position's stage must be:
  - At `POSITION_CONFIRMED` stage, or
  - At `ERROR` stage with `lastMainStage = POSITION_CONFIRMED`.

**Parameters:**

| Name       | Type        | Description                                                                            |
| ---------- | ----------- | -------------------------------------------------------------------------------------- |
| positionId | bytes32     | The unique identifier assigned to the Optimex position for which the loan is requested |
| request    | LoanRequest | The loan request details                                                               |
| authSig    | bytes       | Signature, signed by `ephemeralL2Key`, used to authorize this loan request             |

Note: Allows to submit a loan request after a cancel request had been rejected.

##### approveLoan

```solidity
function approveLoan(
    bytes32 positionId,
    bytes32 loanId,
    bytes calldata signature
) external
```

Approves a loan request before execution on the Morpho protocol. Requiements: 
- Caller must be authorized `MPC Node`.
- The position must be at the `LOAN_PENDING` stage.

**Parameters:**

| Name       | Type    | Description                                                                 |
| ---------- | ------- | --------------------------------------------------------------------------- |
| positionId | bytes32 | The identifier of the position associated with the loan                     |
| loanId     | bytes32 | The unique identifier of the loan request to confirm                        |
| signature  | bytes   | The Validator nodes' threshold signature authorizing this loan confirmation |

##### confirmSupply

```solidity
function confirmSupply(
    bytes32 positionId,
    bytes32 loanId,
    bytes calldata supplyTxId,
    bytes calldata signature
) external
```

Confirms the supply of collateral for a loan request on Morpho. Requirements: 
- Caller must be authorized `MPC Node`. 
- The position must be at the `LOAN_APPROVED` stage.

**Parameters:**

| Name       | Type    | Description                                                                   |
| ---------- | ------- | ----------------------------------------------------------------------------- |
| positionId | bytes32 | The identifier of the position associated with the loan                       |
| loanId     | bytes32 | The unique identifier assigned to a loan request                              |
| supplyTxId | bytes   | The transaction hash representing the supply on Morpho                        |
| signature  | bytes   | The Validator nodes' threshold signature authorizing this supply confirmation |

##### requestCancel

```solidity
function requestCancel(
    bytes32 positionId,
    CloseRequest calldata request,
    bytes calldata authSig
) external
```

Submits a cancel request for a specified `positionId`. 
- Caller must have the `Solver` role. 
- The current position's stage must be:
  - At the `POSITION_CREATED` stage, or 
  - At the `POSITION_APPROVED` stage, or
  - At the `ERROR` stage with `lastMainStage = POSITION_APPROVED`.

**Parameters:**

| Name       | Type         | Description                                                               |
| ---------- | ------------ | ------------------------------------------------------------------------- |
| positionId | bytes32      | The unique identifier of the position being requested to cancel           |
| request    | CloseRequest | The close request details                                                 |
| authSig    | bytes        | Signature, signed by `ephemeralL2Key`, used to authorize a cancel request |

Note: Allows to submit a cancel request after a loan request had been rejected.

##### cancelPosition

```solidity
function cancelPosition(
    bytes32 positionId,
    bytes32 cancelId,
    bytes calldata releaseTxId,
    bytes calldata signature
) external
```

Submits a cancel request for a specified `positionId`. Requirements:
- Caller must be authorized `MPC Node`. 
- The position must be at the `CANCEL_PENDING` stage.

**Parameters:**

| Name        | Type    | Description                                                     |
| ----------- | ------- | --------------------------------------------------------------- |
| positionId  | bytes32 | The unique identifier of the position being requested to cancel |
| cancelId    | bytes32 | The unique identifier assigned to a cancel request              |
| releaseTxId | bytes   | The released transaction ID                                     |
| signature   | bytes   | The signature generated using MPC's threshold key               |

##### requestClose

```solidity
function requestClose(
    bytes32 positionId,
    CloseRequest calldata request,
    bytes calldata authSig
) external
```

Submits a close request for a fully repaid position. 
- Caller must have the `Solver` role. 
- The current position's stage must be:
  - At the `COLLATERAL_SUPPLIED` stage, or
  - At the `ERROR` stage with `lastMainStage = COLLATERAL_SUPPLIED`.
- The loan has been fully repaid (no borrow shares or collateral remaining on Morpho).
- The requested amount equals the total locked collateral.

**Parameters:**

| Name       | Type         | Description                                                              |
| ---------- | ------------ | ------------------------------------------------------------------------ |
| positionId | bytes32      | The unique identifier of the position being requested to close           |
| request    | CloseRequest | The close request details                                                |
| authSig    | bytes        | Signature, signed by `ephemeralL2Key`, used to authorize a close request |

Note: Allows to submit a close request after a liquidation request had been rejected. 

##### approveClose

```solidity
function approveClose(
    bytes32 positionId,
    bytes32 closeId,
    MorphoStateProof calldata proof,
    bytes calldata signature
) external
```

Approve the user's close request after verifying their loan position on Morpho. Requirements:
- Caller must be authorized `MPC Node`. 
- The position must be at the `CLOSE_PENDING` stage.

**Parameters:**

| Name       | Type             | Description                                                            |
| ---------- | ---------------- | ---------------------------------------------------------------------- |
| positionId | bytes32          | The identifier of the position associated with the loan                |
| closeId    | bytes32          | The unique identifier assigned to a close request                      |
| proof      | MorphoStateProof | A struct containing the validator's snapshot proof                     |
| signature  | bytes            | The Validator nodes' threshold signature authorizing this confirmation |

##### closePosition

```solidity
function closePosition(
    bytes32 positionId,
    bytes32 closeId,
    bytes calldata releaseTxId,
    bytes calldata signature
) external
```

Submits a closed confirmation for a specified `positionId`. Requirements:
- Caller must be authorized `MPC Node`. 
- The position must be at the `CLOSE_CONFIRMED` stage.

**Parameters:**

| Name        | Type    | Description                                                         |
| ----------- | ------- | ------------------------------------------------------------------- |
| positionId  | bytes32 | The unique identifier assigned to the Optimex position being closed |
| closeId     | bytes32 | The unique identifier assigned to a close request                   |
| releaseTxId | bytes   | The released transaction ID                                         |
| signature   | bytes   | The signature generated using MPC's threshold key                   |

##### requestLiquidation

```solidity
function requestLiquidation(
    bytes32 positionId,
    LiquidationRequest calldata request
) external
```

Submits a liquidation request for a specified `positionId`. Requirements:
- Caller must have the `Solver` role. 
- The current position's stage must be:
  - At the `COLLATERAL_SUPPLIED` stage, or
  - At the `ERROR` stage with `lastMainStage = COLLATERAL_SUPPLIED`.

**Parameters:**

| Name       | Type               | Description                                                             |
| ---------- | ------------------ | ----------------------------------------------------------------------- |
| positionId | bytes32            | The unique identifier assigned to the Optimex position being liquidated |
| request    | LiquidationRequest | The liquidation request details                                         |

Note: Allows to submit a liquidation request after a close request had been rejected. 

##### liquidatePosition

```solidity
function liquidatePosition(
    bytes32 positionId,
    bytes32 liquidationId,
    bytes calldata liquidatorAddress,
    bytes calldata releaseTxId,
    bytes calldata signature
) external
```

Submits liquidated confirmation for a specified `positionId`. Requirements:
- Caller must be authorized `MPC Node`.
- The position must be at the `LIQUIDATION_PENDING` stage.

**Parameters:**

| Name              | Type    | Description                                                    |
| ----------------- | ------- | -------------------------------------------------------------- |
| positionId        | bytes32 | The unique identifier of the Optimex position being liquidated |
| liquidationId     | bytes32 | The unique identifier assigned to a liquidation request        |
| liquidatorAddress | bytes   | The address of the liquidator                                  |
| releaseTxId       | bytes   | The released transaction ID                                    |
| signature         | bytes   | The signature generated using MPC's threshold key              |

##### report

```solidity
function report(
    bytes32 positionId,
    ErrorLog calldata log,
    bytes calldata signature
) external
```

Report an error for a given `positionId`. Requirements:
- Caller must be authorized `MPC Node`. 
- Only allow reporting errors at specific position stages: 
  - `POSITION_CREATED`, or
  - `CANCEL_PENDING`, or
  - `LOAN_PENDING`, or
  - `CLOSE_PENDING`, or
  - `LIQUIDATION_PENDING`.

**Parameters:**

| Name       | Type     | Description                                          |
| ---------- | -------- | ---------------------------------------------------- |
| positionId | bytes32  | The unique identifier of the position being reported |
| log        | ErrorLog | The error details                                    |
| signature  | bytes    | The signature generated using MPC's threshold key    |
