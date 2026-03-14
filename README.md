# TetherAgent — Autonomous DeFi Agent with Non-Custodial WDK Wallet

**TetherAgent** is an AI-powered autonomous DeFi agent that manages a non-custodial wallet using Tether's WDK (Wallet Development Kit). Users set strategies in natural language, and the agent monitors markets and executes trades autonomously while keeping private keys client-side.

🔗 **Live Demo**: [riven-tetheragent.surge.sh](https://riven-tetheragent.surge.sh)

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    TetherAgent UI                     │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  Chat Panel   │  │  Portfolio   │  │  Strategy  │ │
│  │  (NLP Input)  │  │  Dashboard   │  │  Manager   │ │
│  └──────┬───────┘  └──────┬───────┘  └─────┬──────┘ │
│         │                  │                │         │
│  ┌──────┴──────────────────┴────────────────┴──────┐ │
│  │              AI Agent Engine                     │ │
│  │  ┌─────────┐ ┌──────────┐ ┌──────────────────┐ │ │
│  │  │ NLP     │ │ Strategy │ │ Risk Management  │ │ │
│  │  │ Parser  │ │ Executor │ │ (Stop-Loss/TP)   │ │ │
│  │  └────┬────┘ └────┬─────┘ └────────┬─────────┘ │ │
│  └───────┼───────────┼────────────────┼────────────┘ │
│          │           │                │               │
│  ┌───────┴───────────┴────────────────┴────────────┐ │
│  │           Tether WDK Layer                       │ │
│  │  ┌──────────────┐  ┌─────────────────────────┐  │ │
│  │  │ @tetherto/wdk│  │ @tetherto/wdk-wallet-evm│  │ │
│  │  │ (Core)       │  │ (EVM Wallets)           │  │ │
│  │  └──────────────┘  └─────────────────────────┘  │ │
│  │  ┌─────────────────────────────────────────────┐ │ │
│  │  │ @tetherto/wdk-protocol-lending-aave-evm     │ │ │
│  │  │ (Aave Lending Integration)                  │ │ │
│  │  └─────────────────────────────────────────────┘ │ │
│  └──────────────────────────────────────────────────┘ │
│                                                       │
│  ┌──────────────────────────────────────────────────┐ │
│  │           Price Engine (Real-time Simulation)     │ │
│  │  13 tokens • 3s updates • Sparkline history       │ │
│  └──────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

## How It Uses WDK

TetherAgent integrates Tether's WDK at its core:

1. **Non-Custodial Wallet Creation**: Uses `@tetherto/wdk` to generate BIP-39 seed phrases and `@tetherto/wdk-wallet-evm` to create EVM-compatible wallets. Private keys are derived client-side and never transmitted.

2. **Multi-Chain Support**: WDK's modular wallet system supports Ethereum, Polygon, Arbitrum, Optimism, BSC, and Avalanche through a single unified interface.

3. **Transaction Signing**: All transactions are signed locally using WDK's wallet accounts. The AI agent proposes transactions, but the user must approve each one, maintaining full custody.

4. **Protocol Integration**: Uses `@tetherto/wdk-protocol-lending-aave-evm` for DeFi lending operations on Aave, demonstrating WDK's protocol module system.

5. **Seed Phrase Management**: WDK's `getRandomSeedPhrase()` and `isValidSeedPhrase()` handle secure wallet generation and recovery.

## Key Features

### AI Agent Chat
- Natural language strategy input: "Swap 100 USDT for ETH when price drops below $3000"
- Supports: swaps, stop-loss, take-profit, DCA, lending, bridging, portfolio rebalancing
- Context-aware responses with portfolio status

### Strategy Engine
- Rule-based NLP parser converts natural language to condition/action pairs
- Real-time price monitoring with automatic strategy execution
- Risk score calculation (5-95) based on amount, token volatility, and action type
- P&L tracking per strategy

### Non-Custodial Security
- Seed phrase generated and stored client-side only
- Agent proposes transactions, user must approve each one
- No server-side key storage, no custodial risk
- WDK ensures BIP-44 standard derivation paths

### Portfolio Dashboard
- Real-time token prices with 24h change and sparkline charts
- Holdings breakdown with portfolio allocation
- Transaction history with human-readable descriptions
- Multi-chain portfolio view

## Tech Stack

- **Frontend**: SvelteKit 5 (Runes) + TypeScript
- **Wallet**: @tetherto/wdk + @tetherto/wdk-wallet-evm
- **DeFi Protocols**: @tetherto/wdk-protocol-lending-aave-evm
- **Charts**: Inline SVG sparklines
- **Styling**: Custom CSS with Tether green (#50AF95) terminal aesthetic
- **Fonts**: JetBrains Mono (data) + Inter (UI)
- **Deploy**: Static SPA via @sveltejs/adapter-static

## Getting Started

```bash
# Clone the repository
git clone https://github.com/riven-aigent/tetheragent.git
cd tetheragent

# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## Supported Strategies

| Strategy | Example Command |
|----------|----------------|
| Price Swap | "Swap 100 USDT for ETH when price drops below $3000" |
| Stop-Loss | "Set stop-loss for ETH at $2800" |
| Take-Profit | "Set take-profit for ETH at $4000" |
| DCA | "DCA 50 USDT into ETH every 1 day" |
| Lending | "Lend 1000 USDT on Aave" |
| Bridge | "Bridge 500 USDT from ethereum to arbitrum" |
| Rebalance | "Rebalance portfolio to 60% ETH and 40% USDT" |

## Hackathon Tracks

- **Autonomous DeFi Agent**: Full AI-powered agent with NLP strategy parsing, autonomous execution, and risk management
- **Best Overall**: Comprehensive demo of WDK capabilities across wallet creation, multi-chain support, and protocol integration

## License

MIT

---

Built with Tether WDK for the **Tether Hackathon Galactica: WDK Edition 1** 🚀
