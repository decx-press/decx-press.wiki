# Technical Architecture
## Table of Contents
1. [Encrypting and Decrypting Content with dEKS]
1. [Technical Decisions](#technical-decisions)
1. [Glossary of Terms](#glossary-of-terms)

## Encrypting and Decrypting with dEKS
The **decx Encryption Key Service (dEKS)** works by:
1. Breaking pressed content into smaller pieces (characters or pairs of child-hash references) on-chain using decxDAG [Merkle DAG](#merkle-dag).
1. Encrypting each pair with ephemeral keys off-chain.
1. Storing them on-chain through a final hash.
1. Allowing decryption by stitching content back together using the DAG structure.

### Pressing & Encrypting Content
When `dEKService.press()` is called, the steps are:
1. **Store Initial State**
1. **Invoke `decxDAG.press()`** to press the raw content on-chain. The `decxDAG` in turn breaks the content into per-character hashes, organizes them into a layered structure and emits an "EncryptionPathCreated" event for each leaf and internal node.
1. **Collect Events & Identify Leaf Nodes** upon transaction completion. The `dEKService` queries all "EncryptionPathCreated" events from the receipt and sorts them by their index to match the order in the `decxDAG`.
1. **Encrypt & Store for Each Node** by reviewing the events in the sorted path and verifies if it is a leaf node or internal node. For leaf nodes, it encrypts it as a single character. For internal nodes, it encrypts a JSON array of two child-hash strings. It uses an [Elliptic Curve Integrated Encryption Scheme (ECIES)](#ecies) service to encrypt the contents of each node with the sender's public key. Then it calls `storeEncryptedData(hash, encryptedContent)` on the `decxDAG` contract to store the resulting ciphertext on-chain for that node's hash.
1. **Return a Final Hash** which represents the unique fingerprint of the entire content.

### Releasubg & Decrypting Content
When `dEKService.release(finalHash)` is called, the steps are:
1. **Get Encryption Path** by calling `getEncryptionPath(finalHash)`, which traverses the `decxDAG` to find all node hashes (leaf and internal) involved in producing the hash. Each node in the path leads to child nodes via `getComponent(hash)` until it finds a leaf (a pair with a zero hash in the second position) or there are no more unvisited children.
1. **Retrieve & Decrypt Encrypted Nodes** by checking the most recently published ciphertext for each node on-chain via the `EncryptedDataStored` events. It then uses `ECIESService.decryptCharacter()` or `ECIESService.decryptPairs()` and stores the results in `contentMap` or `pairMap` respectively.
1. **Reconstruct Original Content** by resolving the pairs in depth-first traversal. When a leaf node is hit, its first child is decrypted as a character and added to the `contentMap`, all internal nodes are recursed into the children. The final "linear" sequence of characters is returned as the decrypted contents of the original pressed string.

## Technical Decisions
### 1. Data Structure via Merkle DAG
A Merkle DAG will allow efficient [deduplication](#deduplication) at multiple levels, allowing decx.press to store pairs of hashed characters only once and reuse them as much as possible. It also ensures content integrity by having immutable and singular locations for every specific hash combination. It supports multiple parent nodes, reducing redundant storage.
The final approach will mix a combination of [on-chain](#on-chain) Merkle DAG with a faster off-chain [trie](#trie) for lookups.
### 2. [Solidity](#solidity) and [Hardhat](#hardhat)
Solidity is the de facto language for smart contract development on [Ethereum](#ethereum) and [EVM](#evm)-compatible blockchains. It was chosen for decx.press because Solidity runs natively on Ethereum, ensuring all transactions, content storage, and cryptographic operations are executed on-chain.
Hardhat was chosen as an all-encompassing tool to help build, test, and deploy smart contracts with Solidity. It offers a [NodeJS](#nodejs)-based environment to develop in, which provides community-driven tools and an easy way to manage dependencies across multiple machines. [Hardhat Toolbox](#hardhat-toolbox) extends Hardhat's capabilities by providing useful debugging, testing, and deployment plugins.
### 3. Hashing strategy with [keccak256](#keccak256)
Solidity comes with a built-in hashing function keccak256, which provides strong cryptographic security. It is used in decx.press to efficiently generate unique hash representations for stored content while ensuring gas optimization.
### 4. Unit Hierarchy
To effectively store content into a final form, decx.press utilizes two core contracts: **Character2Hash** and **Hashes2Hash**, which convert a string into its final hashed representation.
- **Character2Hash** takes a single character and uses keccak256 to convert it to a hash representation, first ensuring that the hash does not already exist.
- **Hashes2Hash** takes two hashes and hashes them together until only a single hash remains, representing the full input string.
This structure ensures efficient deduplication while minimizing operations needed to generate a final content hash.

## Glossary of Terms & Tools
### Blockchain
A decentralized and immutable ledger where data is securely stored and verified by a distributed network of nodes.
### ECIES
Elliptic Curve Integrated Encryption Service is a cryptography scheme to send encrypted messages by using a key derivation function, message authentication code and a symmetric encryption scheme.
### Ethereum
A decentralized blockchain network that supports [smart contracts](#smart-contracts) and decentralized applications (dApps), providing the infrastructure for decx.press to store content hashes and verify ownership.
### EVM 
(Ethereum Virtual Machine) A decentralized computing environment that executes smart contracts on Ethereum. decx.press runs on the EVM to ensure secure and verifiable content processing.
### Deduplication 
A storage optimization technique that avoids storing duplicate data. In decx.press, this means reusing existing hashes for repeated characters, words, or phrases instead of creating new entries.
### Gas
The unit of computation cost required to execute transactions and smart contracts on Ethereum. Every operation in decx.press, from storing a character to hashing a full document, incurs gas fees.
### Hardhat
A development framework for Ethereum smart contracts, used in decx.press for contract compilation, testing, and deployment. ([website](https://hardhat.org/))
### Hardhat Toolbox
A collection of Hardhat plugins and utilities that simplify smart contract development, including debugging, testing, and gas estimation. ([website](https://hardhat.org/hardhat-runner/plugins/nomicfoundation-hardhat-toolbox))
### keccak256
A cryptographic hashing function used in Ethereum to generate unique content hashes. decx.press uses keccak256 to create [Merkle DAG](#merkle-dag) structures for content storage and retrieval.
### NodeJS
A JavaScript runtime environment that powers the decx.press development environment, allowing developers to interact with smart contracts and press/retrieve content efficiently. ([website](https://nodejs.org/))
### Merkle DAG 
A data structure combining [Merkle Trees](https://en.wikipedia.org/wiki/Merkle_tree) and [Directed Acyclic Graphs (DAG)](https://en.wikipedia.org/wiki/Directed_acyclic_graph), used in decx.press to efficiently store and retrieve hierarchical content. Each hash in the Merkle DAG represents a unique piece of content, and references to existing hashes prevent data duplication.
### Off-chain
Data or computations that occur outside the Ethereum blockchain. decx.press may use off-chain solutions for encryption, metadata storage, or gas cost optimization.
### On-chain
Data or computations that are stored and executed directly on the Ethereum blockchain. decx.press stores hashed content structures on-chain to ensure immutability and accessibility.
### Smart Contracts
Self-executing programs deployed on Ethereum that enforce rules and transactions. decx.press uses smart contracts to manage content hashing, deduplication, and access control.
### Solidity
A programming language for writing smart contracts on Ethereum. decx.press smart contracts are written in Solidity to handle content processing, deduplication, and permissions. ([website](https://soliditylang.org/))
### Trie 
A tree-like data structure optimized for fast lookups. decx.press uses a trie to check if an atomic unit (character) or composite unit (hash pair) already exists before creating a new one, improving efficiency and preventing redundant storage.
