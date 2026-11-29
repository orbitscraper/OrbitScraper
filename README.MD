# OrbitScraper — SERP API & MCP Server

**Live search data for developers, applications, and AI agents.**

OrbitScraper makes it easy to access structured search engine results without managing proxies, CAPTCHAs, or search scraping infrastructure. Integrate live search data into your application through our SERP API, or connect your AI assistant through our MCP Server.

[![Website](https://img.shields.io/badge/Website-OrbitScraper-2563eb)](https://orbitscraper.com)
[![SERP API](https://img.shields.io/badge/SERP%20API-Documentation-111827)](https://orbitscraper.com/docs/search)
[![MCP Server](https://img.shields.io/badge/MCP-Server-111827)](https://orbitscraper.com/docs/mcp)
[![Free Trial](https://img.shields.io/badge/Free%20Trial-200%20Credits-16a34a)](https://orbitscraper.com/pricing)
[![GitHub Stars](https://img.shields.io/github/stars/orbitscraper/OrbitScraper?style=social)](https://github.com/orbitscraper/OrbitScraper/stargazers)

[Get Started](https://orbitscraper.com) · [API Documentation](https://orbitscraper.com/docs/search) · [MCP Documentation](https://orbitscraper.com/docs/mcp) · [Pricing](https://orbitscraper.com/pricing)

## What is OrbitScraper?

Search data should be easy to work with. OrbitScraper helps developers, businesses, and AI builders retrieve live search results for applications, research, SEO, and automation.

Choose the integration that fits your workflow:

| Product | Description | Best for |
| --- | --- | --- |
| **SERP API** | Access structured search engine results through a REST API. | Developers, SaaS products, SEO tools, and data pipelines |
| **MCP Server** | Connect live search capabilities to compatible AI applications using the Model Context Protocol. | AI assistants, coding agents, and research workflows |

## Key Features

- **Live search results:** Retrieve Google search results on demand.
- **Standard and Advanced search:** Choose a search mode based on your data requirements.
- **JSON and Markdown:** Work with structured JSON or request Markdown for AI and LLM applications.
- **Localized search:** Configure country, language, geographic location, device, and result page.
- **REST API and MCP integration:** Build search-powered applications or connect compatible AI clients.
- **Flexible execution:** Request results directly or run asynchronous search jobs.
- **Transparent usage:** View your credit balance, search activity, and usage in your dashboard.
- **Flexible pricing:** Start free, choose a subscription, or purchase non-expiring top-up credits.

## Supported Search Engines

| Search engine | Availability |
| --- | --- |
| Google | Available — Standard and Advanced |
| Bing | Coming soon |
| DuckDuckGo | Coming soon |

See the [SERP API documentation](https://orbitscraper.com/docs/search) for current engine availability and supported search features.

## What Can You Build?

| Use case | Examples |
| --- | --- |
| AI agents and RAG | Live search tools, source discovery, research assistants |
| SEO and keyword research | Rank tracking, SERP analysis, keyword monitoring |
| Market research | Industry research, company discovery, competitive analysis |
| Lead generation | Prospect discovery and company research |
| E-commerce intelligence | Product discovery and competitor visibility monitoring |
| SaaS and automation | Search-powered features, scheduled research, data workflows |

## Get Started with the SERP API

1. [Create your OrbitScraper account](https://orbitscraper.com).
2. Generate an API key from your dashboard.
3. Send a search request using the examples below.

**API base URL:** `https://api.orbitscraper.com`

### cURL

```bash
export ORBITSCRAPER_API_KEY="YOUR_API_KEY"

curl -X POST "https://api.orbitscraper.com/v1/search" \
  -H "x-api-key: $ORBITSCRAPER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "q": "best hotel management software",
    "engine": "google",
    "search_mode": "standard",
    "gl": "us",
    "hl": "en"
  }'
```

### JavaScript / Node.js

```javascript
const response = await fetch("https://api.orbitscraper.com/v1/search", {
  method: "POST",
  headers: {
    "x-api-key": process.env.ORBITSCRAPER_API_KEY,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    q: "best hotel management software",
    engine: "google",
    search_mode: "standard",
    gl: "us",
    hl: "en",
  }),
});

const data = await response.json();
if (!response.ok) throw new Error(JSON.stringify(data));

console.log(data);
```

### Python

```bash
pip install requests
```

```python
import os
import requests

response = requests.post(
    "https://api.orbitscraper.com/v1/search",
    headers={"x-api-key": os.environ["ORBITSCRAPER_API_KEY"]},
    json={
        "q": "best hotel management software",
        "engine": "google",
        "search_mode": "standard",
        "gl": "us",
        "hl": "en",
    },
    timeout=45,
)
response.raise_for_status()
print(response.json())
```

Set your API key as an environment variable before running the examples. Never commit your API key to GitHub or expose it in browser-side code.

If a search returns HTTP `202 Accepted`, use the returned job ID to check its status. See the [API reference](https://orbitscraper.com/docs/search) for job polling, asynchronous requests, search parameters, and error handling.

## Search Results in JSON and Markdown

OrbitScraper provides structured search data that can be integrated directly into your application.

Depending on the search query and mode, available results may include organic results, featured snippets, related searches, People Also Ask, local results, knowledge panels, and AI Overviews.

An abbreviated, illustrative JSON result:

```json
{
  "organic_results": [
    {
      "position": 1,
      "title": "Hotel management software guide",
      "link": "https://example.com/hotel-software",
      "snippet": "An overview of hotel management software."
    }
  ]
}
```

The example is fictional and shows only the organic results portion, not the complete response. Actual results and available fields depend on the query and search mode.

For AI workflows, set `include_raw_markdown` to `true` in your search request to include a Markdown representation of the search data.

[Explore the full SERP API reference](https://orbitscraper.com/docs/search)

## OrbitScraper MCP Server

Bring live search data into your AI workflows with the OrbitScraper Model Context Protocol (MCP) Server. Connect compatible AI clients to perform searches, discover sources, and retrieve structured search results using natural language.

### Compatible AI Clients

OrbitScraper provides integration documentation for ChatGPT, Claude, Cursor, VS Code, and other compatible MCP clients. Availability depends on each client's remote MCP support and account requirements.

**Remote MCP endpoint:**

```text
https://mcp.orbitscraper.com/mcp
```

### Quick Start — Cursor

Add the following configuration to `.cursor/mcp.json` and complete the sign-in when prompted:

```json
{
  "mcpServers": {
    "orbitscraper": {
      "url": "https://mcp.orbitscraper.com/mcp"
    }
  }
}
```

For other clients, follow the [MCP setup documentation](https://orbitscraper.com/docs/mcp).

### Available MCP Tools

| Tool | Description |
| --- | --- |
| `search_web` | Perform a live web search. |
| `get_supported_engines` | Discover supported search engines and capabilities. |
| `get_credit_balance` | Check your available credits and plan limits. |
| `get_search_status` | Check the status or retrieve the result of an existing search. |

### Example Prompt

After connecting OrbitScraper, try asking your AI assistant:

> Use OrbitScraper to search Google for hotel management software companies in the United States. Return five relevant companies with their website links and a short description based on the search results.

[Connect OrbitScraper MCP](https://orbitscraper.com/docs/mcp) · [MCP Tools Reference](https://orbitscraper.com/docs/mcp/tools)

## Transparent Credit-Based Pricing

Start with **200 free trial credits** as a first-time user. Choose a monthly or yearly subscription as your needs grow, or purchase additional top-up credits.

| Search mode | Credits per successful result page |
| --- | ---: |
| Google Standard | 1 |
| Google Advanced | 2 |

You can use your OrbitScraper account credits for both SERP API and MCP searches. Failed searches are not charged; successfully completed searches with empty results are still billable.

Purchased top-up credits do not expire. Subscription credits and usage limits follow the terms of your selected plan.

[View Pricing and Top-Up Packages](https://orbitscraper.com/pricing)

## Why We Built OrbitScraper

Developers often spend more time maintaining search scraping infrastructure than building the features that actually need search data.

We built OrbitScraper to simplify that experience: a straightforward way to access search data, transparent credit-based pricing, and integration options for both traditional applications and AI-native products.

Our goal is to help you spend more time building your product and less time maintaining search infrastructure.

## Frequently Asked Questions

**What is the difference between a SERP API and MCP?**  
The SERP API is designed for programmatic integration into applications and scripts. MCP lets compatible AI clients access OrbitScraper's search tools directly.

**Do I need to manage proxies or browsers?**  
No. OrbitScraper provides managed search data access so you can focus on your application.

**Can I use OrbitScraper with my AI agent?**  
Yes. You can integrate the REST API into your agent or use the MCP Server with compatible clients.

**Does OrbitScraper return raw HTML?**  
The documented live search offering returns structured JSON and optional Markdown, rather than original search engine HTML.

**Is there a free trial?**  
Yes. First-time users can start with 200 free trial credits.

**Do I need a separate subscription for MCP?**  
No. You can use your existing OrbitScraper account credits, subject to your plan's usage limits.

## Documentation and Support

| Resource | Link |
| --- | --- |
| Website | [orbitscraper.com](https://orbitscraper.com) |
| SERP API | [API documentation](https://orbitscraper.com/docs/search) |
| MCP Server | [MCP documentation](https://orbitscraper.com/docs/mcp) |
| Pricing | [Plans and top-ups](https://orbitscraper.com/pricing) |
| Support | [Contact us](https://orbitscraper.com/contact) |
| GitHub | [OrbitScraper](https://github.com/orbitscraper/OrbitScraper) |

## Support OrbitScraper

If OrbitScraper is useful to your project, consider [starring this repository](https://github.com/orbitscraper/OrbitScraper). We welcome product feedback and suggestions through our [contact page](https://orbitscraper.com/contact).

## License

This repository is distributed under the OrbitScraper Proprietary License. See [LICENSE](./LICENSE) for applicable terms. Use of the hosted service is subject to its applicable terms.

---

**Build with search data. Leave the search infrastructure to OrbitScraper.**

[Start Free](https://orbitscraper.com) · [Read the Docs](https://orbitscraper.com/docs/search) · [Connect MCP](https://orbitscraper.com/docs/mcp)
