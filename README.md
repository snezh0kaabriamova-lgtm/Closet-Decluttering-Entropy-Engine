# Closet-Decluttering-Entropy-Engine

Turns a 20-minute closet tidy-up into a full-scale taxonomy of socks and a three-bin system you'll abandon in a week.

## Overview

The Closet-Decluttering-Entropy-Engine is a blockchain-based organizational system designed to bring order to the chaos of closet management. Built on the Stacks blockchain using Clarity smart contracts, this project implements advanced algorithms for maintaining perfect closet organization that you'll appreciate but probably never maintain.

## Features

### 🧥 Hanger Geometry Optimizer
- Continuously monitors and adjusts hanger spacing
- Maintains mathematically perfect 120° angles between hangers
- Provides real-time notifications about spacing deviations
- Tracks hanger positions with millimeter precision

### 🔌 Mystery Cable Classifier
- Uses deterministic logic to categorize unknown cables
- Implements a sophisticated "keep, might need someday" classification system
- Maintains a permanent blockchain record of every cable decision
- Ensures you never accidentally throw away that one important cable

## Smart Contracts

### `hanger-geometry-optimizer.clar`
Rearranges hangers every hour to maintain perfect 120° spacing you'll never notice. This contract provides functions for:
- Registering hangers in your closet system
- Calculating optimal spacing between hangers
- Tracking hanger positions over time
- Generating optimization reports

### `mystery-cable-classifier.clar`
Uses ML-inspired logic to label all unknown cables as 'keep, might need someday'. Features include:
- Cable registration and classification
- Historical tracking of cable decisions
- Category management for cable types
- Retrieval of classification recommendations

## Technology Stack

- **Blockchain**: Stacks
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet
- **Testing**: Vitest

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Node.js and npm
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/snezh0kaabriamova-lgtm/Closet-Decluttering-Entropy-Engine.git

# Navigate to project directory
cd Closet-Decluttering-Entropy-Engine

# Install dependencies
npm install
```

### Running Tests

```bash
# Check contract syntax
clarinet check

# Run tests
npm test
```

### Deployment

```bash
# Deploy to Devnet
clarinet integrate

# Deploy to Testnet
clarinet publish --testnet
```

## Usage

### Hanger Geometry Optimizer

```clarity
;; Register a new hanger
(contract-call? .hanger-geometry-optimizer register-hanger u1 u100)

;; Check hanger spacing
(contract-call? .hanger-geometry-optimizer calculate-spacing u1 u2)

;; Get optimization report
(contract-call? .hanger-geometry-optimizer get-optimization-report u1)
```

### Mystery Cable Classifier

```clarity
;; Register a cable
(contract-call? .mystery-cable-classifier register-cable "USB-something" "Black cable, 2ft")

;; Classify a cable
(contract-call? .mystery-cable-classifier classify-cable u1)

;; Get cable info
(contract-call? .mystery-cable-classifier get-cable-info u1)
```

## Project Structure

```
Closet-Decluttering-Entropy-Engine/
├── contracts/
│   ├── hanger-geometry-optimizer.clar
│   └── mystery-cable-classifier.clar
├── tests/
│   ├── hanger-geometry-optimizer.test.ts
│   └── mystery-cable-classifier.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## Why Blockchain?

Because if you're going to over-engineer your closet organization, you might as well do it with immutable, decentralized technology. Every hanger adjustment and cable classification decision is permanently recorded on the blockchain, ensuring complete transparency and accountability in your organizational journey.

## Contributing

Contributions are welcome! Feel free to submit issues or pull requests to help improve the Closet-Decluttering-Entropy-Engine.

## License

MIT License - Feel free to use this project to over-organize your own closet.

## Disclaimer

This project is intended for organizational enthusiasts who appreciate the beauty of perfectly spaced hangers and meticulously categorized cables. Results may vary. The developers are not responsible for the inevitable abandonment of your three-bin system or the accumulation of cables labeled "might need someday."
