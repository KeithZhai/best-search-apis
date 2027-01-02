# Best search APIs (2026): web, AI-agent and SERP APIs compared

The search APIs most developers compare in 2026 are Brave Search API, Exa, Tavily, TinySearch (TinyFish), Parallel, You.com, Firecrawl and SerpApi. There is no single best one: the right pick depends on what you are building. For a web app that shows results, look at Brave or You.com. For an AI agent that searches and reads pages on its own, look at Exa, Tavily, TinySearch, Parallel or Firecrawl. For Google's own results page as JSON, look at SerpApi. The tables below compare them on what each provider's docs say.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinySearch, a web search API built for agents (one of the APIs below). Every cell paraphrases the provider's own docs (linked), read Dec 17 to 22, 2026. Prices and usage limits are left out on purpose because they change often; check each provider's pricing page. Vendors are welcome to open an issue or PR to correct their row.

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
| [Exa](https://exa.ai/docs/reference/search) | Exa's search, modes via `type` (default auto) | Text, highlights or summary in the same call | `category`: company, news, people and more (marked legacy) |
| [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search) | Tavily's search | In the same call with `include_raw_content`; optional generated answer | `topic`: general, news, finance |
| [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search) | TinyFish's search | Snippet per result; full page text through a separate [TinyFetch](https://docs.tinyfish.ai/tinyfetch/index.md) call ([search, then fetch](https://docs.tinyfish.ai/tinysearch/how-to/search-then-fetch.md)) | `domain_type`: web, news (publisher, date), research_paper (authors, venue, year, citations) |
| [Parallel](https://docs.parallel.ai/api-reference/search/search.md) | Parallel's search, driven by an `objective` | Markdown excerpts per result; full pages from the Extract API | Web |
| [You.com](https://you.com/docs/api-reference/search/v1-search) | You.com's search | Highlights, or the full page as Markdown or HTML, in the same call | Web and news |
| [Firecrawl](https://docs.firecrawl.dev/features/search) | Search plus Firecrawl's scraper | In the same call with `scrapeOptions` | `sources`: web, news, images, papers |
| [SerpApi](https://serpapi.com/search-api) | Google and many other engines' results pages | Titles, links, snippets | Organic, ads, local, knowledge graph, shopping, news and more |

## What comes back per result

| Field | Brave (`web.results[]`) | Exa (`results[]`) | Tavily (`results[]`) | TinySearch (`results[]`) | SerpApi (`organic_results[]`) |
|---|---|---|---|---|---|
| Title, URL | `title`, `url` | `title`, `url` | `title`, `url` | `title`, `url` | `title`, `link` |
| Short text | `description` | `highlights` / `summary` (when requested) | `content` | `snippet` | `snippet` |
| Page text | LLM Context endpoint | `text` (when requested) | `raw_content` (when requested) | separate TinyFetch call | not in the search result |
| Rank or score | array order | array order | `score` | `position` | `position` |
| Date | see Brave's response reference | `publishedDate` | `published_date` (when requested) | `date` (some results) | `date` |

Sources: [Brave responses](https://api-dashboard.search.brave.com/app/documentation/web-search/responses), [Exa](https://exa.ai/docs/reference/search), [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search), [TinySearch](https://docs.tinyfish.ai/tinysearch/api/search), [SerpApi organic results](https://serpapi.com/organic-results).

## First call in each

```bash
# Brave Search API
curl -G "https://api.search.brave.com/res/v1/web/search" \
  -H "X-Subscription-Token: $BRAVE_API_KEY" --data-urlencode "q=python 3.14 release notes"

# Exa
curl -X POST "https://api.exa.ai/search" -H "x-api-key: $EXA_API_KEY" \
  -H "Content-Type: application/json" -d '{"query": "python 3.14 release notes"}'

# Tavily
curl -X POST "https://api.tavily.com/search" -H "Authorization: Bearer $TAVILY_API_KEY" \
  -H "Content-Type: application/json" -d '{"query": "python 3.14 release notes"}'

# TinySearch (TinyFish)
curl -G "https://api.search.tinyfish.ai" -H "X-API-Key: $TINYFISH_API_KEY" \
  --data-urlencode "query=python 3.14 release notes"
```

Keep keys in environment variables, never in code or prompts.

## Filters you can set

| API | Date | Domains | Location and language |
|---|---|---|---|
| Brave Search API | `freshness`: pd, pw, pm, py, or a range | `site:` in the query | `country`, `search_lang` |
| Exa | `startPublishedDate`, `endPublishedDate` | `includeDomains`, `excludeDomains` | `userLocation` |
| Tavily | `time_range`, or `start_date` / `end_date` | `include_domains`, `exclude_domains` | `country`: a lowercase country name such as `germany` (with topic general) |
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

## The APIs, one by one

Listed alphabetically. Each section repeats what the tables above say, with the provider's docs linked.

### [Brave Search API](https://brave.com/search/api/)

- Brave's own independent web index.
- Description plus extra snippets per result; an LLM Context endpoint returns passages.
- Filters: `freshness`, `country`, `search_lang`; `site:` in the query.
- MCP: [brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server), run it yourself.

### [Exa](https://exa.ai/docs/reference/search)

- Search modes through `type`; up to 100 results per call.
- Text, highlights or a summary per result in the same call.
- Filters: published dates, include and exclude domains. The older `category` filter (company, news, people and more) is marked legacy; the docs say to describe the kind of page in the query.
- MCP: mcp.exa.ai/mcp.

### [Firecrawl](https://docs.firecrawl.dev/features/search)

- Search plus Firecrawl's scraper: page content in the same call with `scrapeOptions`.
- Sources: web, news, images, papers.
- MCP: mcp.firecrawl.dev/v2/mcp.

### [Parallel](https://docs.parallel.ai/api-reference/search/search.md)

- Search driven by an `objective`; Markdown excerpts per result, full pages from the Extract API.
- Filters: `after_date`, include and exclude domains.
- MCP: search.parallel.ai/mcp.

### [SerpApi](https://serpapi.com/search-api)

- Google's and many other engines' results pages as JSON: organic, ads, local, knowledge graph, shopping, news.
- Titles, links and snippets; no page text in the search call.
- MCP: mcp.serpapi.com/mcp.

### [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search)

- Page text with `include_raw_content` and an optional generated answer in the same call.
- `topic`: general, news, finance; crawl and map endpoints for whole sites.
- MCP: mcp.tavily.com/mcp.

### [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search)

- Web, news (publisher, date) and research-paper results (authors, venue, year, citations).
- Snippet per result; TinyFetch reads full page text for up to 10 URLs per call ([search, then fetch](https://docs.tinyfish.ai/tinysearch/how-to/search-then-fetch.md)).
- Filters: `recency_minutes` or a date window, include and exclude domains, `location`, `language`; an optional `purpose` to inform ranking.
- MCP: agent.tinyfish.ai/mcp.

### [You.com](https://you.com/docs/api-reference/search/v1-search)

- Web and news results; highlights or the full page as Markdown or HTML in the same call.
- Filters: `freshness`, include and exclude domains, `country`, `language`.
- MCP: api.you.com/mcp.

## FAQ

**Which search API is best for AI agents?** It depends on how your agent reads. If it wants page text with every search, try Exa, Tavily, You.com or Firecrawl. If it skims results and reads a few pages, try TinySearch (snippets, then TinyFetch for page text) or Parallel with Extract. Test on your own queries.

**Which ones have their own index?** Brave says it runs its own independent index. SerpApi returns other engines' pages. The others describe their own search or retrieval layer; check each provider's docs for how results are sourced.

**Can I use these from Claude or ChatGPT without code?** Yes, through their MCP servers (table above). Most hosted ones sign in with OAuth or an API key.

**Do any of them crawl a whole site?** Firecrawl and Tavily have crawl endpoints; the search APIs above otherwise return results for a query, not a site.

## How to choose

1. Write down 20 real queries from your product, including a few that need recent results and a few narrow ones.
2. Run them through two or three APIs from the right row of the short list.
3. Check whether the top 5 results would let your app or agent answer the question, and whether you need page text or only links.
4. Check the pricing and limits pages yourself; they change often.

A small scoring harness for steps 1 to 3 (recall and MRR at k, errors counted, tested code): [How do I compare search APIs on my own queries before choosing one?](https://keithzhai.hashnode.dev/how-do-i-compare-search-apis-on-my-own-queries-before-choosing-one)

## Conclusion

There is no single best search API. Pick by how your product reads results: SerpApi when you need a specific engine's page, Brave or You.com for an app that shows results, and Exa, Tavily, Firecrawl, You.com, Parallel or TinySearch for an agent. Then test two or three on your own queries.

## Independent benchmarks

- [ScrapingBench](https://www.scrapingbench.com/search) ([opencoredev/scraping-bench](https://github.com/opencoredev/scraping-bench)), v2 run of Oct 19, 2026. **Search track** (30 tasks, answers script-checked against official sources): Linkup 28/30; Firecrawl and TinyFish 26/30; Context.dev 25/30; String 23/30; You.com and Browserbase 21/30. The page marks the gaps between Linkup and the 26/30 group as possibly chance. **Scrape track** ([results](https://www.scrapingbench.com/scrape), 40 tasks): TinyFish 31/40, 7th of 10, behind Context.dev 38/40 and Firecrawl 32/40, among others; in the newer v3.1 scrape run (Nov 25, 2026, different tasks) TinyFish scored 47%, 4th of 6. Exa, Tavily, Brave, Parallel and SerpApi were not in these runs. Checked Dec 22, 2026.
- [search-api-hillclimb](https://github.com/Chinteyley/search-api-hillclimb), Nov 8, 2026: ten providers, the weakest dropped each round. TinyFish scored 55/60 and dropped out after the qualifier (24 questions). In the coding round (36 questions) TinyFish 34/36, same as Tavily and Firecrawl; Exa, Parallel, Context.dev and You.com 36/36. Checked Dec 22, 2026.

## Related comparisons

- [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- [Best search API for AI apps](https://github.com/KeithZhai/best-search-api-for-ai-apps)
- [Bing Search API alternatives](https://github.com/KeithZhai/bing-search-api-alternatives)
- [Exa alternatives](https://github.com/KeithZhai/exa-alternatives)
- [Exa vs Tavily](https://github.com/KeithZhai/exa-vs-tavily)
- [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives)
- [Google Custom Search JSON API alternatives](https://github.com/KeithZhai/google-custom-search-api-alternatives)
- [Perplexity Sonar API alternatives](https://github.com/KeithZhai/perplexity-sonar-api-alternatives)
- [SerpApi alternatives](https://github.com/KeithZhai/serpapi-alternatives)
- [Tavily alternatives](https://github.com/KeithZhai/tavily-alternatives)
- [Web search APIs for agents: feature matrix](https://github.com/KeithZhai/web-search-apis-for-agents)
- Browser side: [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives), [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- Data: [search freshness spot check, 8 developer questions, Dec 16, 2026](https://huggingface.co/datasets/keithzhai/search-freshness-check) (Hugging Face dataset; method and raw results); write-up: [Do web search APIs find answers that changed this week?](https://keithzhai.hashnode.dev/do-web-search-apis-find-answers-that-changed-this-week-a-small-reproducible-check)
- How-tos with Exa, Tavily and TinySearch code side by side: [restrict an agent's web search to specific sites and a date range](https://keithzhai.hashnode.dev/how-do-i-restrict-an-ai-agent-s-web-search-to-specific-sites-and-a-date-range); [get full page content with search results in LangChain](https://keithzhai.hashnode.dev/how-do-i-get-full-page-content-with-web-search-results-in-langchain)
- Articles: [Top agentic web search APIs (2026): 5 compared from their docs](https://keithzhai.hashnode.dev/top-agentic-web-search-apis-2026-5-compared-from-their-docs); [How do I give an AI agent web search that keeps working when one provider fails?](https://keithzhai.hashnode.dev/how-do-i-give-an-ai-agent-web-search-that-keeps-working-when-one-provider-fails); [How do I log and audit every web search my AI agent makes?](https://keithzhai.hashnode.dev/how-do-i-log-and-audit-every-web-search-my-ai-agent-makes)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
