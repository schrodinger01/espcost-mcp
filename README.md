# espcost-mcp

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-schrodinger01-espcost-mcp-f331cc62/badge.svg)](https://www.tensorblock.co/mcp/servers/github-schrodinger01-espcost-mcp-f331cc62)

Read-only MCP server for verified USD email marketing prices.

- Endpoint: https://espcost.com/api/mcp
- Docs: https://espcost.com/mcp
- Transport: Streamable HTTP
- Auth: none
- Protocol: JSON-RPC 2.0 (`2025-06-18`, `2025-03-26`, `2024-11-05`)

The server prices Klaviyo, Mailchimp, Omnisend, Brevo, MailerLite, ActiveCampaign, Kit, Flodesk, and Constant Contact from official public USD rate cards. Quotes sort by monthly cost.

## Tools

- `calculate_email_marketing_cost` — USD quotes for the platforms that match a contact count and send rate.
- `compare_email_providers` — side-by-side quotes, the cheaper platform, and the price gap.
- `get_provider_pricing_details` — billing rules and a quote for every published plan on one platform.

## Cursor

`.cursor/mcp.json`

```json
{
  "mcpServers": {
    "espcost": {
      "url": "https://espcost.com/api/mcp"
    }
  }
}
```

## Claude Code

```bash
claude mcp add --transport http espcost https://espcost.com/api/mcp
```

## curl

```bash
curl -s https://espcost.com/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"calculate_email_marketing_cost","arguments":{"contacts":10000,"sends_per_month":4,"billing_cycle":"monthly"}}}'
```

## Source

Pricing data and the hosted server are published by ESP Cost at https://espcost.com. The check date is the `verifiedAt` field on `GET https://espcost.com/api/mcp`.
