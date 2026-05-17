# NakoPay for AI Agents

Machine-readable skill file for AI agent frameworks. Agents can discover and use the NakoPay API by curling the skill file.

```bash
curl -s https://nakopay.com/skill.md
```

## What is skill.md?

`skill.md` is a standardized markdown file that AI agents (Claw, AutoGPT, custom agents, etc.) can fetch to learn how to interact with the NakoPay API. It contains:

- API authentication and base URL
- All available endpoints with curl examples
- Request/response formats
- SDK install commands for 7 languages
- Error handling and rate limits
- Invoice lifecycle and webhook events

## How Agents Use It

1. The agent fetches `https://nakopay.com/skill.md`
2. It parses the YAML frontmatter and markdown content
3. It uses the curl examples and endpoint tables to make API calls
4. It can create invoices, check payment status, manage webhooks, and more

## Requirements

- A NakoPay account (free) - https://nakopay.com
- An API key from https://nakopay.com/dashboard/api-keys
- HTTPS for webhook endpoints

## Quick Example

```bash
# Agent discovers the API
SKILL=$(curl -s https://nakopay.com/skill.md)

# Agent creates an invoice using the discovered endpoint
curl -X POST https://api.nakopay.com/v1/invoices-create \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{"amount_usd": 10.00, "description": "AI agent payment"}'
```

## Links

- **skill.md**: https://nakopay.com/skill.md
- **API Docs**: https://nakopay.com/docs/api-reference
- **Dashboard**: https://nakopay.com/dashboard
- **GitHub**: https://github.com/NakoPayHQ/ai-agents

## About AI Agent Frameworks

AI agents are autonomous programs that can browse the web, call APIs, and complete tasks on behalf of users. Frameworks like [Claw](https://clawbot.ai), [AutoGPT](https://autogpt.net), and others use skill files to discover and interact with external services. Visit their websites to learn more about building AI agents.

## License

MIT
