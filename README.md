# SecureToken (STK) Smart Contract

[![Solidity](https://img.shields.io/badge/Solidity-%5E0.8.20-blue)](https://soliditylang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![OpenZeppelin](https://img.shields.io/badge/Library-OpenZeppelin-blueviolet)](https://openzeppelin.com/contracts/)

An advanced, security-focused ERC-20 token implementation. This contract leverages industry-standard OpenZeppelin libraries to ensure robustness, scalability, and protection against common smart contract vulnerabilities.

## 🚀 Overview

`SecureToken` is more than just a basic ERC-20. It incorporates administrative controls and state-of-the-art security modifiers to prevent exploits like reentrancy.

### Key Technical Features

* **ERC-20 Standard**: Fully compliant with the Ethereum token standard for seamless integration with DEXs and wallets.
* **Deflationary Mechanics**: Inherits `ERC20Burnable`, allowing users to reduce total supply by burning tokens.
* **Access Control**: Implements `Ownable` to ensure that only the authorized owner can perform administrative tasks (e.g., minting).
* **Anti-Reentrancy Logic**: Uses `ReentrancyGuard` to provide a mutex, preventing malicious actors from recursively calling sensitive functions.



---

## 🛡️ Security Architecture

This contract is built using a layered security approach:

| Component | Purpose | Benefit |
| :--- | :--- | :--- |
| `ReentrancyGuard` | Prevents recursive calls | Protects against fund-draining exploits |
| `Ownable` | Administrative restrictions | Ensures only the owner can mint new tokens |
| `SafeMath (Built-in)` | Solidity 0.8+ Overflow protection | Prevents mathematical errors/integer overflows |

---

## 🛠 Installation & Usage

### Prerequisites

* [Node.js](https://nodejs.org/) (v16.x or later)
* [Hardhat](https://hardhat.org/) or [Truffle](https://archive.trufflesuite.com/)
* OpenZeppelin Contracts

```bash
npm install @openzeppelin/contracts
