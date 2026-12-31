<img src="icon.png" alt="halal.sh logo" width="72">

# halal.sh: MCP server for halal stock screening

Add our halal stock and ETF screener to Claude, ChatGPT or any AI app that takes an MCP server. Ask if a stock is Shariah compliant, and get the answer from our analysis.

```
https://api.halal.sh/mcp
```

We host the server, so there is nothing to install. It uses Streamable HTTP, and you connect with your halal.sh account or an API key.

## What you can ask

- Is NVDA halal?
- Screen my portfolio: AAPL, MSFT, TSLA and JPM
- Which of HLAL's largest holdings are not compliant?
- Show me the calculation behind Tesla's debt ratio
- Has Apple ever been non-compliant?
- Does Microsoft have ties to the Israeli occupation?
- What does AAOIFI Standard 21 say about interest-bearing debt?

## What your AI app gets from us

We screen each company against AAOIFI Standard 21 from its own filings. For a stock, your AI app gets:

- Compliant or non-compliant, and why
- The debt, cash and prohibited income ratios, each beside its limit
- What the company sells, and how much of its revenue each business brings in
- How much of your income from the stock to purify
- Any involvement we have found in the Israeli occupation or weapons, and any ties to Israel
- The filings the figures come from, and the date of the analysis

Your AI app can also screen up to 50 stocks in one question, and show how much of an ETF is compliant, holding by holding.

We screen against three limits from the standard:

| Ratio | Limit |
|---|---|
| Debt | 30% of market cap |
| Cash | 30% of market cap |
| Prohibited income | 5% of revenue |

[Read how we screen](https://halal.sh/compliance-methodology), including the businesses we rule out.

A status is our analysis against a published standard on the date shown. It is not financial or religious advice.

## Add halal.sh to Claude

[Open halal.sh in Claude's directory](https://claude.ai/directory/halal-sh), choose Connect and sign in with your halal.sh account.

Or add our address yourself:

1. Open Connectors in Claude, then choose Add and Add custom connector.
2. Paste this address, then choose Continue and Add: `https://api.halal.sh/mcp`
3. Choose Connect and sign in with your halal.sh account.

## Add halal.sh to ChatGPT

You can add it on the web only, and not on every ChatGPT plan.

1. On the web, open Plugins in ChatGPT, then choose the plus and Add custom MCP server.
2. Name it halal.sh and paste this address under Connection: `https://api.halal.sh/mcp`
3. Accept the notice, choose Create as a plugin and sign in with your halal.sh account.

To use it in a chat, type `@` and choose halal.sh.

## Add halal.sh to Claude Code, Codex, Gemini CLI, Cursor or VS Code

These use an API key. [Create a key](https://halal.sh/account/api), then put it in place of `hsh_sandbox_your_key`. A sandbox key is free.

Claude Code:

```bash
claude mcp add --transport http halal https://api.halal.sh/mcp \
  --header "Authorization: Bearer hsh_sandbox_your_key"
```

Codex, in `~/.codex/config.toml`:

```toml
[mcp_servers.halal]
url = "https://api.halal.sh/mcp"
http_headers = { "Authorization" = "Bearer hsh_sandbox_your_key" }
```

Gemini CLI:

```bash
gemini mcp add --transport http halal https://api.halal.sh/mcp \
  --header "Authorization: Bearer hsh_sandbox_your_key"
```

Cursor, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "halal": {
      "url": "https://api.halal.sh/mcp",
      "headers": { "Authorization": "Bearer hsh_sandbox_your_key" }
    }
  }
}
```

VS Code, in `.vscode/mcp.json`:

```json
{
  "servers": {
    "halal": {
      "type": "http",
      "url": "https://api.halal.sh/mcp",
      "headers": { "Authorization": "Bearer hsh_sandbox_your_key" }
    }
  }
}
```

Treat the key like a password. The VS Code file is inside your project, so keep it out of git.

## Add halal.sh to another app

In any app that supports MCP servers, add `https://api.halal.sh/mcp` and sign in with your halal.sh account.

## What each plan includes

- **Free:** You can ask about 12 stocks and ETFs: AAPL, MSFT, NVDA, GOOGL, JPM, GS, META, TSLA, JNJ, AMZN, SPY and HLAL.
- **[Plus](https://halal.sh/plans):** You can ask about every stock and ETF we cover, and find stocks by sector, country or size.
- **[Developer](https://docs.halal.sh/licensing):** You can ask about every stock and ETF we cover, and show our results to the users of your own product with a credit to halal.sh.

## What each tool looks up

Your AI app can look up stocks and ETFs. It cannot see your lists, trade or move money.

| Tool | Looks up |
|---|---|
| `screen_stock` | Whether a stock is compliant and why, with its ratios, what to purify and our ethical screening |
| `screen_portfolio` | Up to 50 stocks at once: whether each is compliant, with our ethical screening |
| `discover_stocks` | Stocks by compliance, sector, country, size or financial health (Plus and Developer plans only) |
| `search_instruments` | The ticker of a stock or ETF, from its name |
| `get_financials` | The figures in a company's filings, and the ratios we calculate from them |
| `get_evidence_packet` | The calculation behind each ratio, and the filing each figure comes from |
| `get_compliance_history` | How a stock's compliance has changed over time |
| `get_financial_health` | How strong a company's finances are (only companies that file with the US SEC) |
| `get_etf` | How much of an ETF is compliant |
| `get_etf_holdings` | Which of an ETF's holdings are compliant |
| `get_methodology` | The limits and rules we screen against |
| `search_methodology` | What AAOIFI Standard 21 says about a rule |

## Help

Read the [setup guide](https://docs.halal.sh/mcp-server), or email salaam@halal.sh.

[`server.json`](server.json) is our entry in the official MCP registry, under the name `sh.halal/mcp`.
