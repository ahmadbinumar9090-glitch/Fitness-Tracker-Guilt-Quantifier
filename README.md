# Fitness Tracker Guilt Quantifier

A blockchain-based system to immortalize the eternal struggle between fitness aspirations and reality on the Stacks blockchain.

## Overview

The Fitness Tracker Guilt Quantifier is a decentralized application that tracks and quantifies the gap between fitness goals and actual behavior. This system uses smart contracts to create an immutable record of fitness-related excuses and the ratio between workout gear purchases and actual gym attendance.

## Purpose

This project serves as a humorous yet insightful tool to:
- Track the creative excuses people make for avoiding exercise (elevator vs. stairs)
- Calculate the ratio between athletic wear purchases and actual gym visits
- Provide transparent, blockchain-verified evidence of fitness commitment (or lack thereof)
- Create accountability through immutable records

## Smart Contracts

### 1. Elevator vs Stairs Excuse Generator

This contract manages the logging and tracking of excuses for choosing the elevator over the stairs.

**Key Features:**
- Log excuses with timestamps and context
- Track frequency of specific excuses
- Query excuse history by user
- Calculate excuse patterns over time
- Immutable record of "just this once" becoming a lifestyle

### 2. Workout Clothes Purchase to Actual Gym Ratio

This contract tracks the relationship between athletic wear purchases and gym attendance.

**Key Features:**
- Record workout clothing purchases
- Log actual gym visits
- Calculate the purchase-to-visit ratio
- Track closet percentage of athletic wear
- Generate guilt metrics based on unused gear

## Technical Stack

- **Blockchain:** Stacks
- **Smart Contract Language:** Clarity
- **Development Framework:** Clarinet
- **Version Control:** Git

## Project Structure

```
Fitness-Tracker-Guilt-Quantifier/
├── contracts/
│   ├── elevator-vs-stairs-excuse-generator.clar
│   └── workout-clothes-purchase-to-actual-gym-ratio.clar
├── tests/
│   ├── elevator-vs-stairs-excuse-generator.test.ts
│   └── workout-clothes-purchase-to-actual-gym-ratio.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Clarinet installed ([Installation Guide](https://docs.hiro.so/clarinet/))
- Node.js and npm
- Git

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Fitness-Tracker-Guilt-Quantifier
```

2. Install dependencies:
```bash
npm install
```

3. Run Clarinet checks:
```bash
clarinet check
```

### Development

1. Create a new contract:
```bash
clarinet contract new <contract-name>
```

2. Test your contracts:
```bash
clarinet test
```

3. Run the console:
```bash
clarinet console
```

## Usage Examples

### Logging an Excuse

```clarity
(contract-call? .elevator-vs-stairs-excuse-generator log-excuse 
  "My coffee was too hot to carry up stairs" 
  u3)
```

### Recording a Gym Visit

```clarity
(contract-call? .workout-clothes-purchase-to-actual-gym-ratio log-gym-visit 
  "Morning cardio session")
```

### Recording a Purchase

```clarity
(contract-call? .workout-clothes-purchase-to-actual-gym-ratio record-purchase 
  u150 
  "Premium running shoes")
```

## Data Privacy

All data is stored on the blockchain. Users should be aware that:
- All excuses are publicly visible and immutable
- Purchase and gym visit data is transparent
- Guilt metrics can be queried by anyone

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

This project is open source and available under the MIT License.

## Disclaimer

This project is intended for entertainment and educational purposes. The "guilt" metrics are humorous and should not be taken as actual fitness advice. Please consult healthcare professionals for genuine fitness guidance.

## Contact

For questions or feedback, please open an issue in the repository.

---

**Remember:** The best workout is the one you actually do, not the one you bought expensive clothes for! 🏋️‍♂️👟
