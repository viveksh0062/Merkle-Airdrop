Merkle Airdrop — Secure & Gas-Efficient Token Distribution (Foundry)

A production-grade Merkle Tree–based airdrop system built using Solidity, Foundry, OpenZeppelin, Murky, and automated scripts.
This repository demonstrates how to generate Merkle trees, deploy the airdrop contract, and efficiently distribute ERC20 tokens to eligible users with cryptographic proof verification.

🚀 Features

✔️ Merkle proof–based token distribution

✔️ Secure claim flow with replay-protection

✔️ On-chain verification using OpenZeppelin + Murky

✔️ Automated script suite (deploy, interact, generate trees, create input files)

✔️ Clean test suite with Foundry

✔️ Optimized for gas + safety

✔️ Easily configurable token + Merkle root

📁 Project Structure

├── script/

│   ├── target/ (input.json, output.json)

│   ├── DeployMerkleAirdrop.s.sol

│   ├── GenerateInput.s.sol

│   ├── Interact.s.sol

│   └── MakeMerkle.s.sol

│
├── src/

│   ├── BagelToken.sol

│   └── MerkleAirdrop.sol

│
├── test/

│   └── MerkleAirdrop.t.sol

│
├── Makefile

└── foundry.toml


🛠️ Tech Stack & Dependencies
Category	Tools
Language	Solidity (0.8.x)
Framework	Foundry
Token Standard	OpenZeppelin ERC20
Merkle Tree Generator	Murky
Deployment & Interaction	Foundry Scripts
Utilities	Makefile, JSON inputs

Installed packages include:

@openzeppelin/contracts

foundry-devops

murky

forge-std (built-ins)

🔐 How the Merkle Airdrop Works

Prepare an input.json file containing

user addresses

claimable token amounts

Run the Merkle generator script → creates Merkle tree + output.json

Deploy MerkleAirdrop.sol with

ERC20 token address

Merkle root

Users verify their claim using a Merkle proof

Contract checks:

valid proof?

already claimed?

If valid → tokens transferred securely

📜 Key Contracts
BagelToken.sol

Minimal ERC20 token using OpenZeppelin — used for airdrops.

MerkleAirdrop.sol

Stores Merkle root

Verifies Merkle proof

Tracks claimed addresses

Emits claim events

Prevents double claims

⚙️ Useful Commands
Build
forge build

Run All Tests
forge test -vvv

Generate Merkle Tree
forge script script/MakeMerkle.s.sol

Deploy Contract
forge script script/DeployMerkleAirdrop.s.sol --broadcast --rpc-url <RPC>

Interact (Claim Example)
forge script script/Interact.s.sol --broadcast

Run Makefile Tasks
make all
make clean
make tree

🧪 Testing

MerkleAirdrop.t.sol covers:

Successful claim execution

Reverts on invalid proof

Prevents double-claim

Correct event emissions

Accurate token transfers

Merkle verification integrity

Run with:

forge test -vvv

📦 Scripts Explained
GenerateInput.s.sol

Creates the input.json file for addresses + amounts.

MakeMerkle.s.sol

Uses Murky to build a Merkle tree and generate:

Merkle Root

Proofs

Encoded claim data

DeployMerkleAirdrop.s.sol

Deploys the ERC20 token + Merkle Airdrop contract.

Interact.s.sol

Helper script for calling claim() interactively.

🔗 Follow Me

X: https://x.com/viveksh0062

LinkedIn: https://www.linkedin.com/in/vivek-sharma-679606360/

Discord: viveksh0062

⭐ If you find this helpful, consider giving the repo a star!
