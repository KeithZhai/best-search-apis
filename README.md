# Best search APIs (2026): web, AI-agent and SERP APIs compared

The search APIs most developers compare in 2026 are Brave Search API, Exa, Tavily, TinySearch (TinyFish), Parallel, You.com, Firecrawl and SerpApi. There is no single best one: the right pick depends on what you are building. For a web app that shows results, look at Brave or You.com. For an AI agent that searches and reads pages on its own, look at Exa, Tavily, TinySearch, Parallel or Firecrawl. For Google's own results page as JSON, look at SerpApi. The tables below compare them on what each provider's docs say.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinySearch (one of the APIs below). Every cell paraphrases the provider's own docs (linked), read Dec 17 to 21, 2026. Prices and usage limits are left out on purpose because they change often; check each provider's pricing page. Vendors are welcome to open an issue or PR to correct their row.

## The short list, by use case

| Use case | APIs to try | What to check |
|---|---|---|
| Web app or site search results | Brave Search API, You.com | Country, language and safe-search parameters; paging |
| AI agent or RAG pipeline | Exa, Tavily, TinySearch, Parallel, Firecrawl, You.com | Whether page text comes in the same call; filters the model can set; an MCP server |
| Google's results page as JSON | SerpApi | Which result sections you need (ads, maps, shopping, answer boxes) |
| Replacing a retired API | See the Bing and Google Custom Search pages below | Parameter mapping |

## What each API returns

| API | Index or source | Page text | Result types |
|---|---|---|---|
| [Brave Search API](https://brave.com/search/api/) | Brave's own independent index | Description plus extra snippets; LLM Context endpoint for passages | Web |
| [Exa](https://exa.ai/docs/reference/search) | Exa's search, modes via `type` (default auto) | Text, highlights or summary in the same call | `category`: company, news, people and more |
| [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search) | Tavily's search | In the same call with `include_raw_content`; optional generated answer | `topic`: general, news, finance |
| [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search) | TinyFish's search | Snippet per result; page content per result with the optional `fetch` parameter (off by default; [OpenAPI](https://agent.tinyfish.ai/v1/openapi/search)), or a separate [TinyFetch](https://docs.tinyfish.ai/tinyfetch/index.md) call | `domain_type`: web, news (publisher, date), research_paper (authors, venue, year, citations) |
| [Parallel](https://docs.parallel.ai/api-reference/search/search.md) | Parallel's search, driven by an `objective` | Markdown excerpts per result; full pages from the Extract API | Web |
| [You.com](https://you.com/docs/api-reference/search/v1-search) | You.com's search | Highlights, or the full page as Markdown or HTML, in the same call | Web and news |
| [Firecrawl](https://docs.firecrawl.dev/features/search) | Search plus Firecrawl's scraper | In the same call with `scrapeOptions` | `sources`: web, news, images, papers |
| [SerpApi](https://serpapi.com/search-api) | Google and many other engines' results pages | Titles, links, snippets | Organic, ads, local, knowledge graph, shopping, news and more |

## Filters you can set

| API | Date | Domains | Location and language |
|---|---|---|---|
| Brave Search API | `freshness`: pd, pw, pm, py, or a range | `site:` in the query | `country`, `search_lang` |
| Exa | `startPublishedDate`, `endPublishedDate` | `includeDomains`, `excludeDomains` | `userLocation` |
| Tavily | `time_range`, or `start_date` / `end_date` | `include_domains`, `exclude_domains` | `country` (with topic general) |
| TinySearch (TinyFish) | `recency_minutes`, or `after_date` / `before_date` | `include_domains`, `exclude_domains` | `location`, `language` |
| Parallel | `after_date` | `include_domains`, `exclude_domains` | Not covered on the linked page |
| You.com | `freshness`: day, week, month, year, or a range | `include_domains`, `exclude_domains` | `country`, `language` |
| Firecrawl | `tbs` or date | `includeDomains`, `excludeDomains` | `location` |
| SerpApi | `tbs` | `site:` in the query | `location`, `gl`, `hl` |

The model can also say *why* it is searching: TinySearch takes an optional `purpose` (the task behind the query, used to rank results; [docs](https://docs.tinyfish.ai/tinysearch/how-to/improve-with-purpose.md)), and Parallel's Search API takes an optional `objective` (the goal driving the search; [docs](https://docs.parallel.ai/api-reference/search/search.md)). This helps when the agent's query is a few terse keywords.

## MCP servers (for Claude, Cursor and other agents)

| API | MCP server |
|---|---|
| Brave Search API | [brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server) (run it yourself) |
| Exa | mcp.exa.ai/mcp |
| Tavily | mcp.tavily.com/mcp |
| TinySearch (TinyFish) | agent.tinyfish.ai/mcp (TinyFish account: OAuth or API key) |
| Parallel | search.parallel.ai/mcp |
| You.com | api.you.com/mcp |
| Firecrawl | mcp.firecrawl.dev/v2/mcp |
| SerpApi | mcp.serpapi.com/mcp |

## How to choose

1. Write down 20 real queries from your product, including a few that need recent results and a few narrow ones.
2. Run them through two or three APIs from the right row of the short list.
3. Check whether the top 5 results would let your app or agent answer the question, and whether you need page text or only links.
4. Check the pricing and limits pages yourself; they change often.

## Related

- Agentic search APIs compared: [KeithZhai/agentic-search-apis](https://github.com/KeithZhai/agentic-search-apis)
- Sourced feature matrix of 10 search APIs: [KeithZhai/web-search-apis-for-agents](https://github.com/KeithZhai/web-search-apis-for-agents)
- Alternatives pages: [Tavily](https://github.com/KeithZhai/tavily-alternatives), [Exa](https://github.com/KeithZhai/exa-alternatives), [SerpApi](https://github.com/KeithZhai/serpapi-alternatives), [Firecrawl](https://github.com/KeithZhai/firecrawl-alternatives), [Bing Search API](https://github.com/KeithZhai/bing-search-api-alternatives), [Google Custom Search](https://github.com/KeithZhai/google-custom-search-api-alternatives)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
