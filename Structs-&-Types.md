## Structs & Types

### MorphoAdapter

##### Stage Enum

```solidity
enum Stage {
  CREATE_POSITION,
  POSITION_CREATED,
  POSITION_APPROVED,
  CANCEL_PENDING,
  LOAN_PENDING,
  LOAN_APPROVED,
  COLLATERAL_SUPPLIED,
  LIQUIDATION_PENDING,
  CLOSE_PENDING,
  CLOSE_APPROVED,
  CLOSED,
  LIQUIDATED,
  ERROR
}
```

| Value               | Description                                   |
| ------------------- | --------------------------------------------- |
| CREATE_POSITION     | Initial position creation stage               |
| POSITION_CREATED    | Position created and awaiting approval        |
| POSITION_APPROVED   | Position approved and ready for loan requests |
| CANCEL_PENDING      | Cancel request submitted and pending          |
| LOAN_PENDING        | Loan request submitted and awaiting approval  |
| LOAN_APPROVED       | Loan approved and ready for supply            |
| COLLATERAL_SUPPLIED | Collateral supplied to Morpho protocol        |
| LIQUIDATION_PENDING | Liquidation request submitted and pending     |
| CLOSE_PENDING       | Close request submitted and pending           |
| CLOSE_APPROVED      | Close request approved                        |
| CLOSED              | Position fully closed                         |
| LIQUIDATED          | Position liquidated                           |
| ERROR               | Error state for failed operations             |

##### RequestStatus Enum

```solidity
enum RequestStatus {
  SUBMIT,
  PENDING,
  APPROVED,
  REJECTED
}
```

| Value    | Description              |
| -------- | ------------------------ |
| SUBMIT   | Request submitted        |
| PENDING  | Request pending approval |
| APPROVED | Request approved         |
| REJECTED | Request rejected         |

##### BasePosition Struct

```solidity
struct BasePosition {
  uint256 sessionId;
  address ephemeralL2Address;
  uint256 loanTerm;
  bytes[4] metadata;
}
```

| Name               | Type     | Description                                                               |
| ------------------ | -------- | ------------------------------------------------------------------------- |
| sessionId          | uint256  | A unique session's number under which the position is being created       |
| ephemeralL2Address | address  | Address derived from `ephemeralL2Key`                                     |
| loanTerm           | uint256  | Timestamp/Blocks by which the loan must be repaid                         |
| metadata           | bytes[4] | Contains: "fromUserAddress", "fromNetworkId", "fromTokenId", "apmAddress" |

##### OptimexPosition Struct

```solidity
struct OptimexPosition {
  uint256 totalCollateralAmount;
  bytes[5] latestDepositMetadata;
  bytes releaseTxId;
  BasePosition position;
}
```

| Name                  | Type         | Description                                                                                      |
| --------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| totalCollateralAmount | uint256      | Total amount of collateral deposited associated with a `positionId` |
| latestDepositMetadata | bytes[5]     | Contains: "utxoAddress", "depositTxId", "ephemeralAssetPubkey", "mpcAssetPubkey", "refundPubkey" |
| releaseTxId           | bytes        | Transaction ID for fund release |
| position              | BasePosition | Object containing position details |

##### Deposit Struct

```solidity
struct Deposit {
  uint256 seed;
  uint256 amount;
  string category;
  bytes[5] metadata;
}
```

| Name     | Type     | Description                                                                                      |
| -------- | -------- | ------------------------------------------------------------------------------------------------ |
| seed     | uint256  | A unique seed value used in generating the depositId |
| amount   | uint256  | Amount of collateral deposited |
| category | string   | Type/category of a deposit (e.g., "init", "topup") |
| metadata | bytes[5] | Contains: "utxoAddress", "depositTxId", "ephemeralAssetPubkey", "mpcAssetPubkey", "refundPubkey" |

##### CloseRequest Struct

```solidity
struct CloseRequest {
  uint256 sessionId;
  uint256 amount;
  bytes refundAddress;
  bytes[] presigns;
}
```

| Name          | Type    | Description                                                        |
| ------------- | ------- | ------------------------------------------------------------------ |
| sessionId     | uint256 | A unique session's number under which the request is being created |
| amount        | uint256 | The amount of assets requested for withdrawal                      |
| refundAddress | bytes   | The address where withdrawn assets should be sent                  |
| presigns      | bytes[] | The pre-signatures authorizing the settlement to the user          |

##### LiquidationRequest Struct

