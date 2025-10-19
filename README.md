# DeposETH

A frontend application for rental security deposits with yield generation on Arbitrum.

## Features

- Create escrow agreements between landlords and tenants
- Deposit USDC into the escrow vault
- Simulate yield in the AutoPool (owner only)
- Settle escrow agreements after maturity
- Get test USDC from a faucet

## Getting Started

### Prerequisites

- Node.js v16+ and npm
- MetaMask or another Ethereum wallet
- Access to Arbitrum Sepolia testnet

### Installation

1. Clone this repository:
   ```bash
   git clone <repository-url>
   ```

2. Navigate to the client directory:
   ```bash
   cd Deposeth/client
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Configure the environment variables in `.env`:
   ```
   VITE_FACTORY_ADDRESS=0x123...abc
   VITE_USDC_ADDRESS=0x456...def
   VITE_LENDING_POOL_ADDRESS=0x789...xyz
   VITE_ATOKEN_ADDRESS=0xabc...123
   VITE_NETWORK_RPC=https://sepolia-rollup.arbitrum.io/rpc
   VITE_CHAIN_ID=421614
   ```

5. Start the development server:
   ```bash
   npm run dev
   ```

## Usage

1. Connect your wallet to Arbitrum Sepolia testnet
2. Get test USDC using the faucet
3. Create a new rental agreement
4. Deposit USDC into the vault (as the tenant)
5. Earn yield through Aave protocol
6. Settle the vault when the agreement ends (as the landlord)

## ERC20 Approval Handling

This application automatically handles ERC20 token approvals before transactions that require them. Two custom React hooks manage this process:

1. `useTenantDeposit` - Handles the tenant's USDC approval and deposit flow in a single transaction.
2. `useOwnerAccrue` - Handles the pool owner's USDC approval and yield accrual in a single transaction.

These hooks prevent `ERC20InsufficientAllowance` errors by:
- Checking the current allowance before performing a transaction
- Automatically approving the required amount if necessary
- Only then proceeding with the main transaction (deposit or accrue)

This approach provides a seamless user experience without requiring separate approval transactions.

## Contract Addresses

- EscrowFactory: `VITE_FACTORY_ADDRESS`
- USDC: `VITE_USDC_ADDRESS`
- Aave Lending Pool: `VITE_LENDING_POOL_ADDRESS`
- aUSDC Token: `VITE_ATOKEN_ADDRESS`

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.