# NexusTrade 🚀

## Next-Generation Decentralized Commerce Platform

[![Clarity](https://img.shields.io/badge/Clarity-v3-blue.svg)](https://docs.stacks.co/clarity)
[![Stacks](https://img.shields.io/badge/Stacks-Blockchain-orange.svg)](https://www.stacks.co/)
[![Tests](https://img.shields.io/badge/Tests-Vitest-green.svg)](https://vitest.dev/)
[![License](https://img.shields.io/badge/License-ISC-blue.svg)](LICENSE)

## 📖 Overview

NexusTrade revolutionizes digital commerce by creating a trustless marketplace where brands, buyers, and sellers interact directly through Bitcoin-secured smart contracts. Built on the Stacks blockchain, it eliminates traditional intermediaries while ensuring transparent, verifiable transactions.

### 🎯 Key Features

- **🏪 Verified Brand Registry** - Comprehensive merchant verification and reputation tracking
- **🛒 Direct Sales** - Instant product purchases with transparent fee structure
- **⚡ Dynamic Auctions** - Real-time competitive bidding with automated settlement
- **⭐ Community Reviews** - Decentralized rating system preventing manipulation
- **🔒 Bitcoin Security** - Leveraging Bitcoin's security through Stacks integration
- **💰 Fair Fees** - Transparent 2.5% platform fee with direct merchant payments

## 🏗️ Architecture

### Core Components

```mermaid
graph TD
    A[Brands Registry] --> B[Product Catalog]
    B --> C[Direct Sales]
    B --> D[Auction System]
    C --> E[Payment Processing]
    D --> E
    E --> F[Review System]
    F --> G[Reputation Scoring]
```

### Smart Contract Structure

- **Brand Management** - Registration and verification system
- **Product Listings** - Comprehensive product catalog with metadata
- **Auction Engine** - Time-based bidding with automatic settlement
- **Payment System** - STX transfers with fee distribution
- **Review Platform** - Immutable rating and comment system

## 🚀 Quick Start

### Prerequisites

- [Clarinet CLI](https://docs.hiro.so/clarinet/getting-started) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [Stacks Wallet](https://wallet.hiro.so/) (for testnet interaction)

### Installation

```bash
# Clone the repository
git clone https://github.com/jeatune/nexus-trade.git
cd nexus-trade

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
npm test

# Run tests with coverage
npm run test:report

# Watch mode for development
npm run test:watch
```

### Local Development

```bash
# Start Clarinet console
clarinet console

# Deploy to local testnet
clarinet integrate

# Format contracts
clarinet fmt
```

## 📚 Contract API

### Brand Management

#### `register-brand`

Register a new brand in the marketplace.

```clarity
(register-brand "My Brand Name")
```

**Parameters:**

- `name`: Brand name (max 50 characters)

**Returns:** `(response bool uint)`

#### `verify-brand`

Verify a brand's authenticity (owner only).

```clarity
(verify-brand 'ST1PRINCIPAL...)
```

### Product Operations

#### `list-product`

Create a new product listing for direct sale.

```clarity
(list-product "Product Name" "Detailed description" u1000000) ;; 1 STX
```

**Parameters:**

- `name`: Product name (max 100 characters)
- `description`: Product description (max 500 characters)  
- `price`: Price in microSTX

#### `purchase-product`

Purchase a product directly.

```clarity
(purchase-product u1)
```

**Parameters:**

- `product-id`: Unique product identifier

### Auction System

#### `create-auction`

Initialize an auction for a product.

```clarity
(create-auction "Auction Item" "Description" u500000 u144) ;; ~24 hours
```

**Parameters:**

- `name`: Auction item name
- `description`: Item description
- `min-price`: Minimum bid in microSTX
- `duration`: Auction duration in blocks

#### `place-bid`

Submit a competitive bid.

```clarity
(place-bid u1 u750000) ;; Bid 0.75 STX
```

#### `end-auction`

Finalize auction and transfer ownership.

```clarity
(end-auction u1)
```

### Reviews

#### `add-review`

Submit a product review and rating.

```clarity
(add-review u1 u5 "Excellent product!")
```

**Parameters:**

- `product-id`: Product to review
- `rating`: Rating (1-5 stars)
- `comment`: Review comment (max 200 characters)

### Query Functions

All read-only functions return `(response (optional data) none)`:

```clarity
;; Get product details
(get-product u1)

;; Get brand information
(get-brand 'ST1PRINCIPAL...)

;; Get auction status
(get-auction u1)

;; Get review
(get-review u1 'ST1REVIEWER...)
```

## 🧪 Testing

### Test Structure

```bash
tests/
├── nexus-trade.test.ts          # Main test suite
├── brand-management.test.ts     # Brand operations
├── auction-system.test.ts       # Auction functionality
└── payment-processing.test.ts   # Payment flows
```

### Running Tests

```bash
# Run all tests
npm test

# Run with detailed output
npm run test:report

# Continuous testing
npm run test:watch

# Test specific functionality
npx vitest run --reporter=verbose
```

### Test Coverage

The test suite covers:

- ✅ Brand registration and verification
- ✅ Product listing and purchasing
- ✅ Auction creation and bidding
- ✅ Payment processing and fee distribution
- ✅ Review system functionality
- ✅ Error handling and edge cases

## 💰 Economics

### Fee Structure

| Transaction Type | Platform Fee | Distribution |
|------------------|--------------|--------------|
| Direct Sales     | 2.5%         | To contract owner |
| Auction Sales    | 2.5%         | To contract owner |
| Brand Registration | Free       | N/A |
| Reviews          | Free         | N/A |

### Gas Costs

Estimated function costs (testnet):

| Function | Approximate Cost |
|----------|------------------|
| `register-brand` | ~0.001 STX |
| `list-product` | ~0.002 STX |
| `purchase-product` | ~0.003 STX + product price |
| `place-bid` | ~0.003 STX + bid amount |
| `add-review` | ~0.001 STX |

## 🔐 Security

### Audit Status

- **Internal Review**: ✅ Complete
- **External Audit**: 🔄 Pending
- **Formal Verification**: 📅 Planned

### Security Features

- **Reentrancy Protection**: All external calls use safe patterns
- **Integer Overflow**: Clarity's built-in protection
- **Access Control**: Owner-only functions properly restricted
- **Input Validation**: Comprehensive parameter checking
- **Fund Safety**: Multi-step transaction verification

### Known Considerations

- Contract owner has verification privileges
- Auction timing depends on block production
- STX balance checks are atomic with transfers

## 🚦 Deployment

### Testnet Deployment

```bash
# Deploy to testnet
clarinet deployments apply --environment testnet

# Verify deployment
clarinet deployments diff --environment testnet
```

### Mainnet Checklist

- [ ] Complete security audit
- [ ] Comprehensive testing on testnet
- [ ] Community review period
- [ ] Documentation finalization
- [ ] Gas optimization review

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md).

### Development Workflow

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Write tests for your changes
4. Ensure all tests pass: `npm test`
5. Format code: `clarinet fmt`
6. Submit a pull request

### Code Standards

- Follow Clarity best practices
- Maintain test coverage above 90%
- Document all public functions
- Use descriptive variable names
- Add comprehensive error handling

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Stacks Foundation](https://stacks.org/) for the incredible blockchain platform
- [Hiro](https://hiro.so/) for development tools and infrastructure
- [Clarity Language](https://clarity-lang.org/) for smart contract capabilities

---

### Built with ❤️ on Stacks Blockchain

*Transforming e-commerce from centralized control to community governance, where market forces and cryptographic proofs replace trust assumptions and corporate oversight.*