```solidity
struct LiquidationRequest {
  bytes32 tradeId;
  uint256 amount;
  SettlementPresign[] presigns;
}
```

| Name     | Type                | Description                                                      |
| -------- | ------------------- | ---------------------------------------------------------------- |
| tradeId  | bytes32             | The unique identifier assigned to one trade seeking a liquidator |
| amount   | uint256             | The amount of assets being liquidated                            |
| presigns | SettlementPresign[] | The presigned data authorizing this settlement to the liquidator |

##### ErrorLog Struct

```solidity
struct ErrorLog {
  uint256 stage;
  bytes32 requestId;
  bytes errorMsg;
}
```

| Name      | Type    | Description                                                 |
| --------- | ------- | ----------------------------------------------------------- |
| stage     | uint256 | The position's stage when an error is reported              |
| requestId | bytes32 | The unique identifier assigned to a request (e.g. `loanId`) |
| errorMsg  | bytes   | The error details                                           |

Note: Use `requestId = bytes32(0)` if `stage = POSITION_APPROVED`.

##### MarketParams Struct

```solidity
struct MarketParams {
  address loanToken;
  address collateralToken;
  address oracle;
  address irm;
  uint256 lltv;
}
```

| Name            | Type    | Description                         |
| --------------- | ------- | ----------------------------------- |
| loanToken       | address | The loan token address              |
| collateralToken | address | The collateral token address        |
| oracle          | address | The oracle address for price feeds  |
| irm             | address | The interest rate model address     |
| lltv            | uint256 | The liquidation loan to value ratio |

Note: This struct is copied from Morpho (`IMorpho.sol`).

##### SupplyRequest Struct

```solidity
struct SupplyRequest {
  bytes32 marketId;
  uint256 assets;
  uint256 shares;
  address onBehalf;
  bytes callbackData;
}
```

| Name         | Type    | Description                                                                    |
| ------------ | ------- | ------------------------------------------------------------------------------ |
| marketId     | bytes32 | The unique identifier assigned to a market                                     |
| assets       | uint256 | The amount of assets to supply (as collateral)                                 |
| shares       | uint256 | The amount of shares to mint (as debt shares)                                  |
| onBehalf     | address | The address that will own the increased supply position                        |
| callbackData | bytes   | Arbitrary data to pass to the `onMorphoSupply` callback                        |

Note: The `onBehalf` should be the `apmAddress`.

##### LoanRequest Struct

```solidity
struct LoanRequest {
  uint256 sessionId;
  SupplyRequest supplyRequest;
  SettlementPresign[] presigns;
  bytes[2] authSignatures;
  bytes valAssetPubkey;
}
```

| Name           | Type                | Description                                                                 |
| -------------- | ------------------- | --------------------------------------------------------------------------- |
| sessionId      | uint256             | A unique session's number under which the loan request is being created     |
| supplyRequest  | SupplyRequest       | The request's object that will be sent to increase supply position          |
| presigns       | SettlementPresign[] | The presign information, involved in liquidation, supporting the settlement |
| authSignatures | bytes[2]            | Contains signatures: "authSupplySig", "authSetAuthorizerSig" |
| valAssetPubkey | bytes               | The Validator's pubkey associated with a loan position |

##### MorphoPosition Struct

```solidity
struct MorphoPosition {
  bytes32 marketId;
  bytes valAssetPubkey;
}
```

| Name           | Type    | Description                                                      |
| -------------- | ------- | ---------------------------------------------------------------- |
| marketId       | bytes32 | The identifier of the market associated with this position       |
| valAssetPubkey | bytes   | The Validator's pubkey associated with this position             |

##### MorphoStateProof Struct

```solidity
struct MorphoStateProof {
  uint256 observedAt;
  bytes[2] references;
}
```

| Name       | Type     | Description                                                                 |
| ---------- | -------- | --------------------------------------------------------------------------- |
| observedAt | uint256  | The block number at which the Validator verified user's position state      |
| references | bytes[2] | Two related transactions: "lastRepayTxId", "lastWithdrawTxId"               |

#### SettlementPresign Struct

```solidity
struct SettlementPresign {
  bytes32 referenceId;
  bytes recvAddress;
  bytes[] presigns;
}
```

| Name        | Type    | Description                                |
| ----------- | ------- | ------------------------------------------ |
| referenceId | bytes32 | PMM ID or null                             |
| recvAddress | bytes   | PMM receive address or user refund address |
| presigns    | bytes[] | Array of pre-signed transactions           |
