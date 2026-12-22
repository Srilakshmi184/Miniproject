## Merkle Optimized Decentralized Framework for Digital Evidence Integrity

A blockchain-based digital evidence management system that combines SHA-256 cryptographic hashing, Merkle Tree verification, and decentralized custody logging to ensure the integrity, security, and traceability of digital forensic evidence.

## About

The Merkle Optimized Decentralized Framework for Digital Evidence Integrity is a project designed to securely manage and verify digital evidence during forensic investigations. Traditional evidence management systems rely on centralized databases, where records can be modified by administrators without leaving independent proof of changes.

This project addresses these challenges by integrating cryptographic hashing, Merkle Tree technology, and blockchain-based custody logging. Digital evidence files are stored securely off-chain, while their SHA-256 hashes, Merkle roots, and custody details are recorded on a permissioned blockchain.The system allows investigators to verify whether evidence has been modified and maintain a transparent record of who accessed or handled the evidence, when it was accessed, and what actions were performed.By combining these technologies, the framework improves evidence integrity, tamper detection, verification efficiency, and accountability throughout the digital forensic investigation process.

## Features

- SHA-256 Cryptographic Hashing: Generates a unique digital fingerprint for every evidence file to detect unauthorized modifications.
- Merkle Tree Optimization: Combines multiple evidence hashes into a single Merkle Root for efficient batch verification.
- Blockchain-Based Custody Logging: Records evidence-related activities in a decentralized and tamper-evident ledger.
- Evidence Integrity Verification: Detects whether an evidence file has been modified after registration.
- Secure Off-Chain Storage: Stores original digital evidence files separately from blockchain records.
- Individual Evidence Verification: Verifies individual evidence using compact Merkle Proofs.
- Custody History Tracking: Maintains details of evidence collection, transfer, analysis, and storage.
- Role-Based Access Control: Provides controlled access to evidence based on user roles.
- Audit and Reporting: Generates evidence verification results and complete custody history.
- High Scalability: Reduces blockchain transactions by storing one Merkle Root for a batch of evidence files.

## Requirements

- Operating System: Windows 10/11 (64-bit) or Ubuntu.
- Programming Language: Python 3.x for implementing hashing, Merkle Tree construction, and verification modules.
- Blockchain Platform: Ethereum or a private/permissioned Ethereum-compatible blockchain network for custody-event logging.
- Smart Contracts: Solidity for implementing evidence registration and custody management.
- Cryptographic Algorithm: SHA-256 for generating digital fingerprints of evidence files.
- Web3 Integration: Web3.py or Web3.js for interacting with the blockchain network.
- Database/Storage: Secure off-chain storage for maintaining original digital evidence files and metadata.
  
## Frontend: 

HTML, CSS, and JavaScript for developing the user interface.

## Development Environment: 

Visual Studio Code for coding, debugging, and project development.

## Version Control:
Git and GitHub for source-code management and collaboration.

## Additional Dependencies: 
Python hashlib, Web3.py, and other required libraries for cryptographic operations and blockchain interaction.

## System Architecture

The proposed system consists of the following major modules:
1. Evidence Collection Module
2. Secure Off-Chain Storage Module
3. SHA-256 Hashing Module
4. Merkle Tree Construction Module
5. Blockchain Custody Logging Module
6. Merkle Proof Verification Module
7. Audit and Reporting Module


## Output

#### Output1 - Digital Evidence Registration

#### Output2 - Merkle tree generation

<img width="1400" height="1027" alt="image" src="https://github.com/user-attachments/assets/0fb0b874-506e-4701-904d-95a39afb1ada" />

#### Output3 – Evidence Integrity Verification

- VERIFIED: Evidence integrity is maintained.
- FAILED: Evidence has been modified or verification failed.
- NOT FOUND: Evidence or its corresponding record does not exist.

## Results and Impact

The Merkle Optimized Decentralized Framework for Digital Evidence Integrity provides a secure and efficient approach to managing digital forensic evidence. By integrating SHA-256 hashing, Merkle Tree optimization, and blockchain technology, the system helps detect unauthorized modifications and maintains a reliable record of evidence custody.

## Articles published / References

1. S. Bonomi, M. Casini, and C. Ciccotelli, “B-CoC: A Blockchain-based Chain of Custody for Evidence Management in Digital Forensics,” arXiv:1807.10359, 2018.

2. “Blockchain-based Chain of Custody,” Proceedings of the 15th International Conference on Availability, Reliability and Security (ARES 2020), ACM, 2020.

3. “ForensicChain: Blockchain-Based Secure Digital Forensic Investigations,” Springer Nature Link, Studies in Computational Intelligence.

4. “Evidence Preservation in Digital Forensics: An Approach Using Blockchain and LSTM-Based Steganography,” Electronics, vol. 13, no. 18, p. 3729, 2024.



