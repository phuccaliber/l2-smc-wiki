## Lending Position Life Cycle

The `Optimex Lending protocol` enables users to deposit collateral (primarily Bitcoin) and borrow against it through Morpho's lending protocol. The system operates through a sophisticated multi-stage process involving `Solvers`, `MPC Nodes`, and `Validators` to ensure security and proper execution.

#### Key Participants

- **Solver**: Initiates position creation and submits user requests.
- **MPC**: Responsible for critical internal operations in Optimex—validates user deposits, PMMs' payments, and releases locked funds via threshold signatures.
- **Validator**: Handles external interactions with Morpho—verifies loan requests, and supplies collateral and other loan-related operations.

<img 
width="1000" 
height="900" 
alt="Lending-Life-Cycle" 
src="https://github.com/user-attachments/assets/dfcfaf1d-7a7c-464a-b84c-e7329a91d7f4" 
/>
