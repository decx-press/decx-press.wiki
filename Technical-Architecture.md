# Technical Architecture
## Table of Contents
1. [Technical Decisions](#technical-decisions)
1. [Glossary of Terms](#glossary-of-terms)

## Technical Decisions
1. Data Structure via [Merkle DAG](https://github.com/decx-press/decx-press/wiki/_new#merkle-dag)
A Merkle DAG will allow efficient [deduplication](https://github.com/decx-press/decx-press/wiki/_new#deduplication) at multiple levels, allowing decx.press to store pairs of hashed characters only once and reuse them as much as possible. It also ensures content integrity by having immutable and singular locations for every specific hash combination. It supports multiple parent nodes, reducing redundant storage.
The final approach will mix a combination of [on-chain](https://github.com/decx-press/decx-press/wiki/_new#on-chain) Merkle DAG with a faster off-chain [trie](https://github.com/decx-press/decx-press/wiki/_new#trie) for lookups.
2. [Solidity](https://github.com/decx-press/decx-press/wiki/_new#solidity) and Hardhat
Solidity is the de facto language for smart contract development on [Ethereum](https://github.com/decx-press/decx-press/wiki/_new#ethereum) and [EVM](https://github.com/decx-press/decx-press/wiki/_new#evm)-compatible blockchains. It was chosen for decx.press because Solidity runs natively on Ethereum, ensuring all transactions, content storage, and cryptographic operations are executed on-chain.
Hardhat was chosen as an all-encompassing tool to help build, test, and deploy smart contracts with Solidity. It offers a [NodeJS](https://github.com/decx-press/decx-press/wiki/_new#nodejs)-based environment to develop in, which provides community-driven tools and an easy way to manage dependencies across multiple machines. Hardhat Toolbox extends its capabilities by providing useful debugging, testing, and deployment plugins.
3. Hashing strategy with [keccak256](https://github.com/decx-press/decx-press/wiki/_new#keccak256)
Solidity comes with a built-in hashing function keccak256, which provides strong cryptographic security. It is used in decx.press to efficiently generate unique hash representations for stored content while ensuring gas optimization.
4. Unit Hierarchy
To effectively store content into a final form, decx.press utilizes two core contracts: Character2Hash and Hashes2Hash, which convert a string into its final hashed representation.
- **Character2Hash** takes a single character and uses keccak256 to convert it to a hash representation, first ensuring that the hash does not already exist.
- **Hashes2Hash** takes two hashes and hashes them together until only a single hash remains, representing the full input string.
This structure ensures efficient deduplication while minimizing operations needed to generate a final content hash.

## Glossary of Terms & Tools
- [Blockchain](https://github.com/decx-press/decx-press/wiki/_new#blockchain): A decentralized and immutable ledger where data is securely stored and verified by a distributed network of nodes.
- [Ethereum](https://github.com/decx-press/decx-press/wiki/_new#ethereum): A decentralized blockchain network that supports [smart contracts](https://github.com/decx-press/decx-press/wiki/_new#smart-contracts) and decentralized applications (dApps), providing the infrastructure for decx.press to store content hashes and verify ownership.
- [EVM](https://github.com/decx-press/decx-press/wiki/_new#evm): (Ethereum Virtual Machine) A decentralized computing environment that executes smart contracts on Ethereum. decx.press runs on the EVM to ensure secure and verifiable content processing.
- [Deduplication](https://github.com/decx-press/decx-press/wiki/_new#deduplication): A storage optimization technique that avoids storing duplicate data. In decx.press, this means reusing existing hashes for repeated characters, words, or phrases instead of creating new entries.
- [Gas](https://github.com/decx-press/decx-press/wiki/_new#gas): The unit of computation cost required to execute transactions and smart contracts on Ethereum. Every operation in decx.press, from storing a character to hashing a full document, incurs gas fees.
- [Hardhat](https://github.com/decx-press/decx-press/wiki/_new#hardhat): A development framework for Ethereum smart contracts, used in decx.press for contract compilation, testing, and deployment. ([website](https://hardhat.org/))
- Hardhat Toolbox: A collection of Hardhat plugins and utilities that simplify smart contract development, including debugging, testing, and gas estimation. ([website](https://hardhat.org/hardhat-runner/plugins/nomicfoundation-hardhat-toolbox))
- [keccak256](https://github.com/decx-press/decx-press/wiki/_new#keccak256): A cryptographic hashing function used in Ethereum to generate unique content hashes. decx.press uses keccak256 to create [Merkle DAG](https://github.com/decx-press/decx-press/wiki/_new#merkle-dag) structures for content storage and retrieval.
- [NodeJS](https://github.com/decx-press/decx-press/wiki/_new#nodejs): A JavaScript runtime environment that powers the decx.press development environment, allowing developers to interact with smart contracts and press/retrieve content efficiently. ([website](https://nodejs.org/))
- [Merkle DAG](https://github.com/decx-press/decx-press/wiki/_new#merkle-dag): A data structure combining [Merkle Trees](https://en.wikipedia.org/wiki/Merkle_tree) and [Directed Acyclic Graphs (DAG)](https://en.wikipedia.org/wiki/Directed_acyclic_graph), used in decx.press to efficiently store and retrieve hierarchical content. Each hash in the Merkle DAG represents a unique piece of content, and references to existing hashes prevent data duplication.
- [Off-chain](https://github.com/decx-press/decx-press/wiki/_new#off-chain): Data or computations that occur outside the Ethereum blockchain. decx.press may use off-chain solutions for encryption, metadata storage, or gas cost optimization.
- [On-chain](https://github.com/decx-press/decx-press/wiki/_new#on-chain): Data or computations that are stored and executed directly on the Ethereum blockchain. decx.press stores hashed content structures on-chain to ensure immutability and accessibility.
- [Smart Contracts](https://github.com/decx-press/decx-press/wiki/_new#smart-contracts): Self-executing programs deployed on Ethereum that enforce rules and transactions. decx.press uses smart contracts to manage content hashing, deduplication, and access control.
- [Solidity](https://github.com/decx-press/decx-press/wiki/_new#solidity): A programming language for writing smart contracts on Ethereum. decx.press smart contracts are written in Solidity to handle content processing, deduplication, and permissions.
- [Trie](https://github.com/decx-press/decx-press/wiki/_new#trie): A tree-like data structure optimized for fast lookups. decx.press uses a trie to check if an atomic unit (character) or composite unit (hash pair) already exists before creating a new one, improving efficiency and preventing redundant storage.
