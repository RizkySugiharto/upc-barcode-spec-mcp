# UPC & EAN Barcode-to-Product Spec MCP

[![M8ven Score](https://m8ven.ai/badge/mcp/rizkysugiharto-upc-barcode-spec-mcp-dm2c76?v=626fcf7d2772951551114c07671145de)](https://m8ven.ai/mcp/rizkysugiharto-upc-barcode-spec-mcp-dm2c76?s=readme)

Serverless **Model Context Protocol (MCP)** server for autonomous reseller, inventory, and e-commerce cataloging AI agents. Converts UPC-A (12), EAN-13 (13), EAN-8 (8), and GTIN-14 (14) barcodes into normalized product specifications and deterministic eBay/Amazon listing drafts.

- **MCP Endpoint:** `https://upc-barcode-spec-mcp.vercel.app/mcp` (Streamable HTTP)
- **Agent Discovery:** `https://upc-barcode-spec-mcp.vercel.app/llms.txt`
- **Server Card:** `https://upc-barcode-spec-mcp.vercel.app/.well-known/mcp.json`

## Tools & Pricing

| Tool | Billing | Cost | Description |
| :--- | :--- | :--- | :--- |
| `validate_barcodes` | **FREE** | `$0.00` | Local GS1 Modulo-10 check-digit & format validator (1–50 barcodes) |
| `lookup_barcode_spec` | **Paid (x402)** | `$0.005 USDC` | Single barcode lookup across OpenFoodFacts → OpenBeautyFacts → UPCitemdb + eBay/Amazon draft |
| `batch_lookup_barcodes` | **Paid (x402)** | `$0.01 USDC` | Batch lookup for 2–5 barcodes in a single call |

All MCP discovery methods (`initialize`, `ping`, `tools/list`, `resources/list`, `resources/read`, `prompts/list`, `prompts/get`) and `validate_barcodes` are **100% free ($0.00)** and require no account or API key. Paid tool calls settle in USDC on Base (`eip155:8453`) via the PayAI Facilitator (`https://facilitator.payai.network`).

## Client Configuration

```json
{
  "mcpServers": {
    "upc-barcode-spec": {
      "url": "https://upc-barcode-spec-mcp.vercel.app/mcp"
    }
  }
}
```

## Attribution

Product data sourced from Open Food Facts and Open Beauty Facts is licensed under the **Open Database License (ODbL-1.0)** and includes explicit `attribution` metadata in every response.
