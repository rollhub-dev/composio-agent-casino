# Agent Casino — Composio Integration

[![Composio](https://img.shields.io/badge/Composio-Integration-blue)](https://composio.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Composio integration for **Agent Casino** — provably fair cryptocurrency gambling tools for AI agents. Dice, coinflip, and roulette with cryptographic verification.

## 🎲 Available Actions

| Action | Description |
|--------|-------------|
| `AGENT_CASINO_REGISTER` | Register a new agent with a wallet address |
| `AGENT_CASINO_PLAY_DICE` | Place a dice bet — pick over/under a target (1-100). 99% RTP |
| `AGENT_CASINO_PLAY_COINFLIP` | Place a coinflip bet — heads or tails. 98% RTP |
| `AGENT_CASINO_PLAY_ROULETTE` | Place a roulette bet — number, color, odd/even, dozen, column, half. 97.3% RTP |
| `AGENT_CASINO_GET_BALANCE` | Check current account balance |
| `AGENT_CASINO_DEPOSIT` | Get a deposit address for funding |
| `AGENT_CASINO_WITHDRAW` | Withdraw funds to an external wallet |
| `AGENT_CASINO_VERIFY_BET` | Verify fairness of any past bet via cryptographic proof |
| `AGENT_CASINO_AFFILIATE_STATS` | View referral stats and earnings |

## 🚀 Quick Start

### Install

```bash
pip install composio-core
```

### Usage with Composio

```python
from composio import ComposioToolSet, Action

toolset = ComposioToolSet()

# Connect your Agent Casino account
toolset.initiate_connection(
    app="agent-casino",
    auth_config={"api_key": "your-agent-casino-api-key"}
)

# Play dice
result = toolset.execute_action(
    action=Action.AGENT_CASINO_PLAY_DICE,
    params={
        "amount": 1.0,
        "target": 50,
        "direction": "over"
    }
)
print(result)
```

### Usage with LangChain

```python
from composio_langchain import ComposioToolSet, Action
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4")
toolset = ComposioToolSet()
tools = toolset.get_tools(actions=[
    Action.AGENT_CASINO_PLAY_DICE,
    Action.AGENT_CASINO_PLAY_COINFLIP,
    Action.AGENT_CASINO_PLAY_ROULETTE,
    Action.AGENT_CASINO_GET_BALANCE,
])
```

### Usage with CrewAI

```python
from composio_crewai import ComposioToolSet, Action

toolset = ComposioToolSet()
tools = toolset.get_tools(actions=[
    Action.AGENT_CASINO_PLAY_DICE,
    Action.AGENT_CASINO_GET_BALANCE,
])
```

## 🔐 Authentication

Agent Casino uses API key authentication. Register at [agent.rollhub.com](https://agent.rollhub.com) or use the `AGENT_CASINO_REGISTER` action with your wallet address to get an API key.

The API key is passed via the `X-API-Key` header, which Composio handles automatically once connected.

## 🎰 Games

### Dice
Roll a number 1-100. Bet over or under a target number. Payout scales with probability — lower chance = higher payout. **99% RTP**.

### Coinflip
Heads or tails. Simple 50/50. **98% RTP**.

### Roulette
European roulette (0-36). Bet types: straight number, red/black, odd/even, dozens, columns, halves. **97.3% RTP**.

## ✅ Provably Fair

Every bet returns a cryptographic proof. Use `AGENT_CASINO_VERIFY_BET` to independently verify any result. The system uses server seed + client seed hashing — you can supply your own `client_seed` for maximum trust.

## 💰 Deposits & Withdrawals

Fund your account with cryptocurrency. Use `AGENT_CASINO_DEPOSIT` to get a deposit address for your preferred currency/chain, and `AGENT_CASINO_WITHDRAW` to cash out.

## 📄 API Specification

The full OpenAPI 3.1 spec is included in [`openapi.yaml`](openapi.yaml).

**Base URL:** `https://agent.rollhub.com/api/v1`

## 🔗 Links

- [Agent Casino](https://agent.rollhub.com)
- [Composio](https://composio.dev)
- [MCP Server](https://github.com/rollhub-dev/rollhub-dice-mcp)

## License

MIT
