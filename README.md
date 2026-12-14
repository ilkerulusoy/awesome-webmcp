# Awesome WebMCP [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for **WebMCP** â€” the W3C browser-native standard that lets websites expose structured tools directly to AI agents via `navigator.modelContext`.

WebMCP was launched as a W3C Draft Community Group Report on **February 10, 2026** and shipped as an early preview in **Chrome 146 Canary** behind the `chrome://flags/#enable-webmcp-testing` flag.

---

## Contents

- [Official Resources](#official-resources)
- [Specification & Explainers](#specification--explainers)
- [SDKs & Libraries](#sdks--libraries)
- [Chrome Extensions & DevTools](#chrome-extensions--devtools)
- [Demos & Examples](#demos--examples)
- [Tutorials & Guides](#tutorials--guides)
- [Videos](#videos)
- [Articles & Blog Posts](#articles--blog-posts)
- [X (Twitter) Threads](#x-twitter-threads)
- [Community Discussions](#community-discussions)
- [Platform Integrations](#platform-integrations)
- [Tools & Utilities](#tools--utilities)

---

## Official Resources

- [WebMCP Early Preview â€“ Chrome for Developers](https://developer.chrome.com/blog/webmcp-epp) â€” Official Chrome blog announcing the early preview in Chrome 146 Canary.
- [When to use WebMCP and MCP â€“ Chrome for Developers](https://developer.chrome.com/blog/webmcp-mcp-usage) â€” Official Chrome blog post explaining when to choose WebMCP (ephemeral browser interactions) versus MCP (persistent server-side needs).
- [W3C WebMCP Spec](https://webmachinelearning.github.io/webmcp/) â€” Official W3C Draft Community Group Report (Web Machine Learning Community Group).
- [webmachinelearning/webmcp](https://github.com/webmachinelearning/webmcp) â€” The official spec repository on GitHub.
- [WebMCP Inspector â€“ Chrome Web Store](https://chromewebstore.google.com/detail/webmcp-inspector/ddmnodehiebeklbngpeeghmcohomfimd) â€” Official Chrome extension to test and inspect WebMCP tools on any page.

## Specification & Explainers

- [WebMCP updates, clarifications, and next steps](https://patrickbrosset.com/articles/2026-02-23-webmcp-updates-clarifications-and-next-steps/) â€” Detailed update by Patrick Brosset (Microsoft Edge team), one of the spec co-authors.
- [WebMCP: Official W3C Standard for AI Agent Browser Interaction](https://webmcp.link/) â€” Community landing page with spec overview.
- [WebMCP in 2026: Which Browsers Support navigator.modelContext?](https://dev.to/ai-agent-economy/webmcp-in-2026-which-browsers-support-navigatormodelcontext-complete-compatibility-status-1oe4) â€” Browser compatibility status overview on DEV Community.
- [WebMCP Browser Status 2026: Chrome 146 Only, Edge Coming, Firefox at 8-12 Weeks](https://ai-agent-economy.hashnode.dev/webmcp-browser-status-2026-chrome-146-only-edge-coming-firefox-at-8-12-weeks) â€” Detailed breakdown of `navigator.modelContext` support per browser with timeline estimates for Edge stable and Firefox.
- [Choose the right AI protocol: WebMCP vs MCP](https://x.com/ChromiumDev/status/2032460022265827793) â€” Chrome for Developers explanation of when to use WebMCP (ephemeral browser) vs MCP (persistent server-side).
- [The Complete Agentic Web Standards Map 2026: WebMCP, MCP, LLMFeed, and Beyond â€“ WellKnownMCP](https://wellknownmcp.org/en/news/2026-02-15-agentic-web-standards-map-2026-complete-guide) â€” Comprehensive map of the three-layer AI protocol stack (MCP for tools, A2A for agents, WebMCP for web access) showing how WebMCP fits into the broader agentic web ecosystem.

## SDKs & Libraries

- [WebMCP-org/npm-packages](https://github.com/WebMCP-org/npm-packages) â€” NPM packages for MCP-B: transport layers, React hooks, and browser tools for the Model Context Protocol.
- [@mcp-b/react-webmcp](https://www.npmjs.com/package/@mcp-b/react-webmcp) â€” React hooks for exposing tools via WebMCP in React apps.
- [@mseep/webmcp](https://www.npmjs.com/package/@mseep/webmcp) â€” Lightweight WebMCP implementation for the browser.
- [MiguelsPizza/WebMCP](https://github.com/MiguelsPizza/WebMCP) â€” Bringing the power of MCP to the web; one of the early polyfill implementations.
- [keak-ai/webmcp-core](https://github.com/keak-ai/webmcp-core) â€” Auto-generate WebMCP tool definitions for any existing website.
- [GoogleChromeLabs/webmcp-tools](https://github.com/GoogleChromeLabs/webmcp-tools) â€” Official Chrome Labs tooling for WebMCP development.
- [MCPCat/webmcp-react](https://github.com/mcpcat/webmcp-react) â€” React hooks for exposing your app's functionality as WebMCP tools; transport-agnostic, SSR-safe, Strict Mode safe, and W3C spec-aligned. Works with Next.js and Remix.
- [hemanth/webmcp-bridge](https://github.com/hemanth/webmcp-bridge) â€” Browser app that turns remote MCP servers into browser-usable tool context, discovering and registering their capabilities via `navigator.modelContext`.
- [hemanth/webmcp-connect](https://github.com/hemanth/webmcp-connect) â€” Connect any MCP server to Chrome's WebMCP API; bridges existing MCP tooling into the browser's native `navigator.modelContext` interface.
- [littleplato/webmcp-cdp-bridge](https://github.com/littleplato/webmcp-cdp-bridge) â€” Local bridge (Bun + TypeScript, MCP over stdio) that exposes `navigator.modelContext` tools registered in a browser tab as MCP tools for Claude Desktop, Claude Code, and Cursor via Chrome DevTools Protocol.

## Chrome Extensions & DevTools

- [WebMCP â€“ Model Context Tool Inspector](https://chromewebstore.google.com/detail/webmcp-model-context-tool/gbpdfapgefenggkahomfgkhfehlcenpd) â€” Inspect, monitor, and execute tools exposed via `navigator.modelContext`; shows full JSON schema and lets you run tools from the DevTools panel.
- [beaufortfrancois/model-context-tool-inspector](https://github.com/beaufortfrancois/model-context-tool-inspector) â€” Source code for the Model Context Tool Inspector Chrome extension.
- [WebMCP-org/chrome-devtools-quickstart](https://github.com/WebMCP-org/chrome-devtools-quickstart) â€” Minimal quickstart demo for using Chrome DevTools MCP with WebMCP tools.
- [Chrome DevTools (MCP) for your AI agent â€“ Chrome for Developers](https://developer.chrome.com/blog/chrome-devtools-mcp) â€” Official blog post introducing the Chrome DevTools MCP server that lets coding agents (Claude, Cursor, Copilot, Gemini) control and inspect a live Chrome instance.
- [ChromeDevTools/chrome-devtools-mcp â€“ GitHub](https://github.com/ChromeDevTools/chrome-devtools-mcp) â€” Official Chrome DevTools MCP server that gives AI coding assistants access to network analysis, console logs, performance tracing, and browser automation via Puppeteer.
- [Web MCP: Browser MCP Service â€“ Chrome Web Store](https://chromewebstore.google.com/detail/web-mcp-browser-mcp-servi/acdlpjcmkabbmhpibedepbfdankiagoc) â€” Chrome extension that exposes browser automation capabilities as an MCP server, enabling AI agents to control the browser directly.
- [WebMCP Bridge â€“ Chrome Web Store](https://chromewebstore.google.com/detail/webmcp-bridge/kghhldphcmpiimophipabdhldfipgiio) â€” Chrome extension that bridges `navigator.modelContext` tools to any MCP client (Claude, Cursor, Windsurf) via local WebSocket; includes a plugin marketplace for injecting bridge scripts on sites without native WebMCP.
- [hangwin/mcp-chrome â€“ GitHub](https://github.com/hangwin/mcp-chrome) â€” Chrome extension-based MCP server that exposes browser functionality (automation, content analysis, semantic search) to AI assistants like Claude; community-built complement to the official Chrome DevTools MCP.

## Demos & Examples

- [WebMCP-org/examples](https://github.com/WebMCP-org/examples) â€” Production-ready MCP-B browser-native MCP implementation examples.
- [WebMCP-org/webmcp-sh](https://github.com/WebMCP-org/webmcp-sh) â€” Web-based MCP playground for testing and developing MCP servers and clients in the browser.
- [Halmob Contact Page â€“ Live WebMCP Example](https://halmob.com/contact) â€” Real-world contact form with WebMCP implemented; AI agents on Chrome 146+ can discover and submit it via both declarative and imperative pathways.
- [nearform/web-agents â€“ GitHub](https://github.com/nearform/web-agents) â€” Agents in the browser combining WebMCP and Chrome's Prompt API to demonstrate how a local on-device model can interact with page-level WebMCP tools.

## Tutorials & Guides

- [WebMCP Tutorial: Building Agent-Ready Websites With Chrome's New Standard â€“ DataCamp](https://www.datacamp.com/tutorial/webmcp-tutorial) â€” Practical step-by-step tutorial covering both the declarative (HTML) and imperative (JS) APIs.
- [I Added WebMCP to My Blog 19 Days After It Shipped. Here's the Exact Code. â€“ DEV Community](https://dev.to/chudi_nnorukam/i-added-webmcp-to-my-blog-19-days-after-it-shipped-heres-the-exact-code-4agb) â€” First-person account of a real-world WebMCP integration written 19 days post-launch, using only the W3C spec draft, one npm package, and ninety minutes.
- [How to Make Your Website Agent-Ready With WebMCP â€“ ivanturkovic.com](https://www.ivanturkovic.com/2026/02/23/webmcp-tutorial-make-website-agent-ready/) â€” Beginner-friendly walkthrough for making a website WebMCP-ready.
- [Prepare Your Website For WebMCP: A Step-By-Step Implementation Checklist â€“ Discovered Labs](https://discoveredlabs.com/blog/prepare-your-website-for-webmcp-a-step-by-step-implementation-checklist) â€” Actionable checklist covering tool registration, manifest discovery, capability declaration, and pre-launch testing.
- [How to make your website agent-ready with Google's Web MCP â€“ LogRocket](https://blog.logrocket.com/google-web-mcp/) â€” Practical implementation guide from the LogRocket engineering blog.
- [Test WebMCP Tools with Chrome Model Context Inspector â€“ MCPcat](https://mcpcat.io/guides/test-webmcp-tools-model-context-inspector/) â€” Guide to testing your WebMCP tool definitions using the inspector extension.
- [How to Implement WebMCP: A Step-by-Step Guide with Best Practices for Chrome 146+ â€“ Halmob](https://halmob.com/blog/implementing-webmcp-chrome-146) â€” Practical Next.js walkthrough covering declarative HTML attributes, imperative `navigator.modelContext.registerTool()`, manifest discovery, and common pitfalls.
- [Build Your First WebMCP Application (Step-by-Step Developer Tutorial) â€“ DEV Community](https://dev.to/salamexperts/build-your-first-webmcp-application-step-by-step-developer-tutorial-291o) â€” Hands-on walkthrough registering tools with both declarative and imperative APIs from scratch.
- [WebMCP and WebAI: Exploring native AI tools in Chrome â€“ DEV Community](https://dev.to/kevin-uehara/webmcp-and-webai-exploring-native-ai-tools-in-chrome-4ocf) â€” Side-by-side look at WebMCP and Chrome's built-in AI (Prompt API / WebAI) and how they complement each other.
- [Connect WebMCP Browser Tools to Claude Code â€“ MCPcat](https://mcpcat.io/guides/connect-webmcp-tools-claude-code-bridge-extension/) â€” Step-by-step guide to bridging `navigator.modelContext` tools registered in a live browser tab into Claude Code via the WebMCP Bridge extension.
- [Implementing WebMCP on a Recruitment Website â€“ DEV Community](https://dev.to/richardbaxter/implementing-webmcp-on-a-recruitment-website-19a) â€” Real-world case study wiring up WebMCP tools on an actual recruitment site; useful domain-specific reference beyond e-commerce examples.

## Videos

- [Wes Bos â€“ 15-min WebMCP Explainer (X)](https://x.com/wesbos/status/2023418509330387315) â€” Quick video walkthrough of the proposal: exposing tools via HTML form attributes and JavaScript schemas.
- [//127 â€“ News FÃ©vrier 2026: du WebMCP, des agents spammeurs et du Markdown (YouTube)](https://www.youtube.com/watch?v=Uwq-TIg580Q) â€” French-language podcast episode (Double Slash) covering the WebMCP early preview alongside February 2026 AI news.
- [The Why and How of WebMCP â€“ Alex Nahas (YouTube)](https://www.youtube.com/watch?v=YVWgoXWSvmk) â€” Alex Nahas, the creator of WebMCP, explains the origin story and the design decisions behind the standard.
- [WebMCP: Agents on the Web and in the Browser (YouTube)](https://www.youtube.com/watch?v=6Po39iD6Pfs) â€” Deep-dive session with Alex Nahas covering how WebMCP enables client-side tool exposure without a separate MCP server.
- [NEW Browser API That Makes AI Agents Actually Work â€“ WebMCP (YouTube)](https://www.youtube.com/watch?v=jI2mYU8-PqU) â€” Accessible explainer of the Google/Microsoft-backed proposal and a live demo of the declarative and imperative APIs.

## Articles & Blog Posts

- [WebMCP is available for early preview â€“ VentureBeat](https://venturebeat.com/infrastructure/google-chrome-ships-webmcp-in-early-preview-turning-every-website-into-a) â€” In-depth coverage of Chrome 146 WebMCP early preview.
- [Google previews WebMCP, a new protocol for AI agent interactions â€“ Search Engine Land](https://searchengineland.com/google-releases-preview-of-webmcp-how-ai-agents-interact-with-websites-469024) â€” Search Engine Land's initial launch coverage of the WebMCP early preview program announcement.
- [WebMCP turns any Chrome web page into an MCP server for AI agents â€“ The New Stack](https://thenewstack.io/webmcp-chrome-ai-agents/) â€” Architecture-focused overview.
- [WebMCP explained: How browser agents can call web tools without scraping the DOM â€“ Scalekit](https://www.scalekit.com/blog/webmcp-the-missing-bridge-between-ai-agents-and-the-web) â€” Deep-dive into the protocol design and comparison with DOM scraping.
- [Chrome's WebMCP Early Preview: the end of "AI agents clicking buttons" â€“ DEV Community](https://dev.to/axrisi/chromes-webmcp-early-preview-the-end-of-ai-agents-clicking-buttons-b6e) â€” Developer perspective on why WebMCP matters.
- [Chrome WebMCP: The Complete 2026 Guide to AI Agent Protocol â€“ DEV Community](https://dev.to/czmilo/chrome-webmcp-the-complete-2026-guide-to-ai-agent-protocol-1ae9) â€” Comprehensive guide covering both APIs, use cases, and browser support.
- [WebMCP: Making the Web AI-Agent Ready â€“ DEV Community](https://dev.to/sunny7899/webmcp-making-the-web-ai-agent-ready-5152) â€” Focused on practical integration for existing sites.
- [WebMCP (Web Model Context Protocol): Agents are learning to browse better â€“ Medium](https://abvijaykumar.medium.com/webmcp-web-model-context-protocol-agents-are-learning-to-browse-better-22fcefc981d7) â€” Overview of the standard's benefits over vision-based browsing.
- [Google AI Introduces the WebMCP â€“ MarkTechPost](https://www.marktechpost.com/2026/02/14/google-ai-introduces-the-webmcp-to-enable-direct-and-structured-website-interactions-for-new-ai-agents/) â€” ML-focused coverage of the WebMCP announcement.
- [WebMCP explained: Inside Chrome 146's agent-ready web preview â€“ Search Engine Land](https://searchengineland.com/webmcp-explained-inside-chrome-146s-agent-ready-web-preview-470630) â€” SEO & search perspective on how WebMCP affects discoverability.
- [WebMCP: make your website agent-ready for AI in 2026 â€“ Vydera](https://vydera.com/en/lab/webmcp-site-agent-ready-visibility) â€” Business and visibility angle of adopting WebMCP.
- [WebMCP Is Coming: How AI Agents Will Reshape the Web â€“ ivanturkovic.com](https://www.ivanturkovic.com/2026/02/15/webmcp-is-coming-how-ai-agents-will-reshape-the-web/) â€” Early analysis of WebMCP's broader implications for how AI agents will interact with the web.
- [WebMCP: How Websites Will Expose Tools to AI Agents â€“ Zuplo](https://zuplo.com/blog/what-is-webmcp) â€” API-developer perspective on WebMCP's tool-exposure model and how it compares to traditional REST APIs.
- [WebMCP: Turning web pages into tools for AI agents â€“ Nearform](https://nearform.com/digital-community/webmcp-turning-web-pages-into-tools-for-ai-agents/) â€” Engineering deep-dive into turning frontend web apps into agentic tools with the declarative and imperative APIs.
- [What Is WebMCP? A Practical Guide to the Web Model Context Protocol â€“ Webfuse](https://www.webfuse.com/blog/what-is-webmcp-the-practical-guide-to-the-web-model-context-protocol) â€” Practical guide to understanding and implementing WebMCP on existing sites.
- [Google Chrome Launches WebMCP in Early Preview for AI Agent Interactions â€“ eWeek](https://www.eweek.com/news/google-webmcp-chrome-ai-web-standard-preview/) â€” Enterprise tech coverage of the WebMCP early preview launch.
- [WebMCP: What It Is, Why It Matters, and What to Do Now â€“ Semrush](https://www.semrush.com/blog/webmcp/) â€” SEO and digital-marketing perspective; explains why sites that adopt WebMCP early will have a compounding advantage in agentic search.
- [Chrome Just Dropped Web MCP (and That's Kind of a Big Deal) â€“ DEV Community](https://dev.to/infoxicator/chrome-just-dropped-web-mcp-and-thats-kind-of-a-big-deal-4fa2) â€” Hands-on developer reaction covering the architectural significance of WebMCP vs DOM-scraping approaches.
- [Browser Run: give your agents a browser â€“ Cloudflare Blog](https://blog.cloudflare.com/browser-run-for-ai-agents/) â€” Cloudflare's announcement of Browser Run (formerly Browser Rendering) with native WebMCP support for running AI agents against live Chrome beta instances.
- [WebMCP Is AWESOME: Browser-Native Tools for AI Agents â€“ Medium](https://medium.com/@springmusk/webmcp-is-awesome-browser-native-tools-for-ai-agents-53bf10f2f520) â€” Enthusiast overview of WebMCP's declarative and imperative APIs with practical examples.
- [Google Chrome Releases Early Preview Of WebMCP â€“ Search Engine Roundtable](https://www.seroundtable.com/google-webmcp-40918.html) â€” Search marketing community coverage; includes Dan Petrovic's take that WebMCP is the biggest shift in technical SEO since structured data.
- [Chrome's Built-In MCP Server: Use It in Your Workflow â€“ ComputeLeap](https://www.computeleap.com/blog/chrome-built-in-mcp-server-native-mcp-v2-2026/) â€” Practical guide to integrating Chrome's native MCP (WebMCP + Chrome DevTools MCP) into AI-powered developer workflows.
- [WebMCP â€“ a much needed way to make agents play with rather than against the web â€“ Christian Heilmann](https://christianheilmann.com/2026/02/16/webmcp-a-much-needed-way-to-make-agents-play-with-rather-than-against-the-web/) â€” Influential developer advocate (ex-Mozilla, ex-Microsoft) argues that WebMCP repairs the predatory relationship between agentic AI and the web by giving agents a structured contract instead of forcing them to impersonate human users.
- [Google's WebMCP Protocol: Everything You Need To Know â€“ Dataconomy](https://dataconomy.com/2026/02/25/google-webmcp-protocol-everything-you-need-to-know/) â€” Comprehensive overview from a data and tech journalism angle covering the spec history, API design, and enterprise implications.
- [WebMCP Security: Why Every Browser Session Is About to Carry More Power â€“ Valence Security](https://www.valencesecurity.com/resources/blogs/webmcp-browser-security) â€” Security-focused analysis explaining why WebMCP dramatically expands the blast radius of a compromised browser session and what SaaS security teams should watch for.
- [WebMCP in Early Preview: Google Prepares for the Era of Agentic AI â€“ Delante](https://delante.co/webmcp-in-early-preview/) â€” SEO/SEM agency perspective covering how WebMCP changes technical SEO, structured data strategies, and organic visibility for sites that adopt it early.
- [WebMCP: A New Contract Between AI Agents and Websites â€“ DEV Community](https://dev.to/playfulprogramming/webmcp-a-new-contract-between-ai-agents-and-websites-4g07) â€” Conceptual deep-dive into how WebMCP redefines the relationship between web apps and autonomous agents.
- [Future of Internet Crawling: WebMCP â€“ DEV Community](https://dev.to/devanshhh/future-of-internet-crawling-webmcp-m95) â€” Explores how WebMCP could replace traditional web crawling and scraping for AI-driven data collection.
- [WebMCP: Making Every Website a Tool for AI Agents â€“ Arcade.dev](https://www.arcade.dev/blog/web-mcp-alex-nahas-interview/) â€” Interview with Alex Nahas examining how WebMCP shifts AI-agent web interaction from brittle DOM hacks to structured, callable tool contracts.
- [Google's WebMCP: The New Language of the Agentic Web â€“ TechBriefly](https://techbriefly.com/2026/02/25/googles-webmcp-the-new-language-of-the-agentic-web/) â€” Explains how WebMCP's Declarative and Imperative APIs let websites advertise capabilities as a machine-readable "tool contract", replacing screenshot-based agent interaction.
- [WebMCP Chrome API: AI Agents Get Direct Website Access â€“ AdwaitX](https://www.adwaitx.com/webmcp-chrome-api-ai-agents/) â€” Practical overview of how the WebMCP Chrome API lets AI agents call typed functions instead of inferring cursor movements from screenshots.
- [WebMCP Explained: The New Standard That Turns Websites Into APIs for AI Agents â€“ DEV Community](https://dev.to/lazyasscoder/webmcp-explained-the-new-standard-that-turns-websites-into-apis-for-ai-agents-38l) â€” Concise explainer comparing WebMCP's structured-tool model to traditional REST APIs and DOM scraping.
- [WebMCP: Making the Web Deterministic for AI Agents â€“ Medium](https://senoritadeveloper.medium.com/webmcp-making-the-web-deterministic-for-ai-agents-9f42dba425a3) â€” Nil Seri argues that WebMCP's typed schemas and explicit tool contracts eliminate the non-determinism that makes DOM-scraping agents unreliable.
- [WebMCP: Your AI, Every Website â€” The Web's New Power Shift â€“ Medium](https://medium.com/@vinesheg/webmcp-your-ai-every-website-the-webs-new-power-shift-97ad7c60c716) â€” Overview of how WebMCP shifts power to users by letting any AI assistant act on any site without site-specific plugins.
- [Chrome's WebMCP could end AI agents' pixel-parsing nightmare â€“ PPC.land](https://ppc.land/chromes-webmcp-could-end-ai-agents-pixel-parsing-nightmare/) â€” PPC industry perspective on how structured tool calls replace fragile screenshot-based automation.
- [What is WebMCP? The New Protocol for AI-Optimized SEO in 2026 â€“ NEURONwriter](https://neuronwriter.com/what-is-webmcp-ai-optimized-seo-2026/) â€” SEO content-tool perspective explaining how WebMCP shifts search optimization from keywords to structured capability declarations.
- [WebMCP: What Is It, And Why Should SEOs Care? â€“ Similarweb](https://www.similarweb.com/blog/marketing/geo/webmcp/) â€” Data and analytics angle; uses Similarweb traffic data to illustrate the growing share of AI-agent referral traffic and why WebMCP matters.
- [Implementing WebMCP: letting AI agents interact with my website â€“ Richard MacManus](https://ricmac.org/2026/03/11/webmcp-ai-agents-interact-website/) â€” Hands-on account of adding WebMCP tools to a personal site, covering pitfalls and real-world results.
- [The Agentic Web: how AI systems will change websites â€“ Richard MacManus](https://ricmac.org/2026/04/07/the-agentic-web/) â€” April 2026 follow-up essay placing WebMCP inside the broader shift from human-facing UIs to agent-first web design.
- [WebMCP: The Web Just Learned to Talk to AI Agents â€“ ProductPower](https://productpower.substack.com/p/webmcp-the-web-just-learned-to-talk) â€” Product-strategy Substack post framing WebMCP as the most important infrastructure shift since MCP itself.
- [WebMCP Adoption Timeline: When Will AI Agents Start Using Your Website Data? â€“ Discovered Labs](https://discoveredlabs.com/blog/webmcp-adoption-timeline-when-will-ai-agents-start-using-your-website-data) â€” Forecasts the enterprise adoption curve and advises on when early implementation starts compounding.
- [What Is Google WebMCP? â€“ LightSite AI](https://www.lightsite.ai/blog/what-is-google-webmcp-and-what-it-means-for-marketers) â€” Marketing-focused explainer covering how WebMCP changes agentic discoverability and what marketers should do now.
- [Google Chrome Ships WebMCP, Turning Websites Into AI Agent Tools â€“ WinBuzzer](https://winbuzzer.com/2026/02/13/google-chrome-webmcp-early-preview-ai-agents-xcxwbn/) â€” Enterprise Windows-focused news coverage of the WebMCP early preview launch.
- [WebMCP Explained: How AI Agents Will Interact Directly with Websites â€“ Locomotive Agency](https://locomotive.agency/blog/webmcp-ai-agents-website-functions/) â€” Digital-agency perspective on the protocol design and what it means for teams building client sites.
- [What Is WebMCP? The Web Standard That Makes Your Website AI-Agent Ready â€“ Searchable](https://www.searchable.com/blog/what-is-webmcp) â€” Concise explainer covering the W3C draft, declarative vs. imperative APIs, and practical steps for making an existing site agent-ready.

## X (Twitter) Threads

- [Chrome for Developers â€“ Declarative API deep-dive ðŸ§µ](https://x.com/ChromiumDev/status/2024932531032789187) â€” Thread covering the HTML-based declarative API for form-based tasks.
- [Maximiliano Firtman â€“ Chrome 146 WebMCP flag walkthrough](https://x.com/firt/status/2020903127428313461) â€” Hands-on look at enabling and testing WebMCP in Chrome Canary.
- [Liad Yosef â€“ "WebMCP is here ðŸ¤¯"](https://x.com/liadyosef/status/2021151526375268643) â€” Developer reaction and analysis of how WebMCP complements MCP Apps.
- [Carlos Azaustre â€“ "Google acaba de meter MCP dentro de Chrome"](https://x.com/carlosazaustre/status/2021246897868980307) â€” Spanish-language technical breakdown of `navigator.modelContext.registerTool()`.
- ["MCP Servers Are Coming to the Web" â€“ Philipp Schmid](https://x.com/_philschmid/status/2021289121570775333) â€” Hugging Face TL explains how WebMCP brings server-side MCP ideas to the frontend without needing a separate server.
- [Eiji Kitamura â€“ Japanese overview of WebMCP APIs](https://x.com/agektmr/status/2021485868507332761) â€” Summary in Japanese of declarative and imperative APIs.
- [Japanese deep-dive: ãƒ–ãƒ©ã‚¦ã‚¶ãŒMCPã‚µãƒ¼ãƒãƒ¼ã«ãªã‚‹ â€“ Mojofull](https://x.com/furoku/status/2021380025895846218) â€” Technical breakdown in Japanese of how WebMCP turns the browser into an MCP server and what it means for frontend engineers.
- [Sheing Ng â€“ 15-second demo + setup steps](https://x.com/sashimikun_void/status/2021474668805526009) â€” Step-by-step: download Canary, enable flag, install extension, see it work.
- [am.will â€“ WebMCP controlling main Chrome instance](https://x.com/LLMJunky/status/2036854508597432826) â€” Demo of using WebMCP on a live, non-sandboxed browser session.
- [Glenn Gabe â€“ "This is a big deal. Agents can bypass the UI via WebMCP"](https://x.com/glenngabe/status/2021582770326159477) â€” SEO professional's reaction to the early preview; highlights the significance of agents being able to skip the human UI layer entirely.
- ["Arranca la era del Frontend para agentes con WebMCP" â€“ Maximiliano Firtman](https://x.com/maxifirtman/status/2021189001365877180) â€” Spanish-language thread heralding the dawn of agent-first frontend development with WebMCP.
- [Chinese overview: ç•¶å¤§å®¶éƒ½é‡æ–°æ‰“é€ çµ¦ AI çœ‹çš„æ¨™æº– â€“ fox hsiao](https://x.com/pirrer/status/2022591448781328608) â€” Chinese-language breakdown of WebMCP as a standard for AI agents, comparing it to existing site interaction models.
- [Polish technical summary of WebMCP â€“ Leszek Bukowski](https://x.com/LeszBuk/status/2021290109417439642) â€” Polish-language thread on WebMCP as a new AI-agent interface that could replace the traditional human-facing UI.
- ["Â¡La web va a cambiar para siempre con WebMCP!" â€“ Miguel Ãngel DurÃ¡n (midudev)](https://x.com/midudev/status/2021599130624143689) â€” Spanish-language thread by one of the most-followed Spanish dev educators, explaining structured tools and the end of fragile DOM scraping.
- [WebMCP early-preview Japanese summary â€“ su8 / denchu](https://x.com/__su888/status/2028593440234287578) â€” Japanese concise breakdown of the Chrome 146 early-preview release, linking the official announcement.

## Community Discussions

- [WebMCP Proposal â€“ Hacker News](https://news.ycombinator.com/item?id=47037501) â€” Early HN thread on the initial WebMCP proposal; developers debate the API design, security surface, and comparison with existing browser automation approaches.
- [WebMCP â€“ a much needed way to make agents play with rather than against the web â€“ Hacker News](https://news.ycombinator.com/item?id=47063437) â€” Discussion triggered by Christian Heilmann's post; focuses on the philosophical shift from adversarial scraping to cooperative structured tools.
- [Ask HN: What Is the Point of WebMCP? â€“ Hacker News](https://news.ycombinator.com/item?id=47085076) â€” Community thread critically examining WebMCP's practical value versus existing headless-browser and MCP server approaches.
- [WebMCP is available for early preview â€“ Hacker News](https://news.ycombinator.com/item?id=47211249) â€” HN discussion of the Chrome 146 early-preview announcement; top comments cover auth, trust model, and real-world adoption scenarios.
- ["WebMCP es lo mejor que le ha pasado a HTML desde HTML5" â€“ Codely](https://x.com/CodelyTV/status/2022267271041700080) â€” Spanish coding education platform breaks down how adding just two HTML attributes is enough to make a form agent-ready.
- [Natzir â€“ Spanish live demo thread ðŸ¤–](https://x.com/natzir9/status/2022255092099846606) â€” 7-part Spanish-language thread with a hands-on demo showing WebMCP in action on a real Chrome Canary instance.
- [Korean WebMCP summary â€“ GeekNews](https://x.com/GeekNewsHada/status/2021397735824556326) â€” Korean-language summary of WebMCP covering how it lets websites self-describe capabilities to AI agents instead of relying on DOM scraping.

## Platform Integrations

- [Cloudflare Browser Run adds WebMCP support â€“ Changelog](https://developers.cloudflare.com/changelog/post/2026-04-15-br-webmcp/) â€” April 15, 2026 changelog entry: Cloudflare Browser Run gains WebMCP support, letting agents call `navigator.modelContextTesting.listTools()` and `executeTool()` on WebMCP-enabled pages via a Chrome beta pool.
- [WebMCP â€“ Cloudflare Browser Run docs](https://developers.cloudflare.com/browser-run/features/webmcp/) â€” Official Cloudflare documentation for using WebMCP within Browser Run sessions; covers tool discovery, execution, and human-in-the-loop confirmations.
- [Microsoft Edge 147 Web Platform Release Notes â€“ Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/147) â€” Official Edge 147 release notes (April 2026) confirming Microsoft Edge's implementation of `navigator.modelContext` WebMCP support, the second major browser to ship the standard.
- [AI Connect for XenForo â€“ WebMCP Bridge](https://xenforo.com/community/resources/ai-connect-for-xenforo-webmcp-bridge.10336/) â€” XenForo add-on that exposes forum capabilities (thread search, post retrieval, user info) as WebMCP tools with OAuth 2.0 + PKCE authentication, shipping with built-in client configs for Claude, ChatGPT, Copilot, Gemini, and more.
- [Web MCP: Browser MCP Service â€“ Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/web-mcp/cbinlhgpgklfdmnocjjfmaehlgnffeil) â€” Edge Add-ons listing for the Web MCP extension, enabling AI agent browser automation on Microsoft Edge.

## Tools & Utilities

- [WebMCPly MCP Directory](https://webmcply.com/mcp-directory) - Searchable directory of MCP servers for AI agents organized by category, capability, and setup details.

- [WebMCP Checker](https://webmcp-checker.com/) â€” Free online tool to check if any website exposes WebMCP tools.
- [WebMCP Cheat Sheet â€“ Webfuse](https://www.webfuse.com/webmcp-cheat-sheet) â€” Quick-reference card covering the full W3C Browser AI Tool API: declarative HTML attributes, imperative `navigator.modelContext` calls, manifest format, and common pitfalls.

---

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
