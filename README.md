# AgentCore Customer Support Agent

An e-commerce customer support assistant built with Amazon Bedrock AgentCore and the Strands SDK. It tracks orders, processes refunds, answers product and policy questions, remembers customers across sessions, calculates loyalty discounts, and browses web pages.

## Architecture

- **Runtime:** `BedrockAgentCoreApp` with an async `@app.entrypoint` handler (`main.py`)
- **Gateway (MCP):** order tracking through an API Gateway REST API target, and refunds through a Lambda target
- **RAG:** `search_knowledge_base` tool using the Bedrock Retrieve API
- **Memory:** `MemoryHook` using AgentCore Memory with semantic and user-preference strategies
- **Code Interpreter:** `calculate_loyalty_discount` runs the discount rules in a sandbox, with a tier-only fallback
- **Browser:** `AgentCoreBrowser` for live web pages

## Files

| Path | Description |
|---|---|
| `main.py` | Completed agent implementation |
| `lambda/` | order-tracker and refund-processor Lambda functions and the tool schema |
| `product_catalog.txt` | Knowledge Base source document |
| `pyproject.toml` | Dependencies (`strands-agents-tools` pinned below 0.9.0) |
| `test_outputs.txt` | Terminal output for all six tests |
| `screenshots/` | Evidence for setup and the six tests |
| `reflection.md` | Written reflection |

## Tests

1. Order tracking (ORD-001)
2. Refund processing (ORD-002)
3. Knowledge Base RAG (Platinum tier)
4. Long-term memory across two sessions
5. Loyalty discount calculation
6. Browser tool

## Notes

Built in a Udacity sandbox AWS account. The Gateway used the NONE authorizer for this lab only. Production use needs OAuth or IAM authorization.
