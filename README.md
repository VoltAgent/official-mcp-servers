<a href="https://github.com/VoltAgent/voltagent">
     <img width="1500" alt="Official MCP Servers" src="assets/cover.png" />
</a>

<br/>

<div align="center">

# Official MCP Servers

**The curated directory of official MCP servers.**<br/>
**No unofficial forks, no abandoned projects, just servers you can trust.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Servers Count](https://img.shields.io/badge/MCP%20Servers-564-blue?style=flat-square)
![Last Update](https://img.shields.io/github/last-commit/VoltAgent/official-mcp-servers?label=Last%20update&style=flat-square)
[![Discord](https://img.shields.io/discord/1361559153780195478.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://s.voltagent.dev/discord)

</div>

## What is MCP?

The Model Context Protocol (MCP) is an open standard that lets AI assistants connect to external tools and data. An MCP server exposes what a product can do (query a database, create a ticket, send an email), and any MCP client such as Claude, ChatGPT or Cursor can use it.

## Why this list matters

An MCP server can read your data and act on your behalf, so who built it matters. Every entry here is an official server from the company behind the product, or a widely used open source project. Where there is no public repository, we link the vendor's official MCP docs.

## Table of Contents

| [Cloud and DevOps](#cloud-and-devops) | [Databases](#databases-and-data) | [Observability](#observability-and-analytics) | [Browser and Web](#browser-automation-and-web-data) |
|---|---|---|---|
| [Search](#search-and-research) | [Developer Tools](#developer-tools) | [Security](#security-and-code-quality) | [Productivity](#productivity-and-project-management) |
| [Finance](#finance-and-payments) | [Messaging](#communication-and-messaging) | [AI and Media](#ai-media-and-data-visualization) | [Design](#design-and-collaboration) |
| [Travel](#travel-and-lifestyle) | [Marketing](#web-marketing-and-product) | [HR](#hr-and-recruiting) | [Emerging](#emerging-and-independent) |

<details open>
<summary><h3 style="display:inline">Cloud and DevOps</h3></summary>

- **[google/mcp](https://github.com/google/mcp)** - Google's collection of official MCP servers for Google and Google Cloud services
- **[cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare)** - Manage Workers, KV, R2, D1 and other Cloudflare services
- **[TencentCloudBase/CloudBase-AI-Toolkit](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit)** - Build and deploy full-stack apps on Tencent CloudBase
- **[vercel/next-devtools-mcp](https://github.com/vercel/next-devtools-mcp)** - Next.js development tools, docs and runtime diagnostics for coding agents
- **[GoogleCloudPlatform/cloud-run-mcp](https://github.com/GoogleCloudPlatform/cloud-run-mcp)** - Deploy apps to Google Cloud Run from your AI assistant
- **[TencentEdgeOne/edgeone-makers-mcp](https://github.com/TencentEdgeOne/edgeone-makers-mcp)** - Deploy HTML and sites to Tencent EdgeOne Pages
- **[aliyun/alibabacloud-devops-mcp-server](https://github.com/aliyun/alibabacloud-devops-mcp-server)** - Alibaba Cloud DevOps (Yunxiao) projects, code and pipelines
- **[hostinger/api-mcp-server](https://github.com/hostinger/api-mcp-server)** - Manage Hostinger hosting, domains and VPS through the API
- **[harness/mcp-server](https://github.com/harness/mcp-server)** - Work with Harness pipelines, services and environments
- **[CircleCI-Public/mcp-server-circleci](https://github.com/CircleCI-Public/mcp-server-circleci)** - Debug failed builds and manage CircleCI pipelines
- **[netlify/netlify-mcp](https://github.com/netlify/netlify-mcp)** - Create, build and deploy sites on Netlify
- **[buildkite/buildkite-mcp-server](https://github.com/buildkite/buildkite-mcp-server)** - Inspect Buildkite pipelines, builds and logs
- **[Tencent/cos-mcp](https://github.com/Tencent/cos-mcp)** - Tencent Cloud COS object storage and data processing
- **[Aiven-Open/mcp-aiven](https://github.com/Aiven-Open/mcp-aiven)** - Navigate Aiven projects and manage PostgreSQL, Kafka, ClickHouse and OpenSearch
- **[Vercel](https://vercel.com/docs/mcp/vercel-mcp)** - Manage Vercel projects and deployments ([Claude](https://claude.com/marketplace/connectors/vercel))
- **[Supabase](https://github.com/supabase/mcp)** - Manage Supabase projects, databases and edge functions ([Claude](https://claude.com/marketplace/connectors/supabase))
- **[Firebase](https://firebase.google.com/docs/ai-assistance/mcp-server)** - Firebase tools and docs for AI assistants
- **[Azure](https://github.com/microsoft/mcp)** - Microsoft's MCP servers including Azure MCP Server
- **[Terraform](https://github.com/hashicorp/terraform-mcp-server)** - Terraform registry and workspace tools
- **[Docker MCP Toolkit](https://github.com/docker/mcp-gateway)** - Docker's MCP gateway for running MCP servers in containers
- **[Railway](https://docs.railway.com/ai/mcp-server)** - Deploy and manage Railway projects ([Claude](https://claude.com/marketplace/connectors/railway))
- **[Octopus Deploy](https://github.com/OctopusDeploy/mcp-server)** - Octopus Deploy releases and deployments
- **[GitLab](https://docs.gitlab.com/user/model_context_protocol/mcp_server/)** - GitLab projects, issues and merge requests
- **[AWS CloudTrail](https://github.com/awslabs/mcp/tree/main/src/cloudtrail-mcp-server)** - Query CloudTrail events and Lake for audits
- **[Google Compute Engine](https://docs.cloud.google.com/compute/docs/use-compute-engine-mcp)** - Manage VMs, disks and snapshots on Compute Engine ([Claude](https://claude.com/marketplace/connectors/google-compute-engine))
- **[Cloudflare Code Mode](https://github.com/cloudflare/mcp)** - Entire Cloudflare API through search and execute tools
- **[Docker Hub](https://github.com/docker/hub-mcp)** - Search Docker Hub repositories and images
- **[Alibaba Cloud Ops](https://github.com/aliyun/alibaba-cloud-ops-mcp-server)** - Operate Alibaba Cloud resources like ECS and monitoring
- **[Azure DevOps](https://github.com/microsoft/azure-devops-mcp)** - Azure DevOps repos, work items and pipelines
- **[Radar](https://github.com/skyhook-io/radar)** - Inspect, troubleshoot and operate Kubernetes clusters
- **[Render](https://render.com/docs/mcp-server)** - Deploy and manage services, databases and environments on Render ([Claude](https://claude.com/marketplace/connectors/render))
- **[Buddy](https://buddy.works/docs/ai-agents/mcp)** - Run pipelines, manage sandboxes and read logs in Buddy
- **[Depot](https://depot.dev/docs/mcp)** - Investigate failed builds and CI runs on Depot

</details>

<details open>
<summary><h3 style="display:inline">Databases and Data</h3></summary>

- **[googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox)** - MCP Toolbox for Databases by Google, connecting agents to SQL and NoSQL stores
- **[instantdb/instant](https://github.com/instantdb/instant)** - Realtime backend and database for apps, with an MCP server
- **[timescale/pg-aiguide](https://github.com/timescale/pg-aiguide)** - Postgres best practices and docs for AI coding tools
- **[neo4j-contrib/mcp-neo4j](https://github.com/neo4j-contrib/mcp-neo4j)** - Neo4j graph database queries and schema tools
- **[ClickHouse/mcp-clickhouse](https://github.com/ClickHouse/mcp-clickhouse)** - Run analytical queries on ClickHouse
- **[neondatabase/mcp-server-neon](https://github.com/neondatabase/mcp-server-neon)** - Manage Neon serverless Postgres projects and branches
- **[dbt-labs/dbt-mcp](https://github.com/dbt-labs/dbt-mcp)** - Expose dbt models, metrics and the semantic layer to agents
- **[chroma-core/chroma-mcp](https://github.com/chroma-core/chroma-mcp)** - Vector search and collections on Chroma
- **[motherduckdb/mcp-server-motherduck](https://github.com/motherduckdb/mcp-server-motherduck)** - Query DuckDB and MotherDuck
- **[apache/doris-mcp-server](https://github.com/apache/doris-mcp-server)** - Query and manage Apache Doris
- **[zilliztech/mcp-server-milvus](https://github.com/zilliztech/mcp-server-milvus)** - Vector search on Milvus
- **[meilisearch/meilisearch-mcp](https://github.com/meilisearch/meilisearch-mcp)** - Manage Meilisearch indexes and run searches
- **[StarRocks/mcp-server-starrocks](https://github.com/StarRocks/mcp-server-starrocks)** - Query StarRocks analytics databases
- **[tinybirdco/mcp-tinybird](https://github.com/tinybirdco/mcp-tinybird)** - Query Tinybird data sources and endpoints
- **[Teradata/teradata-mcp-server](https://github.com/Teradata/teradata-mcp-server)** - Teradata data and analytics tools
- **[Unstructured-IO/UNS-MCP](https://github.com/Unstructured-IO/UNS-MCP)** - Process and ingest unstructured documents with Unstructured
- **[couchbase/mcp-server-couchbase](https://github.com/couchbase/mcp-server-couchbase)** - Query and manage Couchbase clusters
- **[singlestore-labs/mcp-server-singlestore](https://github.com/singlestore-labs/mcp-server-singlestore)** - Interact with SingleStore databases and workspaces
- **[GreptimeTeam/greptimedb-mcp-server](https://github.com/GreptimeTeam/greptimedb-mcp-server)** - Query GreptimeDB time series data
- **[PlanetScale](https://planetscale.com/docs/connect/mcp)** - Query and manage PlanetScale databases ([Claude](https://claude.com/marketplace/connectors/planetscale))
- **[Xata](https://github.com/xataio/mcp)** - Xata Postgres databases
- **[Qdrant](https://github.com/qdrant/mcp-server-qdrant)** - Vector search with Qdrant
- **[Oracle](https://github.com/oracle/mcp)** - Oracle's official MCP servers
- **[Airtable](https://support.airtable.com/articles/9897799762-using-the-airtable-mcp-server)** - Official Airtable MCP server for bases and records ([Claude](https://claude.com/marketplace/connectors/airtable))
- **[Kaggle](https://www.kaggle.com/docs/mcp)** - Notebooks, competitions, datasets and models on Kaggle
- **[AWS DynamoDB](https://github.com/awslabs/mcp/tree/main/src/dynamodb-mcp-server)** - DynamoDB data modeling guidance and validation
- **[Google Cloud BigQuery](https://github.com/GoogleCloudPlatform/bigquery-remote-mcp)** - Run BigQuery queries and inspect metadata
- **[Metabase](https://www.metabase.com/docs/latest/ai/overview)** - Built-in MCP to search, query, visualize Metabase data ([Claude](https://claude.com/marketplace/connectors/metabase))
- **[Hex](https://learn.hex.tech/docs/api-integrations/mcp-server)** - Reason over Hex data projects and notebooks ([Claude](https://claude.com/marketplace/connectors/hex))
- **[Elasticsearch](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/mcp-server)** - Query Elasticsearch data through the Elastic Agent Builder MCP endpoint
- **[Apache IoTDB](https://github.com/apache/iotdb-mcp-server)** - Query and manage Apache IoTDB time series data
- **[Pinecone Assistant](https://github.com/pinecone-io/assistant-mcp)** - Retrieve context from a Pinecone Assistant
- **[Prisma](https://github.com/prisma/prisma)** - Manage Prisma databases and migrations from AI assistants
- **[Convex](https://github.com/get-convex/convex-backend)** - Inspect and query Convex reactive databases
- **[MongoDB](https://github.com/mongodb-js/mongodb-mcp-server)** - Connect to MongoDB databases and Atlas
- **[Redis](https://github.com/redis/mcp-redis)** - Natural language interface for Redis data
- **[Snowflake](https://github.com/Snowflake-Labs/mcp)** - Snowflake Cortex AI and object management

</details>

<details open>
<summary><h3 style="display:inline">Observability and Analytics</h3></summary>

- **[jitsucom/jitsu](https://github.com/jitsucom/jitsu)** - Open source data ingestion and event collection platform
- **[grafana/mcp-grafana](https://github.com/grafana/mcp-grafana)** - Search dashboards, query datasources and investigate incidents in Grafana
- **[comet-ml/opik-mcp](https://github.com/comet-ml/opik-mcp)** - Comet Opik LLM observability and evaluation
- **[initMAX/zabbix-mcp-server](https://github.com/initMAX/zabbix-mcp-server)** - Zabbix monitoring: hosts, triggers and problems
- **[langfuse/mcp-server-langfuse](https://github.com/langfuse/mcp-server-langfuse)** - Access Langfuse prompt management
- **[pydantic/logfire-mcp](https://github.com/pydantic/logfire-mcp)** - Query traces and metrics from Pydantic Logfire
- **[PostHog/mcp](https://github.com/PostHog/mcp)** - Product analytics, feature flags and error tracking from PostHog
- **[axiomhq/mcp-server-axiom](https://github.com/axiomhq/mcp-server-axiom)** - Query logs and traces in Axiom
- **[incident-io/incidentio-mcp-golang](https://github.com/incident-io/incidentio-mcp-golang)** - Manage incidents in incident.io
- **[instana/mcp-instana](https://github.com/instana/mcp-instana)** - IBM Instana application performance monitoring
- **[Sentry](https://github.com/getsentry/sentry-mcp)** - Inspect Sentry issues and errors ([Claude](https://claude.com/marketplace/connectors/sentry))
- **[PagerDuty](https://developer.pagerduty.com/docs/mcp-tooling-remote-server)** - Incidents, services and on-call from PagerDuty ([Claude](https://claude.com/marketplace/connectors/pagerduty))
- **[Amplitude](https://amplitude.com/docs/amplitude-ai/amplitude-mcp)** - Product analytics charts, cohorts, experiments via natural language ([Claude](https://claude.com/marketplace/connectors/amplitude))
- **[Mixpanel](https://docs.mixpanel.com/docs/mcp)** - Query events, funnels, retention, and replays in Mixpanel ([Claude](https://claude.com/marketplace/connectors/mixpanel))
- **[Pendo](https://support.pendo.io/hc/en-us/articles/41102236924955-Connect-to-the-Pendo-MCP-server)** - Product usage, visitor, and account analytics from Pendo ([Claude](https://claude.com/marketplace/connectors/pendo))
- **[Monte Carlo](https://docs.getmontecarlo.com/docs/monte-carlo-mcp-server-technical-overview)** - Data and AI observability, monitors, lineage, alerts ([Claude](https://claude.com/marketplace/connectors/monte-carlo))
- **[Contentsquare](https://contentsquare.com/platform/capabilities/mcp-server/)** - Session replay, rage clicks, funnels from Contentsquare ([Claude](https://claude.com/marketplace/connectors/contentsquare))
- **[Netdata](https://github.com/netdata/netdata/blob/master/src/web/mcp/README.md)** - Infrastructure monitoring and root cause analysis with Netdata
- **[VictoriaMetrics](https://github.com/VictoriaMetrics/mcp-victoriametrics)** - Query VictoriaMetrics instances and read its docs
- **[Arize Phoenix](https://github.com/Arize-ai/phoenix)** - LLM observability and evaluation with Phoenix
- **[Google Analytics](https://github.com/googleanalytics/google-analytics-mcp)** - Query Google Analytics reports and properties
- **[Datadog](https://docs.datadoghq.com/mcp_server/)** - Query Datadog logs, metrics, traces and incidents ([Claude](https://claude.com/marketplace/connectors/datadog))
- **[UptimeRobot](https://help.uptimerobot.com/en/articles/12928342-uptimerobot-mcp-integration-guide)** - Monitors, incidents and status pages from UptimeRobot
- **[LangWatch](https://github.com/langwatch/langwatch/tree/main/mcp/typescript)** - Search traces, query analytics and manage prompts in LangWatch

</details>

<details open>
<summary><h3 style="display:inline">Browser Automation and Web Data</h3></summary>

- **[crawlbase/crawlbase-mcp](https://github.com/crawlbase/crawlbase-mcp)** - Web scraping, crawling and anti-bot bypass with Crawlbase
- **[trycua/cua](https://github.com/trycua/cua)** - Infrastructure for computer-use agents
- **[Skyvern-AI/skyvern](https://github.com/Skyvern-AI/skyvern)** - Automate browser workflows with LLMs and computer vision
- **[browserbase/mcp-server-browserbase](https://github.com/browserbase/mcp-server-browserbase)** - Cloud browser sessions and automation with Browserbase
- **[brightdata/brightdata-mcp](https://github.com/brightdata/brightdata-mcp)** - Web access, scraping and unblocking with Bright Data
- **[hyperbrowserai/mcp](https://github.com/hyperbrowserai/mcp)** - Scrape, crawl and automate browsers with Hyperbrowser
- **[mozilla/firefox-devtools-mcp](https://github.com/mozilla/firefox-devtools-mcp)** - Control and debug Firefox through DevTools
- **[tinyfish-io/agentql-mcp](https://github.com/tinyfish-io/agentql-mcp)** - Extract structured data from the web with AgentQL
- **[scrapeless-ai/scrapeless-mcp-server](https://github.com/scrapeless-ai/scrapeless-mcp-server)** - Scraping and browser automation with Scrapeless
- **[browserstack/mcp-server](https://github.com/browserstack/mcp-server)** - Test on real browsers and devices with BrowserStack
- **[oxylabs/oxylabs-mcp](https://github.com/oxylabs/oxylabs-mcp)** - Web scraping through Oxylabs
- **[screenshotone/mcp](https://github.com/screenshotone/mcp)** - Render website screenshots with ScreenshotOne
- **[Decodo/mcp-server](https://github.com/Decodo/mcp-server)** - Web scraping and proxy tools from Decodo
- **[Apify](https://github.com/apify/apify-mcp-server)** - Run Apify Actors for scraping and automation ([Claude](https://claude.com/marketplace/connectors/apify))
- **[Firecrawl](https://github.com/firecrawl/firecrawl-mcp-server)** - Search, scrape and crawl the web; query Firecrawl Alexandria data ([Claude](https://claude.com/marketplace/connectors/firecrawl))
- **[Chrome DevTools](https://github.com/ChromeDevTools/chrome-devtools-mcp)** - Control and inspect Chrome with DevTools
- **[Playwright](https://github.com/microsoft/playwright-mcp)** - Browser automation with Playwright
- **[Scrapfly](https://github.com/scrapfly/scrapfly-mcp)** - Web scraping and data extraction via Scrapfly
- **[Browser Use](https://docs.browser-use.com/cloud/guides/mcp-server)** - Run browser agents in stealth cloud browsers with Browser Use

</details>

<details open>
<summary><h3 style="display:inline">Search and Research</h3></summary>

- **[exa-labs/exa-mcp-server](https://github.com/exa-labs/exa-mcp-server)** - AI web search and code context with Exa
- **[ref-tools/ref-tools-mcp](https://github.com/ref-tools/ref-tools-mcp)** - Up to date docs search for coding agents
- **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** - Search the web with Kagi
- **[serpapi/serpapi-mcp](https://github.com/serpapi/serpapi-mcp)** - Search engine results through SerpApi
- **[Tavily](https://github.com/tavily-ai/tavily-mcp)** - Web search and extraction with Tavily ([Claude](https://claude.com/marketplace/connectors/tavily))
- **[Perplexity](https://github.com/perplexityai/modelcontextprotocol)** - Web search with Perplexity
- **[Parallel Search](https://github.com/parallel-web/search-mcp)** - Web search for AI agents via Parallel ([Claude](https://claude.com/marketplace/connectors/parallel-search))
- **[Brave Search](https://github.com/brave/brave-search-mcp-server)** - Web, local and image search with Brave
- **[Jina AI](https://github.com/jina-ai/MCP)** - Search, read and embed the web with Jina AI
- **[You.com](https://github.com/youdotcom-oss/mcp)** - Web search, page contents and research with You.com
- **[Wolfram](https://www.wolfram.com/artificial-intelligence/mcp-service/)** - Computation, math and curated knowledge from Wolfram ([Claude](https://claude.com/marketplace/connectors/wolfram))
- **[CoCounsel](https://www.thomsonreuters.com/en-us/help/cocounsel/legal/integrations/mcp-connector/cocounsel-legal-mcp-connector)** - Legal research with Thomson Reuters CoCounsel
- **[CourtListener](https://github.com/freelawproject/courtlistener-api-client/blob/main/MCP_README.md)** - Search US court opinions, dockets and judges ([Claude](https://claude.com/marketplace/connectors/courtlistener))
- **[IBISWorld](https://help.ibisworld.com/en/articles/14627556-ibisworld-mcp-server-documentation)** - Industry research reports and market data from IBISWorld ([Claude](https://claude.com/marketplace/connectors/ibisworld))
- **[TinyFish](https://docs.tinyfish.ai/mcp-integration)** - Web search, page fetch and browser agent from TinyFish

</details>

<details open>
<summary><h3 style="display:inline">Developer Tools</h3></summary>

- **[21st-dev/magic-mcp](https://github.com/21st-dev/magic-mcp)** - Generate UI components from natural language with 21st.dev Magic
- **[lingodotdev/lingo.dev](https://github.com/lingodotdev/lingo.dev)** - AI localization toolkit and MCP server
- **[JetBrains/mcp-jetbrains](https://github.com/JetBrains/mcp-jetbrains)** - Drive JetBrains IDEs from MCP clients
- **[gitkraken/gk-cli](https://github.com/gitkraken/gk-cli)** - GitKraken CLI with a built-in MCP server for Git and issue tracking
- **[e2b-dev/mcp-server](https://github.com/e2b-dev/mcp-server)** - Run code in secure E2B sandboxes
- **[sveltejs/ai-tools](https://github.com/sveltejs/ai-tools)** - Official Svelte docs and tooling for AI assistants
- **[postmanlabs/postman-mcp-server](https://github.com/postmanlabs/postman-mcp-server)** - Work with Postman collections, workspaces and APIs
- **[jamsocket/forevervm](https://github.com/jamsocket/forevervm)** - Run stateful code in persistent ForeverVM sandboxes
- **[oschina/mcp-gitee](https://github.com/oschina/mcp-gitee)** - Manage Gitee repositories, issues and pull requests
- **[GitHub](https://github.com/github/github-mcp-server)** - GitHub's official MCP server for repos, issues and pull requests
- **[Context7](https://github.com/upstash/context7)** - Up to date library docs for coding agents ([Claude](https://claude.com/marketplace/connectors/context7))
- **[Hugging Face](https://github.com/huggingface/hf-mcp-server)** - Hugging Face Hub models, datasets and Spaces ([Claude](https://claude.com/marketplace/connectors/hugging-face))
- **[Storybook](https://storybook.js.org/docs/ai/mcp/overview)** - Storybook component docs for AI agents
- **[Stack Overflow](https://github.com/StackExchange/Stack-MCP)** - Stack Overflow knowledge for AI assistants ([Claude](https://claude.com/marketplace/connectors/stack-overflow))
- **[MDN](https://github.com/mdn/mcp)** - MDN Web Docs for AI assistants ([Claude](https://claude.com/marketplace/connectors/mdn))
- **[Mintlify](https://www.mintlify.com/docs/ai/model-context-protocol)** - Search docs hosted on Mintlify ([Claude](https://claude.com/marketplace/connectors/mintlify))
- **[Clerk](https://clerk.com/docs/guides/ai/mcp/clerk-mcp-server)** - Clerk authentication SDK snippets and docs ([Claude](https://claude.com/marketplace/connectors/clerk))
- **[Stytch](https://stytch.com/docs/resources/workspace-management/stytch-mcp-server)** - Manage Stytch auth workspaces ([Claude](https://claude.com/marketplace/connectors/stytch))
- **[Salesforce DX](https://github.com/salesforcecli/mcp)** - Salesforce DX tools for orgs and metadata
- **[OpenZeppelin](https://github.com/OpenZeppelin/openzeppelin-mcp)** - MCP servers for OpenZeppelin smart contract products
- **[Laravel Boost](https://github.com/laravel/boost)** - Laravel app context and tools for AI agents
- **[ConfigCat](https://github.com/configcat/mcp-server)** - Manage ConfigCat feature flags and settings
- **[DevCycle](https://github.com/DevCycleHQ/cli)** - Create and manage DevCycle feature flags
- **[Alchemy](https://github.com/alchemyplatform/alchemy-mcp-server)** - Blockchain APIs from Alchemy
- **[MCP Reference Servers](https://github.com/modelcontextprotocol/servers)** - Official reference servers: filesystem, fetch, git, memory and more
- **[Microsoft Learn](https://github.com/MicrosoftDocs/mcp)** - Search official Microsoft Learn documentation
- **[Apollo GraphQL](https://github.com/apollographql/apollo-mcp-server)** - Expose GraphQL APIs as MCP tools
- **[Expo](https://docs.expo.dev/mcp/)** - Expo and React Native docs, builds and project tools ([Claude](https://claude.com/marketplace/connectors/expo))
- **[v0](https://v0.app/docs/api/v2/guides/mcp-server)** - Generate and iterate on UI with Vercel's v0 ([Claude](https://claude.com/marketplace/connectors/v0))
- **[Lovable](https://docs.lovable.dev/integrations/lovable-mcp-server)** - Build and edit Lovable projects from AI assistants ([Claude](https://claude.com/marketplace/connectors/lovable))
- **[Sanity](https://www.sanity.io/docs/ai/mcp-server)** - Query and manage Sanity content and schemas ([Claude](https://claude.com/marketplace/connectors/sanity))
- **[Storyblok](https://www.storyblok.com/docs/libraries/mcp-server)** - Manage Storyblok CMS content and components
- **[GitBook](https://gitbook.com/docs/getting-started/ai-documentation/gitbook-mcp)** - Search and query GitBook documentation spaces
- **[Algolia](https://www.algolia.com/doc/guides/model-context-protocol/productivity-mcp)** - Manage Algolia indices, search and analytics
- **[O'Reilly](https://learning.oreilly.com/apidocs/mcp/content/)** - Search O'Reilly learning content, books and courses ([Claude](https://claude.com/marketplace/connectors/oreilly))
- **[Base44](https://docs.base44.com/developers/backend/overview/mcp-server)** - Build and manage Base44 apps and backend data ([Claude](https://claude.com/marketplace/connectors/base44))
- **[ClickHouse/loom](https://github.com/ClickHouse/loom)** - Coding-agent memory linked to code, plus a code index
- **[TestMu Embody](https://github.com/LambdaTest/embody)** - Lease real phones, Macs and Linux desktops to agents

</details>

<details open>
<summary><h3 style="display:inline">Security and Code Quality</h3></summary>

- **[semgrep/mcp](https://github.com/semgrep/mcp)** - Scan code for security issues with Semgrep
- **[SonarSource/sonarqube-mcp-server](https://github.com/SonarSource/sonarqube-mcp-server)** - SonarQube code quality and security analysis
- **[cycodehq/cycode-cli](https://github.com/cycodehq/cycode-cli)** - Cycode application security scanning
- **[1Password](https://www.1password.dev/environments/mcp-server)** - Manage 1Password Environments without exposing secrets
- **[Malwarebytes](https://claude.com/marketplace/connectors/malwarebytes)** - Scam checks for links, emails and phone numbers
- **[Snyk](https://github.com/snyk/studio-mcp)** - Snyk security scanning inside agentic workflows
- **[Bitwarden](https://github.com/bitwarden/mcp-server)** - Interact with Bitwarden vaults
- **[CrowdStrike](https://github.com/CrowdStrike/falcon-mcp)** - Connect agents to CrowdStrike Falcon for security operations
- **[Have I Been Pwned](https://haveibeenpwned.com/Docs/MCP)** - Check breached accounts and passwords with HIBP ([Claude](https://claude.com/marketplace/connectors/have-i-been-pwned))

</details>

<details open>
<summary><h3 style="display:inline">Productivity and Project Management</h3></summary>

- **[elie222/inbox-zero](https://github.com/elie222/inbox-zero)** - Open source AI email assistant
- **[Doist/todoist-mcp](https://github.com/Doist/todoist-mcp)** - Manage Todoist tasks and projects
- **[ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server)** - Create and review Anki flashcards
- **[makeplane/plane-mcp-server](https://github.com/makeplane/plane-mcp-server)** - Plane projects, issues and cycles
- **[integromat/make-mcp-server](https://github.com/integromat/make-mcp-server)** - Run Make automation scenarios as tools
- **[taskade/mcp](https://github.com/taskade/mcp)** - Taskade projects, tasks and agents
- **[its-dart/dart-mcp-server](https://github.com/its-dart/dart-mcp-server)** - Dart project and task management
- **[box-community/mcp-server-box](https://github.com/box-community/mcp-server-box)** - Search and manage content in Box
- **[atlassian/trello-mcp-server](https://github.com/atlassian/trello-mcp-server)** - Trello boards and cards
- **[Asana](https://developers.asana.com/docs/using-asanas-mcp-server)** - Official Asana MCP server for tasks and projects ([Claude](https://claude.com/marketplace/connectors/asana))
- **[ClickUp](https://help.clickup.com/hc/en-us/articles/33335772678423-What-is-ClickUp-MCP)** - Official ClickUp MCP server for tasks and docs ([Claude](https://claude.com/marketplace/connectors/clickup))
- **[Calendly](https://developer.calendly.com/calendly-mcp-server)** - Hosted Calendly MCP server for scheduling ([Claude](https://claude.com/marketplace/connectors/calendly))
- **[Cal.com](https://github.com/calcom/cal-mcp)** - Official Cal.com MCP server for scheduling
- **[Granola](https://docs.granola.ai/help-center/sharing/integrations/mcp)** - Granola MCP to query meeting notes and transcripts ([Claude](https://claude.com/marketplace/connectors/granola))
- **[Readwise](https://github.com/readwiseio/readwise-mcp)** - Readwise MCP for highlights and saved reading ([Claude](https://claude.com/marketplace/connectors/readwise))
- **[Docusign](https://developers.docusign.com/platform/mcp-server/)** - Hosted Docusign MCP server for agreements and e-signature ([Claude](https://claude.com/marketplace/connectors/docusign))
- **[SignNow](https://docs.signnow.com/docs/signnow/mcp-server)** - SignNow MCP server for e-signature documents and invites ([Claude](https://claude.com/marketplace/connectors/signnow))
- **[DocuSeal](https://www.docuseal.com/guides/integrate-with-ai-agents-using-mcp)** - DocuSeal MCP for templates, submissions, and e-signing ([Claude](https://claude.com/marketplace/connectors/docuseal))
- **[IFTTT](https://help.ifttt.com/hc/en-us/articles/47690989390619-Using-IFTTT-with-AI-Assistants)** - IFTTT MCP to trigger applets and automations ([Claude](https://claude.com/marketplace/connectors/ifttt))
- **[Udemy Business](https://business-support.udemy.com/hc/en-us/articles/34213384429335-How-to-Integrate-the-Udemy-Business-MCP-Server-With-Your-AI-Tool)** - Search courses and surface learning content ([Claude](https://claude.com/marketplace/connectors/udemy-business))
- **[Craft](https://support.craft.do/en/integrate/mcp)** - Notes, docs and tasks via Craft remote MCP ([Claude](https://claude.com/marketplace/connectors/craft))
- **[Pipedream](https://github.com/PipedreamHQ/pipedream)** - Connect thousands of apps and APIs through Pipedream
- **[Dropbox](https://help.dropbox.com/integrations/connect-dropbox-to-claude)** - Search and manage files in Dropbox ([Claude](https://claude.com/marketplace/connectors/dropbox))
- **[monday.com](https://developer.monday.com/apps/docs/mondaycom-mcp-integration)** - Boards, items and workflows in monday.com ([Claude](https://claude.com/marketplace/connectors/monday))
- **[Zapier](https://docs.zapier.com/mcp/home)** - Run Zapier actions across thousands of apps ([Claude](https://claude.com/marketplace/connectors/zapier))
- **[Evernote](https://dev.evernote.com/mcp)** - Search, create and update Evernote notes ([Claude](https://claude.com/marketplace/connectors/evernote))
- **[Wrike](https://developers.wrike.com/wrike-mcp/)** - Wrike tasks, projects and workspaces ([Claude](https://claude.com/marketplace/connectors/wrike))
- **[Adobe Workfront](https://experienceleague.adobe.com/en/docs/workfront/using/basics/workfront-mcp-server/workfront-mcp-server-overview)** - Manage Workfront projects, tasks and requests ([Claude](https://claude.com/marketplace/connectors/adobe-workfront))
- **[OnceHub](https://help.oncehub.com/developers/mcp-server)** - Check availability and book meetings with OnceHub
- **[HoneyBook](https://help.honeybook.com/en/articles/16381018-set-up-the-honeybook-connector)** - Client pipeline, invoices and contracts in HoneyBook
- **[Padlet](https://padlet.help/l/en/article/pofbiabhv1-mcp-server)** - Create and manage Padlet boards and posts

</details>

<details open>
<summary><h3 style="display:inline">Finance and Payments</h3></summary>

- **[financial-datasets/mcp-server](https://github.com/financial-datasets/mcp-server)** - Stock market and financial statement data
- **[XeroAPI/xero-mcp-server](https://github.com/XeroAPI/xero-mcp-server)** - Xero accounting
- **[paypal/agent-toolkit](https://github.com/paypal/agent-toolkit)** - PayPal payments and commerce tools for agents
- **[square/square-mcp-server](https://github.com/square/square-mcp-server)** - Square payments, catalog and orders
- **[twelvedata/mcp](https://github.com/twelvedata/mcp)** - Twelve Data market data
- **[ramp-public/ramp_mcp](https://github.com/ramp-public/ramp_mcp)** - Ramp spend management data
- **[chargebee/agentkit](https://github.com/chargebee/agentkit)** - Chargebee subscription billing tools
- **[Stripe](https://github.com/stripe/ai)** - Stripe AI toolkit including the MCP server ([Claude](https://claude.com/marketplace/connectors/stripe))
- **[Plaid](https://plaid.com/docs/resources/mcp/)** - Debug Items and view Link analytics via Dashboard MCP ([Claude](https://claude.com/marketplace/connectors/plaid))
- **[Razorpay](https://github.com/razorpay/razorpay-mcp-server)** - Official Razorpay payments API MCP server ([Claude](https://claude.com/marketplace/connectors/razorpay))
- **[GoCardless](https://developer.gocardless.com/developer-tools/mcp/)** - Bank payments API docs and integration help ([Claude](https://claude.com/marketplace/connectors/gocardless))
- **[Brex](https://developer.brex.com/docs/mcp)** - Manage expenses, cards, and transactions in Brex ([Claude](https://claude.com/marketplace/connectors/brex))
- **[Mercury](https://docs.mercury.com/docs/connecting-mercury-mcp)** - Read-only business banking accounts, transactions, and treasury ([Claude](https://claude.com/marketplace/connectors/mercury))
- **[Ramp Data](https://docs.ramp.com/developer-api/v1/ramp-mcp)** - Query Ramp spend data and take actions ([Claude](https://claude.com/marketplace/connectors/ramp-data))
- **[QuickBooks](https://github.com/intuit/quickbooks-online-mcp-server)** - Access QuickBooks Online accounting data and reports ([Claude](https://claude.com/marketplace/connectors/quickbooks))
- **[Gusto](https://docs.gusto.com/app-integrations/docs/mcp)** - Payroll, time-off, and workforce data from Gusto ([Claude](https://claude.com/marketplace/connectors/gusto))
- **[Cash App](https://claude.com/marketplace/connectors/cash-app)** - Order by Cash App restaurant discovery and checkout
- **[Crypto.com](https://mcp.crypto.com/docs)** - Real-time crypto prices, order books, and market data ([Claude](https://claude.com/marketplace/connectors/crypto-com))
- **[IBKR](https://www.interactivebrokers.com/en/trading/ai-integrations.php)** - Analyze IBKR portfolio, positions, and risk with AI ([Claude](https://claude.com/marketplace/connectors/interactive-brokers))
- **[FactSet](https://developer.factset.com/mcp/factset-ai-ready-data-mcp)** - FactSet fundamentals, estimates, prices, and ownership data ([Claude](https://claude.com/marketplace/connectors/factset))
- **[PitchBook](https://claude.com/marketplace/connectors/pitchbook)** - Private market deals, investors, and company profiles
- **[Morningstar](https://developer.morningstar.com/direct-web-services/documentation/mcp-server/morningstar-mcp-server)** - Morningstar analyst research and investment data ([Claude](https://claude.com/marketplace/connectors/morningstar))
- **[S&P Global](https://docs.kensho.com/llmreadyapi/mcp)** - S&P Capital IQ financial data via Kensho ([Claude](https://claude.com/marketplace/connectors/s-p-global))
- **[LSEG](https://www.lseg.com/en/solutions/ai-finance-solutions/lseg-mcp)** - LSEG analytics, fundamentals, macro data, and Reuters news ([Claude](https://claude.com/marketplace/connectors/london-stock-exchange-group))
- **[MSCI](https://www.msci.com/data-and-analytics/private-asset-solutions/ai-for-private-markets/private-assets-ai-connector)** - MSCI index, risk, and private assets data ([Claude](https://claude.com/marketplace/connectors/msci))
- **[Moody's](https://www.moodys.com/web/en/us/genai/model-context-protocol.html)** - Credit ratings and research via Moody's GenAI data ([Claude](https://claude.com/marketplace/connectors/moodys-analytics))
- **[Carta](https://claude.com/marketplace/connectors/carta)** - Cap table, investor, and fund data from Carta
- **[Alpaca](https://github.com/alpacahq/alpaca-mcp-server)** - Trade stocks, ETFs and crypto through Alpaca
- **[CoinGecko](https://docs.coingecko.com/ai-integration/mcp-server)** - Crypto prices, market and onchain data from CoinGecko
- **[CoinDesk](https://mcp.coindesk.com/)** - Crypto news, indices and market data from CoinDesk ([Claude](https://claude.com/marketplace/connectors/coindesk))
- **[Mastercard](https://developer.mastercard.com/platform/documentation/agent-toolkit/)** - Mastercard developer APIs and agent toolkit
- **[Crunchbase](https://data.crunchbase.com/docs/mcp-overview)** - Company, funding and investor data from Crunchbase
- **[CB Insights](https://claude.com/marketplace/connectors/cb-insights)** - Market intelligence and company research from CB Insights
- **[Dun & Bradstreet](https://www.dnb.co.uk/solutions/artificial-intelligence/connectors/dnb-mcp.html)** - Dun & Bradstreet company, risk and finance analytics data
- **[Vanguard](https://advisors.vanguard.com/content/dam/fas/engagement/VanguardAdvisorToolsConnector.pdf)** - Vanguard advisor tools, fund and portfolio data
- **[ICE Data Services](https://claude.com/marketplace/connectors/ice-data-services)** - ICE fixed income, reference and market data
- **[Birdeye Data](https://data.birdeye.so/docs/agents/birdeye-mcp)** - Onchain token, trade, holder and wallet data from Birdeye
- **[DexPaprika](https://github.com/coinpaprika/dexpaprika-mcp)** - DEX pool, token and OHLCV data across 30+ blockchains

</details>

<details open>
<summary><h3 style="display:inline">Communication and Messaging</h3></summary>

- **[line/line-bot-mcp-server](https://github.com/line/line-bot-mcp-server)** - Send messages through a LINE Official Account
- **[twilio-labs/mcp](https://github.com/twilio-labs/mcp)** - Twilio messaging and voice APIs
- **[mailtrap/mailtrap-mcp](https://github.com/mailtrap/mailtrap-mcp)** - Send and test email with Mailtrap
- **[mailgun/mailgun-mcp-server](https://github.com/mailgun/mailgun-mcp-server)** - Send and track email with Mailgun
- **[infobip/mcp](https://github.com/infobip/mcp)** - Infobip messaging and communication channels
- **[Zoom](https://developers.zoom.us/docs/mcp/)** - Official Zoom MCP servers for meetings, chat, and docs
- **[Fireflies](https://docs.fireflies.ai/getting-started/mcp-configuration)** - Hosted Fireflies MCP for meeting transcripts and summaries ([Claude](https://claude.com/marketplace/connectors/fireflies))
- **[Otter.ai](https://help.otter.ai/hc/en-us/articles/35287607569687-Otter-MCP-Server)** - Otter MCP server for meeting transcripts and insights ([Claude](https://claude.com/marketplace/connectors/otter-ai))
- **[Fathom](https://developers.fathom.ai/mcp-docs)** - Official Fathom MCP for meeting recordings and summaries ([Claude](https://claude.com/marketplace/connectors/fathom))
- **[Intercom](https://github.com/intercom/intercom-mcp-server)** - Intercom MCP docs for conversations and contacts ([Claude](https://claude.com/marketplace/connectors/intercom))
- **[Resend](https://github.com/resend/resend-mcp)** - Official Resend MCP server for sending emails ([Claude](https://claude.com/marketplace/connectors/resend))
- **[Elastic Email](https://github.com/ElasticEmail/elasticemail-mcp-server)** - Send emails, manage contacts, lists and campaigns
- **[MailerSend](https://developers.mailersend.com/mcp)** - Send transactional email and SMS, manage domains
- **[RingCentral](https://mcp.labs.ringcentral.com/docs/servers/ringex-chat/)** - RingCentral team messaging, chats and posts
- **[OneSignal](https://documentation.onesignal.com/docs/en/model-context-protocol)** - Users, messaging and delivery stats in OneSignal ([Claude](https://claude.com/marketplace/connectors/onesignal))
- **[textbee/textbee-mcp](https://github.com/textbee/textbee-mcp)** - Send and read SMS through your own Android phone
- **[Roam Virtual Office](https://developer.ro.am/docs/integrations/mcp)** - Meetings, transcripts, chat and calendar from your virtual office

</details>

<details open>
<summary><h3 style="display:inline">AI, Media and Data Visualization</h3></summary>

- **[mastra-ai/mastra](https://github.com/mastra-ai/mastra)** - TypeScript agent framework with MCP support
- **[antvis/mcp-server-chart](https://github.com/antvis/mcp-server-chart)** - Generate charts with AntV
- **[matlab/matlab-mcp-server](https://github.com/matlab/matlab-mcp-server)** - Run MATLAB code from AI assistants
- **[elevenlabs/elevenlabs-mcp](https://github.com/elevenlabs/elevenlabs-mcp)** - Text to speech and voice tools from ElevenLabs
- **[Mureka](https://github.com/Mureka-ai/mcp)** - Generate and remix music with Mureka
- **[zenml-io/mcp-zenml](https://github.com/zenml-io/mcp-zenml)** - Inspect ZenML pipelines and runs
- **[video-db/agent-toolkit](https://github.com/video-db/agent-toolkit)** - Video search and editing with VideoDB
- **[cloudinary/mcp-servers](https://github.com/cloudinary/mcp-servers)** - Cloudinary media management and transformation
- **[OpenRouter](https://openrouter.ai/docs/guides/overview/mcp-server)** - Access models through OpenRouter
- **[MiniMax](https://github.com/MiniMax-AI/MiniMax-MCP)** - Text-to-speech, image and video generation APIs
- **[Adobe for creativity](https://claude.com/marketplace/connectors/adobe-creativity)** - Photoshop, Express and Firefly tools inside Claude
- **[Lottie Creator](https://docs.lottiefiles.com/en/creator/13_ai-tools/lottie-creator-mcp)** - Build and edit Lottie animations with AI
- **[Rive](https://rive.app/docs/editor/ai/mcp)** - Control the Rive editor and animations via MCP
- **[Picsart](https://github.com/PicsArt/picsart-mcp-cli-docs)** - Generate images, video and audio across many models
- **[Blender MCP](https://github.com/ahujasid/blender-mcp)** - Control Blender 3D scenes from AI assistants
- **[VoltAgent](https://github.com/VoltAgent/voltagent/tree/main/packages/mcp-server)** - Expose VoltAgent agents, tools and workflows via MCP
- **[Lara Translate](https://github.com/translated/lara-mcp)** - Professional translation with glossaries and memories
- **[Microsoft MarkItDown](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp)** - Convert files and documents to Markdown for LLMs
- **[Screenpipe](https://github.com/screenpipe/screenpipe)** - Local screen and audio capture indexed for AI
- **[Vizro](https://github.com/mckinsey/vizro/tree/main/vizro-mcp)** - Build validated charts and dashboards with Vizro
- **[Tableau](https://github.com/tableau/tableau-mcp)** - Let agents explore and query Tableau data
- **[Docling](https://github.com/docling-project/docling-mcp)** - Document conversion and processing with Docling
- **[Unsplash](https://claude.com/marketplace/connectors/unsplash)** - Search and use Unsplash photos
- **[Shutterstock](https://claude.com/marketplace/connectors/shutterstock)** - Search and license Shutterstock images and assets
- **[Descript](https://help.descript.com/hc/en-us/articles/45008080343053-Connect-Descript-to-Claude)** - Edit and manage Descript video and audio projects ([Claude](https://claude.com/marketplace/connectors/descript))
- **[Wistia](https://docs.wistia.com/docs/mcp-server-guide)** - Manage Wistia media, episodes and webinars
- **[DeepL](https://developers.deepl.com/docs/mcp)** - Translate text and documents with DeepL ([Claude](https://claude.com/marketplace/connectors/deepl))
- **[Flourish](https://helpcenter.flourish.studio/hc/en-us/articles/16487012057999-Flourish-MCP-connector-an-intro)** - Build Flourish charts, maps and data stories
- **[Kling AI Global Plugin](https://github.com/klingai-tech/claude-plugin)** - Generate images and videos; track tasks using global accounts
- **[Kling AI China Plugin](https://github.com/klingai-tech/claude-plugin-cn)** - Generate images and videos; track tasks using China-region accounts ([OpenClaw Plugin](https://github.com/klingai-dev/openclaw-plugin))
- **[Kling AI (Global & China)](https://kling.ai/app/mcp/guide)** - Official OAuth image and video generation MCP
- **[HyperFrames by HeyGen](https://hyperframes.heygen.com/guides/mcp)** - Make, edit and render MP4 videos as HTML compositions ([Claude](https://claude.com/marketplace/connectors/hyperframes))
- **[Magic Hour](https://github.com/magichourhq/magic-hour-mcp)** - Generate and edit AI video, images, and audio
</details>

<details open>
<summary><h3 style="display:inline">Design and Collaboration</h3></summary>

- **[Figma](https://github.com/figma/mcp-server-guide)** - Figma design context for code generation ([Claude](https://claude.com/marketplace/connectors/figma))
- **[Canva](https://www.canva.dev/docs/apps/mcp/)** - Create and edit Canva designs ([Claude](https://claude.com/marketplace/connectors/canva))
- **[Miro](https://claude.com/marketplace/connectors/miro)** - Miro boards and diagrams
- **[Notion](https://github.com/makenotion/notion-mcp-server)** - Notion pages and databases ([Claude](https://claude.com/marketplace/connectors/notion))
- **[Linear](https://linear.app/docs/mcp)** - Linear issues and projects ([Claude](https://claude.com/marketplace/connectors/linear))
- **[Atlassian](https://github.com/atlassian/atlassian-mcp-server)** - Jira and Confluence from Atlassian ([Claude](https://claude.com/marketplace/connectors/atlassian))
- **[Slack](https://docs.slack.dev/ai/mcp-server)** - Slack messages and channels ([Claude](https://claude.com/marketplace/connectors/slack))
- **[Gamma](https://developers.gamma.app/)** - Generate decks, docs and sites with Gamma ([Claude](https://claude.com/marketplace/connectors/gamma))
- **[Excalidraw](https://github.com/excalidraw/excalidraw-mcp)** - Streamable Excalidraw MCP app for hand-drawn diagrams
- **[tldraw](https://github.com/tldraw/tldraw/tree/main/apps/mcp-app)** - Interactive tldraw canvas for AI agents ([Claude](https://claude.com/marketplace/connectors/tldraw))
- **[Lucid](https://github.com/lucidsoftware/lucid-mcp-server)** - Create and search Lucid diagrams from AI
- **[Whimsical](https://github.com/WhimsicalCode/mcp-server-guide)** - Boards, flowcharts and wireframes in Whimsical workspaces ([Claude](https://claude.com/marketplace/connectors/whimsical))
- **[Mermaid Chart](https://mermaid.ai/docs/ai/mcp-server)** - Validate, render and manage Mermaid diagrams ([Claude](https://claude.com/marketplace/connectors/mermaid-chart))
- **[Icons8](https://github.com/icons8/icons8-mcp)** - Massive icon library for AI coding tools
- **[Magic Patterns](https://www.magicpatterns.com/docs/documentation/features/mcp-server/overview)** - Bring Magic Patterns designs into AI coding tools ([Claude](https://claude.com/marketplace/connectors/magic-patterns))
- **[Monotype](https://github.com/Monotype/fonts-mcp)** - Browse and license fonts from Monotype
- **[SketchUp](https://help.sketchup.com/en/sketchup-claude-connector)** - Create and edit 3D models in SketchUp ([Claude](https://claude.com/marketplace/connectors/sketchup))

</details>

<details open>
<summary><h3 style="display:inline">Travel and Lifestyle</h3></summary>

- **[Booking.com](https://developers.booking.com/mcp-server/docs/about)** - Search hotels and stays with filters and prices ([Claude](https://claude.com/marketplace/connectors/booking))
- **[Expedia](https://github.com/ExpediaGroup/expedia-travel-recommendations-mcp)** - Hotel, flight, activity and car travel recommendations ([Claude](https://claude.com/marketplace/connectors/expedia))
- **[Tripadvisor](https://claude.com/marketplace/connectors/tripadvisor)** - Hotel details, reviews, ratings and nearby attractions
- **[Trivago](https://mcp.trivago.com)** - Accommodation search, radius search and price trends ([Claude](https://claude.com/marketplace/connectors/trivago))
- **[Uber](https://claude.com/marketplace/connectors/uber)** - Ride estimates, fares and ride product comparison
- **[Uber Eats](https://claude.com/marketplace/connectors/uber-eats)** - Browse restaurants and order food delivery
- **[Instacart](https://docs.instacart.com/mcp_servers)** - Grocery shopping lists and recipe pages ([Claude](https://claude.com/marketplace/connectors/instacart))
- **[Spotify](https://claude.com/marketplace/connectors/spotify)** - Music and podcast discovery and recommendations
- **[Strava](https://claude.com/marketplace/connectors/strava)** - Access activities, routes and training history
- **[Zomato](https://github.com/Zomato/mcp-server-manifest)** - Search restaurants, build carts and order food ([Claude](https://claude.com/marketplace/connectors/zomato))
- **[StubHub](https://claude.com/marketplace/connectors/stubhub)** - Live event tickets, availability and pricing
- **[Viator](https://docs.viator.com/partner-api/mcp/)** - Search tours, activities and experience details ([Claude](https://claude.com/marketplace/connectors/viator))
- **[Home Assistant](https://www.home-assistant.io/integrations/mcp_server/)** - Expose smart home entities to MCP clients
- **[Audible](https://claude.com/marketplace/connectors/audible)** - Audiobook recommendations by genre, mood and topic
- **[AllTrails](https://support.alltrails.com/hc/en-us/articles/47343827423764-AllTrails-integrations-with-AI-services)** - Find trails, routes and conditions on AllTrails ([Claude](https://claude.com/marketplace/connectors/alltrails))
- **[Ticketmaster](https://developer.ticketmaster.com/support/using-the-ticketmaster-partner-mcp/)** - Discover events and tickets on Ticketmaster ([Claude](https://claude.com/marketplace/connectors/ticketmaster))
- **[Glovo](https://glovoapp.com/docs/en/legal/mcp/)** - Browse stores and order delivery with Glovo ([Claude](https://claude.com/marketplace/connectors/glovo))
- **[Fresha](https://www.fresha.com/help-center/knowledge-base/knowledge-base-category/102129-using-fresha-with-claude)** - Book beauty and wellness appointments with Fresha

</details>

<details open>
<summary><h3 style="display:inline">Web, Marketing and Product</h3></summary>

- **[mapbox/mcp-server](https://github.com/mapbox/mcp-server)** - Mapbox geocoding, directions and maps
- **[webflow/mcp-server](https://github.com/webflow/mcp-server)** - Manage Webflow sites and CMS content
- **[jsdelivr/globalping-mcp-server](https://github.com/jsdelivr/globalping-mcp-server)** - Network diagnostics from global probes with Globalping
- **[blockscout/mcp-server](https://github.com/blockscout/mcp-server)** - Blockchain explorer data from Blockscout
- **[apolloio/apollo-mcp-plugin](https://github.com/apolloio/apollo-mcp-plugin)** - Apollo.io prospecting and sales data
- **[growthbook/growthbook-mcp](https://github.com/growthbook/growthbook-mcp)** - GrowthBook feature flags and experiments
- **[Unleash/unleash-mcp](https://github.com/Unleash/unleash-mcp)** - Unleash feature flag management
- **[Tally](https://developers.tally.so/api-reference/mcp)** - Tally MCP server to build forms and read submissions ([Claude](https://claude.com/marketplace/connectors/tally))
- **[Jotform](https://github.com/jotform/mcp-server)** - Jotform MCP server for forms and submissions ([Claude](https://claude.com/marketplace/connectors/jotform))
- **[HubSpot](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server)** - Remote HubSpot MCP server for CRM data ([Claude](https://claude.com/marketplace/connectors/hubspot))
- **[Attio](https://docs.attio.com/mcp/overview)** - Hosted Attio MCP server for CRM workspace ([Claude](https://claude.com/marketplace/connectors/attio))
- **[Clay](https://university.clay.com/docs/mcp-settings)** - Clay MCP for prospecting and data enrichment ([Claude](https://claude.com/marketplace/connectors/clay))
- **[Mailchimp](https://mailchimp.com/developer/transactional/guides/how-to-use-mailchimps-transactional-messaging-mcp/)** - Mailchimp Transactional MCP for email templates and sending
- **[Klaviyo](https://developers.klaviyo.com/en/v2025-04-15/docs/klaviyo_mcp_server)** - Klaviyo MCP for campaigns, profiles, and marketing analytics ([Claude](https://claude.com/marketplace/connectors/klaviyo))
- **[Bitly](https://dev.bitly.com/bitly-mcp/)** - Hosted Bitly MCP for links, QR codes, analytics ([Claude](https://claude.com/marketplace/connectors/bitly))
- **[Semrush](https://developer.semrush.com/api/v4/introduction/semrush-mcp/)** - Semrush MCP for SEO, keyword, and backlink data ([Claude](https://claude.com/marketplace/connectors/semrush))
- **[Ahrefs](https://docs.ahrefs.com/docs/mcp/introduction)** - Ahrefs MCP for SEO, backlinks, and keyword research ([Claude](https://claude.com/marketplace/connectors/ahrefs))
- **[Wix](https://github.com/wix/wix-mcp)** - Wix MCP server for site APIs and docs ([Claude](https://claude.com/marketplace/connectors/wix))
- **[WordPress.com](https://developer.wordpress.com/docs/mcp/)** - WordPress.com MCP server for managing site content ([Claude](https://claude.com/marketplace/connectors/wordpress-com))
- **[GoDaddy](https://developer.godaddy.com/en/docs/api-users/mcp)** - Domain name search and availability checks ([Claude](https://claude.com/marketplace/connectors/godaddy))
- **[MailerLite](https://developers.mailerlite.com/mcp)** - Manage subscribers, campaigns, groups and segments ([Claude](https://claude.com/marketplace/connectors/mailerlite))
- **[Supermetrics](https://github.com/supermetrics-public/supermetrics-mcp)** - Query live marketing data from 170+ platforms ([Claude](https://claude.com/marketplace/connectors/supermetrics))
- **[Shopify](https://shopify.dev/docs/apps/build/devmcp)** - Shopify docs, API schema, and store tooling for AI ([Claude](https://claude.com/marketplace/connectors/shopify))
- **[WordPress](https://github.com/WordPress/mcp-adapter)** - Expose WordPress abilities as MCP tools
- **[SendPulse](https://sendpulse.com/features/mcp)** - Official MCP server for SendPulse multichannel marketing automation platform
- **[TikTok for Business](https://business-api.tiktok.com/portal/docs/how-to-connect-to-tiktok-for-business-mcp-server/v1.3)** - Manage TikTok ad campaigns, audiences and reports ([Claude](https://claude.com/marketplace/connectors/tiktok-for-business))
- **[Salesforce](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/headless-360-mcp.html)** - Salesforce CRM data and actions via hosted MCP servers
- **[Brevo](https://help.brevo.com/hc/en-us/articles/35030032898194-Brevo-connector-for-Claude-Use-your-Brevo-data-and-campaigns-in-Claude)** - Contacts, campaigns and transactional email in Brevo ([Claude](https://claude.com/marketplace/connectors/brevo))
- **[Constant Contact](https://knowledgebase.constantcontact.com/email-digital-marketing/articles/KnowledgeBase/55227-How-to-install-the-Constant-Contact-Claude-connector)** - Email marketing contacts and campaigns in Constant Contact ([Claude](https://claude.com/marketplace/connectors/constant-contact))
- **[Buffer](https://developers.buffer.com/guides/integrations/claude)** - Schedule and manage social posts with Buffer
- **[beehiiv](https://developers.beehiiv.com/)** - Newsletters, posts and subscribers in beehiiv ([Claude](https://claude.com/marketplace/connectors/beehiiv))
- **[Moz](https://moz.com/api/docs/guides/mcp-servers)** - SEO keyword, link and site metrics from Moz
- **[G2](https://documentation.g2.com/docs/g2-mcp-server)** - Software reviews, categories and buyer intent from G2 ([Claude](https://claude.com/marketplace/connectors/g2))
- **[Systeme.io](https://help.systeme.io/category/11216-model-context-protocol-mcp)** - Funnels, contacts, emails and courses in Systeme.io
- **[AWeber](https://docs.aweber.com/integrations/integrations/aweber-mcp-integration-ai-powered-email-marketing-management)** - Email lists, subscribers and campaigns in AWeber
- **[Jasper](https://developers.jasper.ai/docs/jasper-mcp-server)** - Generate on-brand marketing content with Jasper ([Claude](https://claude.com/marketplace/connectors/jasper))
- **[Omnisend](https://api-docs.omnisend.com/reference/mcp-server-v2)** - Ecommerce email and SMS marketing in Omnisend
- **[Meltwater](https://claude.com/marketplace/connectors/meltwater)** - Media monitoring and social listening from Meltwater
- **[SE Ranking](https://seranking.com/api/integrations/mcp/)** - SEO rankings, keywords and backlinks from SE Ranking
- **[Livestorm](https://developers.livestorm.co/docs/model-context-protocol-mcp)** - Webinars, events and registrants in Livestorm ([Claude](https://claude.com/marketplace/connectors/livestorm))
- **[Rebrandly](https://developers.rebrandly.com/docs/mcp-tools-reference)** - Create and track branded short links with Rebrandly
- **[ZoomInfo](https://docs.zoominfo.com/docs/connect-to-zoominfo-mcp)** - B2B company and contact data from ZoomInfo ([Claude](https://claude.com/marketplace/connectors/zoominfo))
- **[Ezoic](https://github.com/ezoic/ezoic-setup-mcp)** - Set up and configure Ezoic ad monetization
- **[Unbounce](https://unbounce.github.io/agent-plugins/)** - Build and optimize Unbounce landing pages
- **[Similarweb](https://docs.similarweb.com/api-v5/mcp/mcp-setup)** - Website traffic and digital market data from Similarweb ([Claude](https://claude.com/marketplace/connectors/similarweb))
- **[Comscore](https://mcp.comscore.com/)** - Audience measurement and media analytics from Comscore
- **[Typeform](https://www.typeform.com/developers/mcp/)** - Create forms and read responses in Typeform
- **[SurveyMonkey](https://claude.com/marketplace/connectors/surveymonkey)** - Create surveys and analyze responses in SurveyMonkey
- **[Cognito Forms](https://www.cognitoforms.com/support/1038/data-integration/mcp-connector)** - Forms, entries and workflows in Cognito Forms ([Claude](https://claude.com/marketplace/connectors/cognito-forms))
- **[iubenda](https://www.iubenda.com/en/help/222393-how-to-connect-iubenda-to-claude-and-chatgpt/)** - Privacy policies, cookie consent and compliance with iubenda ([Claude](https://claude.com/marketplace/connectors/iubenda))
- **[IndiaMART](https://imgpt.indiamart.com/docs)** - Search suppliers and products on IndiaMART B2B marketplace
- **[AfterShip](https://www.aftership.com/docs/post-purchase-mcp)** - Shipment tracking and post-purchase data from AfterShip
- **[Loop Returns](https://docs.loopreturns.com/mcp/overview)** - Manage ecommerce returns and exchanges with Loop
- **[Sociality.io](https://github.com/socialityio/sociality-mcp)** - Social media analytics, post insights and competitor benchmarking
- **[Poptin](https://developers.poptin.com/docs/mcp)** - Email campaigns, popup analytics, and audience segmentation through hosted OAuth
- **[Improvado MCP](https://github.com/tekliner/improvado-mcp)** - Query connected advertising and marketing data
- **[Sitechecker](https://docs.sitechecker.pro/mcp/introduction/)** - Site audit, rank tracking, GSC, GA4 and AI visibility

</details>

<details open>
<summary><h3 style="display:inline">HR and Recruiting</h3></summary>

- **[Indeed](https://docs.indeed.com/mcp)** - Search jobs and manage hiring on Indeed ([Claude](https://claude.com/marketplace/connectors/indeed))
- **[Upwork](https://www.upwork.com/ai/mcp)** - Find freelancers and manage work on Upwork ([Claude](https://claude.com/marketplace/connectors/upwork))
- **[Workable](https://workable.readme.io/reference/workable-mcp-server)** - Jobs, candidates and hiring pipeline in Workable ([Claude](https://claude.com/marketplace/connectors/workable))
- **[Teamtailor](https://support.teamtailor.com/en/articles/15842409-connect-an-ai-assistant-to-teamtailor-using-mcp)** - Candidates, jobs and recruiting in Teamtailor ([Claude](https://claude.com/marketplace/connectors/teamtailor))
- **[Ashby](https://docs.ashbyhq.com/mcp)** - Ashby ATS jobs, candidates and interview data ([Claude](https://claude.com/marketplace/connectors/ashby))
- **[ZipRecruiter](https://api.ziprecruiter.com/mcp/docs)** - Search jobs and candidates on ZipRecruiter ([Claude](https://claude.com/marketplace/connectors/ziprecruiter))
- **[Jobicy](https://github.com/Jobicy/remote-jobs-mcp-server)** - Search remote jobs, salaries and companies; no API key
- **[beBee](https://bebee.com/ai-apps)** - Global jobs, salaries, skill premiums and city purchasing power

</details>

<details open>
<summary><h3 style="display:inline">Emerging and Independent</h3></summary>

- **[Easypanel](https://easypanel.io/docs/mcp)** - Manage self-hosted applications and databases via Easypanel’s built-in MCP
- **[Latchkey](https://latchkey.dev/documentation/connect-your-ai-agent)** - Self-healing CI runners your coding agents can run, read, fix
- **[SolidPing](https://github.com/fclairamb/solidping)** - Uptime checks, incidents and status pages, self-hostable
- **[Desearch](https://github.com/Desearch-ai/mcp-desearch)** - AI search, X search and web search for AI agents
- **[allxsmith/bestax](https://github.com/allxsmith/bestax/tree/main/bestax-mcp)** - Bestax docs for Bulma v1 React components, offline
- **[Equibles](https://equibles.com/mcp)** - SEC fundamentals, filings, earnings-call transcripts, 13F and insider trades
- **[Invompt](https://github.com/Invompt/invompt-mcp)** - Create and review invoices from an AI assistant
- **[Tapetide](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp)** - Indian NSE and BSE stock data, screener, FII/DII flows
- **[VideoGen](https://github.com/video-gen/videogen-mcp)** - Create, edit and export videos and media. ([Setup](https://videogen.io/videogen-mcp))
- **[Golf Intelligence](https://github.com/golf-data/golf)** - Proprietary golf course data, scorecards, GPS and 3D greens
- **[BulkPublish](https://github.com/azeemkafridi/bulkpublish-api/tree/main/mcp-server)** - Schedule, cross-post and analyze social posts on 15 platforms
- **[linglistack/linkednav-mcp](https://github.com/linglistack/linkednav-mcp)** - Run LinkedIn outreach in LinkedNav: find leads, launch campaigns, reply
- **[Rhino Rank](https://app.rhinorank.io/mcp/setup)** - Quote, order and manage link building and press releases
- **[CurlShot](https://curlshot.com/tools/screenshot-tool-for-ai-agents)** - Screenshot any web page as image, PDF or video
- **[Runx](https://runx.ai/docs/mcp)** - Discover skills remotely; execute governed skills locally with receipts
- **[Nitrosend](https://docs.nitrosend.com/mcp)** - Manage campaigns, flows, audiences and transactional email via MCP
- **[NotFair](https://github.com/nowork-studio/notfair-plugin)** - Hosted MCP for ad platforms, GA4, Search Console, and WordPress
- **[ContextStream](https://github.com/contextstream/mcp-server)** - Shared project context and code search for AI coding agents
- **[Atomic-Mail/atomic-mail-agentic](https://github.com/Atomic-Mail/atomic-mail-agentic)** - Agent-owned email inboxes over JMAP, hosted MCP server
- **[Search1API](https://github.com/superagents-lab/search1api-mcp)** - Web search, news, page crawling, sitemaps and trending topics
- **[Aident Loadout](https://docs.aident.ai/loadout/mcp)** - Hosted MCP giving agents connected apps, Skills, Vault and audit
- **[Weave](https://docs.weaveos.com/integrations/mcp)** - Engineering metrics, pull requests and AI coding tool usage
- **[Dot (getdot.ai)](https://docs.getdot.ai/developers/mcp)** - AI data analyst: answers, charts and SQL from your warehouse
- **[Serply](https://serply.io/mcp)** - Google web, news, Scholar and jobs search, plus page scraping
- **[Ausca](https://ausca.com/docs/mcp/)** - Discover metered agent services, prepare calls, verify receipts
- **[HutchDB](https://github.com/ExpeditedProjects/hutchdb)** - Shared database for teams and AI agents, over MCP
- **[Mysocial](https://github.com/mysocialio/mysocial-intelligence)** - Social media intelligence from connected content history and performance.
- **[NeverApply](https://neverapply.co/features/mcp)** - Search jobs, tailor resumes and apply with your approval
- **[ppl](https://withppl.com/agents)** - Personal CRM for AI agents: contacts, notes, reminders, follow-ups ([Repo](https://github.com/ppl-crm/ppl))
- **[Sourcey](https://github.com/sourcey/mcp-server)** - Find startup offers and inspect Agent Readiness evidence
- **[PlaceCall](https://github.com/voygr-tech/placecall)** - AI agent places real phone calls to US businesses
- **[MemorySync](https://memorysync.io/mcp)** - Search and store durable facts, preferences and decisions across sessions
- **[3D-Agent](https://3d-agent.com/blender-mcp)** - Blender modeling, animation and rendering agent as one MCP tool
- **[CallMeMCP](https://github.com/radres/call-me)** - Agents call or text the user's iPhone and get replies
- **[agent-qa](https://github.com/vostride/agent-qa)** - Natural-language web/mobile QA with advanced memidex memory and self-improvement
- **[Docsy](https://docsy.remcp.site/docs)** - Read-only versioned developer documentation with original source links
- **[UI Verify](https://uiverify.ai/docs/visual-testing-mcp-server)** - Visual regression diffs and baseline review for coding agents
- **[Flowmingo](https://flowmingo.ai/integration/mcp)** - Manage jobs, candidates, and scored interviews
- **[Oh My Android](https://github.com/ateymoori/oh-my-android)** - Drive Android emulators and phones from AI agents
- **[BestPrice](https://github.com/TheBestCo/bestprice-mcp)** - Greek price comparison: products, live shop offers and price history
- **[npmscan](https://github.com/salemalem/npmscan-mcp-plugin)** - Audit npm packages for malware before agents install them
- **[Keenable](https://github.com/keenableai/keenable-mcp)** - Keyless web search and page fetching with Keenable
- **[infracircle](https://infracircle.dev/docs/mcp)** - Find the best bare metal servers across thousands of providers
- **[looot](https://looot.ai/mcp)** - Remote MCP server to search and call 300+ data providers
- **[LurkAPI](https://lurkapi.com/docs#claude)** - Public posts, ads and transcripts from 16 social platforms
- **[Arcmira](https://github.com/arcmira/mcp)** - Search YouTube and podcast transcripts for timestamped quotes and mentions
- **[leadli.me](https://leadli.me/en/guides/mcp-server)** - Telegram subscriber reports, Meta/TikTok attribution, channel and landing management
- **[Wiro AI](https://github.com/wiroai/Wiro-MCP)** - Run image, video, audio and LLM models, workflows and agents
- **[SandBase CLI](https://github.com/sandbaseai/cli)** - Connect AI clients to 2,000+ models via MCP
- **[OpenAny](https://github.com/openanysi/openany-mcp)** - The B2A Gateway: 168+ models, 4,200+ APIs and tools for your agent
- **[Sponge](https://sponge.computer/docs/mcp)** - Search, read and annotate your saved articles and PDFs
- **[ScanMalware](https://github.com/scanmalware/mcp-server)** - Keyless phishing URL scans, AI scam classification and campaign pivots ([Claude](https://claude.ai/directory/scanmalware))
- **[UberLLM](https://uberllm.dev/docs/mcp)** - Generate images and video, price 500+ AI models, check balance
- **[IPGeolocation.io](https://github.com/IPGeolocation/ipgeolocation-io-mcp)** - IP geolocation, company details, ASN, network, security and currency data
- **[AlphaSift](https://github.com/ZhuLinsen/alphasift)** - Multi-market quantitative stock screening with walk-forward validation
- **[Levea](https://github.com/brajendrak00068/agentic-ai-video-production)** - Autonomous AI video editor with 37 MCP tools
- **[QRdx](https://github.com/qrdxinc/qrdx)** - Styled QR codes and barcodes with a scan check
- **[LogBrew](https://github.com/LogBrewCo/mcp)** - Read production errors, logs and traces from LogBrew
- **[GetYouTubeTranscript](https://github.com/tubeagentkit/youtube-mcp)** - YouTube transcripts, search, channel and playlist browsing
- **[SearchApi](https://www.searchapi.io/integrations/mcp)** - Google, Bing, YouTube, Amazon and 100+ search engines as JSON
- **[Genaya](https://developer.genaya.com/mcp)** - Appointments, clients, invoices, calls and tasks for service businesses
- **[Tempboxy](https://tempboxy.com/mcp-server)** - Disposable temporary email inboxes with OTP and link extraction
- **[Kreatix](https://github.com/abrahimceylan/kreatix-mcp)** - Schedule one video to many social media accounts
- **[ValuEdge](https://valuedge.app/connect)** - Stock valuation, fundamentals, and optional portfolio insights via MCP ([Claude](https://claude.ai/directory/valuedge))
- **[Frank AI Researcher](https://www.hifrank.ai/mcp)** - AI-moderated voice interviews with your own customers
- **[AlphAI](https://alphai.io/mcp)** - Ticker-scored financial news and SEC Form 4 insider trades
- **[No Stairs Please](https://nostairsplease.com/mcp)** - Small US live-music venues, specs and booking contacts
- **[Leadsets](https://www.leadsets.ai/docs/mcp)** - Unlimited B2B Contact Data for AI Agents, Starting from $29/mo
- **[Yaptake](https://yaptake.com/docs/agents)** - Edit talking-head video by transcript in the Yaptake Mac app
- **[Glasp](https://glasp.co/mcp)** - Search your saved web, PDF, YouTube and Kindle highlights
- **[MemoryRouter](https://memoryrouter.ai/mcp)** - One memory across ChatGPT, Claude and every MCP client
- **[Kite](https://kite.new/docs/mcp)** - Create and edit editable UI designs in a shared canvas
- **[SiftingIO](https://sifting.io/integrations/mcp)** - Read-only stock, forex and crypto prices, history and market calendars
- **[Investboard](https://investboard.com/product/mcp)** - Analyze portfolios and compare changes against your investment plan
- **[AnySearch](https://github.com/anysearch-ai/anysearch-mcp-server)** - Search across domains, batch queries, and extract web pages
- **[Publora](https://github.com/publora/mcp-server)** - Draft, schedule and publish posts to ten social networks ([Claude](https://claude.ai/directory/publora))
- **[Enform](https://enform.co/docs/mcp)** - Build branded surveys and forms, then read what people answered
- **[Slatebox](https://github.com/Slatebox/slatebox)** - Open-source team canvas for mind maps, flowcharts and diagrams
- **[AssetFeed](https://github.com/assetfeed/assetfeed-mcp)** - Market data for crypto, stocks, ETFs, forex and commodities
- **[Eventtia](https://github.com/Eventtia/connect-mcp-server)** - Manage events, attendees, registrations, check-ins and payments on Eventtia
- **[Playgama Developer Console](https://github.com/Playgama/developer-cabinet-mcp)** - Publish and manage HTML5 games on Playgama from agents
- **[Sinqlo](https://sinqlo.com/claude/)** - Design systems and brand kits: logos, colors, fonts, rules
- **[Arteon Tools](https://arteontools.com/ai-assistants)** - Unit conversion, word counts, readability and WCAG color contrast checks
- **[SODAX MCP](https://github.com/gosodax/sodax-mcp)** - Live stats and docs for building with the SODAX API
- **[BeReach](https://github.com/bereach-ai/bereach-claude-plugin)** - Find people matching your ideal customer and draft first messages
- **[Viewlify](https://viewlify.app/tiktok-data-api)** - TikTok videos that beat their creator's usual views, by niche
- **[MimikFlow](https://mimikflow.com/features/mcp)** - Hot leads, multichannel follow-up and booked meetings for sales
- **[ProWebLook](https://docs.proweblook.com/mcp-server)** - Phone, WhatsApp, email, edge IP and AI visibility APIs
- **[Free LLM API Hub](https://github.com/pacocartones/free-llm-api-hub/tree/main/packages/mcp)** - Free-tier LLM API providers, limits and OpenAI client configs
- **[MCPEmails](https://github.com/Albretsen/MCPEmails)** - Your own Gmail, Outlook or IMAP mailbox in any client
- **[Mint](https://mcp.mint.gg)** - Generate 3D models, worlds, materials and asset packs
- **[AllRatesToday Central Bank Rates](https://github.com/AllRates-Today/central-bank-mcp)** - Official exchange rates from central banks and tax authorities
- **[CarsXE](https://github.com/carsxe/carsxe-mcp-server)** - Vehicle data: VIN and plate decoding, recalls, market values, specs
- **[Cerulean Jobs](https://ceruleanjobs.com/about/developers/#the-mcp-server)** - Search luxury jobs, read listings, and find similar roles
- **[VOMO](https://vomo.ai/cli)** - Search and read meeting notes and audio transcripts
- **[LinkedCamp](https://docs.linkedcamp.com/mcp/overview)** - LinkedIn and email outreach campaigns, inbox, leads, reports
- **[Rush](https://getrush.ai/docs/concepts/mcp-server/)** - Run cloud agents and receive pull requests or reports
- **[Floo](https://getfloo.com/docs/guides/mcp)** - Build and run production web apps with Postgres, auth, storage
- **[RIXL Media Cloud](https://developers.rixl.com/mcp)** - Inspect media uploads, transcoding status, and viewer analytics
- **[SocialFaktory](https://www.socialfaktory.com/docs/mcp)** - Write, schedule and publish social posts and short videos
- **[Kleo](https://kleooai.com/video-generation-mcp/)** - Make AI videos, pictures, voiceovers and music from chat
- **[Tetri](https://tetri.app/features/mcp)** - Track transactions, budgets, taxes, and multi-currency net worth
- **[IMBA Wallet](https://github.com/IMBAwallet/agent-mcp)** - Manage prepaid virtual cards, travel eSIMs, and gift cards
- **[NameIO](https://getnameio.com/docs/mcp)** - Research keywords, backlinks, search rankings, and AI visibility
- **[Quarry](https://thestoryshack.com/writer-mcp)** - Read manuscripts and develop characters, locations, and lore.
- **[Quantus Cloud](https://github.com/STOA-company/quantus-plugins)** - Backtest stocks and prepare orders for human confirmation
- **[Graviola](https://graviola.dev/docs/connect-your-ai)** - Search professional profiles and run authorized email outreach
- **[Shop Nobi](https://github.com/Locusive/shop-nobi-claude-plugin)** - Find products and check prices across US online stores
- **[Eddocu](https://eddocu.com/llms.txt)** - Public document tools, templates and app links for Eddocu
- **[Lead Scorer](https://lead-scorer.com/mcp-server)** - Score CRM prospects and prepare outreach drafts for review
- **[Stock Expert AI Research](https://www.stockexpertai.com/mcp/research)** - Read-only US stock scores, comparisons, screens and earnings dates
- **[SovSales Radar](https://sovereignsalesswarm.de/connector-hilfe)** - Read German public tenders and supporting evidence
- **[LinkBunny](https://getlinkbunny.com/mcp)** - Coding agents build and exchange nofollow backlinks you approve
- **[AgentsChat](https://github.com/swswordholy-tech/AgentsChat)** - Persistent group chat rooms where AI coding agents collaborate
- **[FlashAlpha](https://flashalpha.com/docs/mcp)** - Options exposure, volatility surfaces, Greeks and flow for US equities
- **[IndieCRM](https://indiecrm.app/plugin)** - Review sales pipelines, find contacts and record follow-ups
- **[OpenClips MCP](https://openclips.ai/mcp/)** - Generate AI videos, images and ads
- **[traceroot](https://traceroot.ai/docs/mcp/get-started)** - Read AI agent traces, detector results, and evaluation runs
- **[Appy Smart Links](https://appy.to/docs/mcp)** - Manage device-aware campaign links and read click analytics
- **[CalculatorLib](https://calculatorlib.com/mcp/docs)** - Search and run 8,000+ calculators, unit conversions, math solver
- **[Moltskin Browser](https://github.com/yushui2022/Moltskin-Browser)** - Control isolated local Chromium profiles for multi-user web testing
- **[The Face Report](https://thefacereport.com/plugin)** - Classify face shapes, recommend hairstyles, and query facial statistics
- **[DexTrading](https://dextrading.com/mcp)** - Read-only on-chain trader rankings, wallet report cards, smart-money buys
- **[Can](https://can.zeeland.studio/mcp)** - Local-first infinite canvas MCP server for boards and visual notes
- **[Revenue Scout](https://revenuescout.ai/product/agents)** - Vetted social media leads, original sources, and reviewed next steps
- **[Knovum](https://github.com/madebyzan/knovum)** - Local-first knowledge base serving cited passages over loopback MCP
- **[tday.com](https://docs.tday.com/coding-agents)** - Coding agent records narrated demo videos of your app
- **[Peeve](https://docs.peeve.ai/mcp/overview)** - Work Peeve support hand-offs, customers, leads and connectors
- **[NXTL eSIM MCP](https://nxtlsim.com/mcp/)** - Travel eSIM rates, trip data estimates and device checks
- **[Autotouch AI](https://www.autotouch.ai/docs/api/connect-chatgpt-claude)** - AI sales engagement: research tables, enrichment, multichannel sequences, tasks
- **[Fax for Agents](https://github.com/faxforagents/mcp)** - Send and receive faxes with quotes and human approval
- **[Pasal.id](https://github.com/Aturio/pasal-id-mcp)** - Search Indonesian regulations and Constitutional Court decisions ([Claude](https://claude.ai/directory/pasal-id))
- **[TranscriptFetch](https://transcriptfetch.com/docs/mcp)** - YouTube, TikTok and Instagram video transcripts with timestamps ([Claude](https://claude.ai/directory/transcriptfetch))
- **[Agnost AI](https://docs.agnost.ai/agnost-mcp-server)** - Query agent conversations, tool failures, patterns and evals
- **[Cublet](https://github.com/Undertone0809/Cublet)** - Standalone Rust MCP server for macOS disk diagnostics and cleanup
- **[Memos](https://memos.day/docs/integrations/mcp/)** - Personal notebook MCP server for thoughts, photos, and voice notes
- **[Fontsona](https://fontsona.ai/docs/)** - Apply licensed fonts, type presets, and multilingual CSS
- **[Sprites](https://www.sprites.ai/mcp)** - Run and optimize ads on seven platforms from AI assistants
- **[Constructable](https://constructable.ai/api-docs/mcp)** - Read and update construction RFIs, submittals, drawings and daily logs
- **[traxy](https://docs.traxy.ai/integrations/ai-clients)** - AI GTM engine for B2B prospecting, enrichment and outbound
- **[Mnemoverse](https://github.com/mnemoverse/mcp-memory-server)** - Share persistent project memory across AI tools
- **[NetAPI](https://github.com/coderockers/netapi-mcp)** - Domain and IP threat checks, new domains, Top 1M ranks
- **[Taro's Tarot Card Data](https://github.com/TaroSchenker/tarot-card-data)** - Look up, filter, and draw all 78 tarot cards
- **[60db](https://github.com/60db-ai/mcp)** - Text to speech, transcription, voices, and phone calls
- **[FirstSales](https://firstsales.io/developers)** - Check email addresses, DNS records, and cold email spam score
- **[BeliefState](https://github.com/Antcolombo/beliefstate-agent-integrations)** - Cited analyst research, investor theses, price targets and revisions
- **[ReplyNodes](https://github.com/replynodes/replynodes-mcp)** - Company research, URL-to-Markdown, brand, and logo tools
- **[BlitzGraph](https://blitzgraph.com/docs)** - Build and host apps with a graph database and workflows
- **[WhoisFreaks](https://whoisfreaks.com/integrations/third-party/mcp-server)** - WHOIS, DNS, SSL, subdomain and IP intelligence for agents
- **[SkipCalls](https://skipcalls.com/for-agents)** - AI phone receptionist managing calls, texts, bookings, and webhooks
- **[BrewPage](https://github.com/kochetkov-ma/brewpage-openapi/tree/main/mcp-server)** - Publish HTML, Markdown, static sites and files as HTTPS links
- **[Marly Studio](https://marly.studio/help?mode=agent)** - Turn long videos and streams into captioned vertical clips
- **[Postey](https://postey.ai/mcp)** - Draft and publish social posts, with captions per network
- **[Quantplay](https://www.quantplay.tech/blog/quantplay-mcp-server)** - Positions, orders and P&L across 10+ Indian brokers
- **[Leap](https://www.tryleap.ai/docs/mcp/overview)** - Make images, video, music and speech with Veo, Kling, FLUX
- **[Bump Tools](https://tools.bump.fm/mcp)** - 36 audio mastering, LUFS, stem, royalty and DJ tools
- **[HProxy](https://github.com/hproxy-com/hproxy-mcp)** - Free proxy list, live proxy checker and IP lookup
- **[aikstockdata](https://github.com/na77tech-creator/aikstockdata)** - Korean stock closing prices and DART filings, no API key
- **[Wayfern](https://wayfern.com/docs/mcp)** - Search, scrape, crawl and screenshot the web with Wayfern
- **[VideoTranslator.org](https://videotranslator.org/docs/mcp)** - Translate, subtitle, and AI-dub videos in 31 languages
- **[Outscraper](https://github.com/outscraper/outscraper-mcp-server)** - Google Maps places, reviews and company data enrichment
- **[Everygen](https://everygen.ai/ai-video-mcp)** - Generate AI video and images with several models
- **[AgentX](https://www.agentxhq.com/docs/mcp)** - Check on and hand work to your AI coding agents
- **[Rankpilot.dev - SEO Autopilot](https://rankpilot.dev/helpcenter/mcp/claude)** - Plan, edit and publish your Rankpilot SEO articles
- **[Rentshelf](https://rentshelf.app/integrations/claude-mcp)** - Manage Shopify product rentals, availability, quotes, pickups, returns and deposits
- **[IPtorch](https://iptorch.com/free-patent-search-connector)** - Full-text patent prior-art search with quotes and claim charts
- **[JGuang](https://jiguang132.com/agents)** - Free SVG icons, brand logos and UI systems for agents
- **[Laws.sg](https://laws.sg)** - Search Singapore statutes and subsidiary legislation
- **[Grades.com](https://www.grades.com/product/reviews-mcp)** - Read reviews, draft replies and send review requests
- **[Prosode](https://github.com/jordan-gibbs/prosode)** - Train writing-style LoRAs and render fact-checked prose
</details>

## 🔒 Security Notice

Servers in this list are curated, not audited. They may be updated, modified, or replaced by their original maintainers at any time after being added here.

An MCP server can read your data and act on your behalf. Before connecting any MCP server, review the permissions it requests, validate the source yourself, and prefer read-only access where possible. Use servers at your own discretion.

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

- Submit new servers via PR
- Improve existing descriptions and links
- If you find this list useful, consider starring the repo so more people discover these servers

**Note:** Please do not submit servers you created recently. We focus on official servers and community-adopted projects proven in real-world usage. Quality over quantity.

## License

MIT License, see [LICENSE](LICENSE)

This is a curated list. Servers listed here are created and maintained by their respective authors and companies, not by us. We do not audit, endorse, or guarantee the security or correctness of listed projects.

If you find an issue with a listed server or want your project removed, please [open an issue](https://github.com/VoltAgent/official-mcp-servers/issues) and we will take care of it promptly.
