# ZK Merkle Airdrop Pro

An expert-grade implementation of the Merkle Distributor pattern. This project solves the scalability issue of airdropping tokens by shifting the storage cost of the whitelist from on-chain to off-chain.

## How it Works
1. **Off-chain:** Generate a Merkle Tree from a list of eligible addresses and amounts. 
2. **On-chain:** Deploy the contract with only the **Merkle Root** (32 bytes).
3. **Claiming:** Users provide a Merkle Proof (a sibling path in the tree) to prove they belong to the set.



## Key Features
* **Minimal Gas:** Claiming costs are consistent regardless of the number of total participants.
* **Security:** Integrated replay protection using a bitmask/mapping of claimed indices.
* **Ownership:** Features for the owner to withdraw unclaimed tokens after the event expires.

## Setup
1. Use `merkletreejs` to generate your root and proofs.
2. Deploy `MerkleDistributor.sol` with the root and token address.
3. Distribute proofs to users via your frontend/API.
