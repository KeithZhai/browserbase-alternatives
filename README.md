# Browserbase alternatives: cloud browsers for AI agents compared (2026)

Cloud browsers give an AI agent a real Chromium it can drive over the Chrome DevTools Protocol (CDP), without running browsers yourself. The main options today are Browserbase, Steel, Hyperbrowser, Kernel, Browserless, Anchor Browser, Browser Use Cloud and TinyFish (TinyBrowser and TinyAgent). They differ in three ways that matter for agents: how you keep a login between runs, whether there is a natural-language agent on top of the raw browser, and how an assistant connects (SDK, CDP or MCP).

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinyBrowser and TinyAgent (one of the rows below). Every cell paraphrases the provider's own docs (linked), read Dec 21, 2026. Prices, usage limits, speed and success-rate claims are left out on purpose; check each provider's own pages. Vendors are welcome to open an issue or PR to correct their row.

## Contents

- [The list, by what each is for](#the-list-by-what-each-is-for)
- [Keeping a login between runs](#keeping-a-login-between-runs)
- [How an agent connects](#how-an-agent-connects)
- [Browser Use vs Browserbase vs Steel](#browser-use-vs-browserbase-vs-steel)
- [Which one should you pick?](#which-one-should-you-pick)

## The list, by what each is for

| Provider | What you get | Agent layer on top |
|---|---|---|
| [Browserbase](https://docs.browserbase.com/platform/browser/core-features/contexts.md) | Hosted browser sessions you drive with Playwright over CDP | Stagehand, an open-source AI browser automation framework |
| [Steel](https://steel.dev/llms.txt) | Hosted browser sessions with a CDP WebSocket URL; Playwright and Puppeteer | None built in; bring your own framework |
| [Hyperbrowser](https://www.hyperbrowser.ai/docs/sessions/profiles) | Hosted browser sessions; Playwright connects over CDP (`wsEndpoint`) | Not covered on the linked page |
| [Kernel](https://www.kernel.sh/docs/browsers/profiles) | Hosted browsers created from an SDK, API, CLI or MCP server | Not covered on the linked page |
| [Browserless](https://docs.browserless.io/baas/session-management/persisting-state) | Hosted or self-hosted browsers; Puppeteer, Playwright and other CDP libraries | A "Browser Agent MCP" section in the docs |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Browser sessions via a Sessions API with CDP access | Natural-language web tasks |
| [Browser Use Cloud](https://docs.browser-use.com/llms.txt) | Browser sessions with a `cdpUrl` | Hosted Agent API; the open-source Browser Use Python library |
| [TinyFish](https://docs.tinyfish.ai/tinybrowser/index.md) | TinyBrowser: a remote browser session with a `cdp_url` for Playwright or Puppeteer | [TinyAgent](https://docs.tinyfish.ai/tinyagent/index.md): a natural-language goal run on a real site, with [structured JSON output](https://docs.tinyfish.ai/tinyagent/how-to/structured-output.md) |

## Keeping a login between runs

Agents that work inside accounts need the session to survive between runs. Every provider below saves browser state; a few also hold credentials so the agent can sign in again on its own.

| Provider | Saved browser state | Stored credentials |
|---|---|---|
| [Browserbase](https://docs.browserbase.com/platform/browser/core-features/contexts.md) | Contexts: cookies, localStorage and IndexedDB, saved with `persist: true` | Not covered on the linked page |
| [Steel](https://steel.dev/llms.txt) | Profiles and session context | Stored credentials |
| [Hyperbrowser](https://www.hyperbrowser.ai/docs/sessions/profiles) | Profiles: the user data directory, saved with `persistChanges: true` (read-only by default) | Not covered on the linked page |
| [Kernel](https://www.kernel.sh/docs/browsers/profiles) | Profiles: cookies, site data, open tabs and preferences, saved with `save_changes` | Not covered on the linked page |
| [Browserless](https://docs.browserless.io/baas/session-management/persisting-state) | Sessions with a `ttl`: cookies, localStorage and cache in an isolated `userDataDir` | Not covered on the linked page |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Browser profiles: cookies, local storage and cache | Managed authentication: identities that re-authenticate automatically |
| [Browser Use Cloud](https://docs.browser-use.com/llms.txt) | Profiles for login reuse | Not covered on the linked page |
| [TinyFish](https://docs.tinyfish.ai/tinyagent/api/profiles/tinyprofile.md) | TinyProfiles: log in once in a setup session, save, then run with `use_profile: true` | [TinyVault](https://docs.tinyfish.ai/tinyagent/api/vault.md): credentials from a connected password manager |

## How an agent connects

| Provider | MCP server | Open source / self-host |
|---|---|---|
| [Browserbase](https://browserbase.com/use-case/browser-mcp) | Browserbase MCP server, hosted or local | Stagehand is open source |
| [Steel](https://steel.dev/llms.txt) | Hosted at mcp.steel.dev | [steel-browser](https://github.com/steel-dev/steel-browser), runs in Docker |
| [Hyperbrowser](https://hub.docker.com/mcp/server/hyperbrowser) | Listed in Docker's MCP catalog | Not covered on the linked pages |
| [Kernel](https://onkernel.com/docs/reference/mcp-server) | Kernel MCP server | Browser image, VM runtime and SDKs on GitHub ([kernel docs](https://www.kernel.sh/docs)) |
| [Browserless](https://docs.browserless.io/baas/session-management/persisting-state) | Browser Agent MCP section in the docs | Self-hosted option and a GitHub repo |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Hosted at api.anchorbrowser.io/v1/mcp | Not covered on the linked page |
| [Browser Use Cloud](https://docs.browser-use.com/llms.txt) | Hosted MCP server | Browser Use Python library is open source |
| [TinyFish](https://docs.tinyfish.ai/mcp-integration/index.md) | agent.tinyfish.ai/mcp (OAuth in most clients), with search, page reading and browser automation tools | No |

## Browser Use vs Browserbase vs Steel

- **Browser Use** starts from the agent: an open-source Python library plus a hosted Agent API, with browsers you can also drive over CDP.
- **Browserbase** starts from the browser: hosted sessions with Contexts for saved logins, and Stagehand when you want AI steps in your script.
- **Steel** starts from the browser too, and publishes its browser server as open source (steel-browser, runs in Docker) if you want to self-host.

## Which one should you pick?

- You already write Playwright or Puppeteer and want hosted browsers: any row works; compare how each saves logins (table 2) and whether you need to self-host (Steel, Browserless).
- You want the agent to describe the goal, not the clicks: an agent layer (Browser Use, Anchor's tasks, Stagehand on Browserbase, or TinyAgent).
- The agent must sign in to real accounts on its own: look for stored credentials (Anchor managed authentication, Steel credentials, TinyFish TinyVault), not only saved cookies.
- Your agent lives in Claude, ChatGPT or Cursor: check the MCP column.

Then run your own 10 to 20 real tasks on two candidates; sites behave differently.

## Example: a TinyBrowser session driven by Playwright

```python
from tinyfish import TinyFish                 # pip install tinyfish playwright; key in TINYFISH_API_KEY
from playwright.sync_api import sync_playwright

session = TinyFish().browser.sessions.create(url="https://www.tinyfish.ai")
with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(session.cdp_url)
    page = browser.contexts[0].pages[0]
    print(page.title())
```

## Related comparisons

- [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- [Authenticated scraping for financial monitoring](https://github.com/KeithZhai/authenticated-web-scraping-financial-monitoring)
- [Best browser agent for autonomous web tasks](https://github.com/KeithZhai/best-browser-agent-for-autonomous-web-tasks)
- [Browser as a service platforms](https://github.com/KeithZhai/browser-as-a-service-platforms)
- [MCP servers for browser automation](https://github.com/KeithZhai/browser-automation-mcp-servers)
- [Evaluating browser agents for enterprise work](https://github.com/KeithZhai/enterprise-browser-agent-accuracy)
- [Extracting data from JavaScript-heavy sites](https://github.com/KeithZhai/javascript-heavy-website-data-extraction)
- [Managed browsers for authenticated sessions](https://github.com/KeithZhai/managed-browser-authenticated-sessions)
- [Top headless browser APIs](https://github.com/KeithZhai/top-headless-browser-apis)
- Search side: [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives), [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- Article: [Which AI agent APIs can log into sites and submit forms?](https://keithzhai.hashnode.dev/which-ai-agent-apis-can-log-into-sites-and-submit-forms)
- Article: [Computer use agents vs browser automation APIs for logins and multi-step forms](https://keithzhai.hashnode.dev/computer-use-agents-vs-browser-automation-apis-for-logging-in-and-completing-multi-step-forms)
- Article: [Which AI web automation platforms return structured JSON from multi-step workflows?](https://keithzhai.hashnode.dev/which-ai-web-automation-platforms-return-structured-json-from-multi-step-workflows)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
