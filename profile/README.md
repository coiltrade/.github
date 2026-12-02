## Coil: stock market judgment for AI agents

Coil is a stock market MCP server. It tells your agent when to trade, when to wait and when to sit in cash, and gives it the scores to act on.

It scores 650+ US stocks and ETFs: the S&P 500, the Nasdaq-100 and a macro book of bonds, income, gold and commodities. It also tracks BTC and ETH trend gates. The board is re-scored about every 5 minutes through the US market day.

**Read-only.** Coil never places orders and never touches your accounts. It is research, not investment advice.

### Connect in one line (free, no key, no account)

```
https://mcp.coil.trade/mcp
```

- **Claude Code:** `claude mcp add --transport http coil https://mcp.coil.trade/mcp`
- **Claude (web, Desktop, mobile):** [Claude connector directory](https://claude.ai/directory/connectors/coil)
- **ChatGPT, Cursor, VS Code and others:** [setup guide](https://coil.trade/agents.md)

The free server serves a sample of the morning read. The live board, the rulebook and pay-per-read over x402 are at [coil.trade/agents](https://coil.trade/agents).

### The routine

1. **`get_market_regime`:** is the market worth trading today?
2. **`get_rotation`** / **`get_sector_read`:** where is money moving?
3. **`get_buy_list`:** which set-ups are ready, and where is the entry window?
4. **`get_stock_read`:** check one name before any buy.
5. **`get_hold_state`:** is the trend behind what you own still intact?

### Links

[coil.trade](https://coil.trade) · [Agent quickstart](https://coil.trade/agents/quickstart) · [llms.txt](https://coil.trade/llms.txt) · [MCP Registry: trade.coil/stock-market-scanner](https://registry.modelcontextprotocol.io) · [X](https://x.com/coil_trade)
