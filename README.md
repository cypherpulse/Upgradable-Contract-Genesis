# Upgradable Contracts Learning Project

![Solidity](https://img.shields.io/badge/Solidity-^0.8.0-blue)
![Ethereum](https://img.shields.io/badge/Ethereum-Network-blue)
![Base](https://img.shields.io/badge/Base-Network-blue)
![Foundry](https://img.shields.io/badge/Foundry-Toolkit-red)
![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-Contracts-green)

This project is dedicated to learning and building upgradable smart contracts on Ethereum and compatible networks like Base. It serves as an educational resource for developers interested in implementing upgradeable contract patterns using Foundry and OpenZeppelin libraries. More contracts and examples will be added over time.

## Table of Contents

- [What are Upgradable Contracts?](#what-are-upgradable-contracts)
- [Types of Upgradable Contracts](#types-of-upgradable-contracts)
- [Proxy Methodologies](#proxy-methodologies)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [License](#license)

## What are Upgradable Contracts?

Upgradable contracts allow smart contracts to be modified or enhanced after deployment, which is crucial since blockchain data is immutable but contract logic can be updated through proxy patterns. This enables fixing bugs, adding features, and improving functionality without losing the contract's state or address.

Key benefits:
- **Bug Fixes**: Correct vulnerabilities post-deployment
- **Feature Additions**: Implement new functionalities
- **Optimization**: Improve gas efficiency or performance
- **Maintenance**: Adapt to changing requirements

## Types of Upgradable Contracts

### 1. Transparent Proxy
- Uses a proxy contract that delegates calls to an implementation contract
- Admin can upgrade the implementation address
- Users interact directly with the proxy
- OpenZeppelin provides `TransparentUpgradeableProxy`

### 2. UUPS (Universal Upgradeable Proxy Standard)
- Upgrade logic is embedded in the implementation contract itself
- More gas-efficient than transparent proxies
- Implementation contract contains the upgrade function
- OpenZeppelin provides `UUPSUpgradeable`

### 3. Beacon Proxy
- Uses a beacon contract that points to the current implementation
- Multiple proxies can share the same beacon
- Allows upgrading multiple contracts simultaneously
- Useful for factory patterns

### 4. Diamond Pattern (EIP-2535)
- Multi-faceted proxy supporting multiple implementation contracts
- Allows selective upgrades of specific functions
- More complex but highly flexible
- Enables modular contract design

## Proxy Methodologies

### Delegatecall Mechanism
- Proxies use `delegatecall` to execute implementation logic in the proxy's context
- State is stored in the proxy contract
- Implementation contracts should not have constructors that initialize state

### Storage Layout
- Critical to maintain compatible storage layouts between versions
- Use inheritance and careful slot management
- OpenZeppelin provides utilities for storage gaps

### Initialization
- Use `initializer` modifier instead of constructors
- Prevents re-initialization attacks
- Ensure proper access control for upgrade functions

### Security Considerations
- Implement timelocks for upgrades
- Use multi-signature wallets for admin functions
- Thoroughly test upgrade mechanisms
- Consider using formal verification

## Project Structure

```
├── src/
│   └── sublesson/
│       └── SmallProxy.sol          # Basic proxy implementation example
├── test/
│   └── ...                         # Test files for contracts
├── script/
│   └── ...                         # Deployment scripts
├── lib/
│   ├── forge-std/                  # Foundry standard library
│   └── openzeppelin-contracts/     # OpenZeppelin contracts
├── foundry.toml                    # Foundry configuration
├── remappings.txt                  # Import remappings
└── README.md                       # This file
```

## Getting Started

### Prerequisites

- [Foundry](https://book.getfoundry.sh/getting-started/installation.html)
- [Git](https://git-scm.com/)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd upgradable-contract-genesis
```

2. Install dependencies:
```bash
forge install
```

### Build

```shell
forge build
```

### Test

```shell
forge test
```

### Format

```shell
forge fmt
```

### Gas Snapshots

```shell
forge snapshot
```

### Local Development

Start a local Ethereum node:
```shell
anvil
```

### Deploy

Deploy using scripts in the `script/` directory:
```shell
forge script script/YourScript.s.sol --rpc-url <your_rpc_url> --private-key <your_private_key>
```

## Contributing

Contributions are welcome! This is a learning project, so feel free to:

- Add new upgradable contract examples
- Improve documentation
- Submit bug fixes
- Enhance test coverage

Please ensure all code follows Solidity best practices and includes comprehensive tests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
