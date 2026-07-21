# awesome-ng-mcp

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Link check](https://img.shields.io/badge/link%20check-weekly-blue?logo=githubactions)](.github/workflows/link-check.yml)

Verified MCP tools for Angular and .NET full-stack development.

This list focuses on practical tools for Angular, TypeScript, .NET, SQL Server,
PostgreSQL, Azure, GitHub, Azure DevOps, Docker, and frontend testing. It is
deliberately smaller than a general MCP directory.

## What is MCP?

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) lets AI
applications connect to tools and data sources through a standard interface. An
MCP server can expose project analysis, database operations, browser control,
cloud resources, or documentation search to an MCP-compatible client.

Those capabilities can cross important trust boundaries. A local MCP process
may still send code or queries to a remote service, and a server may be able to
modify data or execute commands.

## Contents

- [Start here](#start-here)
- [Using this list](#using-this-list)
- [Angular](#angular)
- [TypeScript and JavaScript](#typescript-and-javascript)
- [.NET and ASP.NET Core](#net-and-aspnet-core)
- [SQL Server and PostgreSQL](#sql-server-and-postgresql)
- [Azure](#azure)
- [GitHub and Azure DevOps](#github-and-azure-devops)
- [Browser automation and testing](#browser-automation-and-testing)
- [Docker and infrastructure](#docker-and-infrastructure)
- [Documentation and knowledge](#documentation-and-knowledge)
- [Security and PII](#security-and-pii)
- [MCP clients, SDKs and development tools](#mcp-clients-sdks-and-development-tools)
- [Security guidance](#security-guidance)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

## Start here

These are useful starting points for the target stack, not a popularity ranking.
They were selected for direct relevance, clear documentation, active
maintenance, practical utility, and documented security controls or boundaries.

- **Angular development:** [Angular CLI MCP Server](#angular)
- **SQL data access:** [SQL MCP Server](#sql-server-and-postgresql)
- **Azure resources:** [Azure MCP Server](#azure)
- **Source control:** [GitHub MCP Server](#github-and-azure-devops)
- **Delivery workflow:** [Azure DevOps MCP Server](#github-and-azure-devops)
- **Frontend testing:** [Playwright MCP](#browser-automation-and-testing)
- **Microsoft documentation:** [Microsoft Learn MCP Server](#documentation-and-knowledge)
- **MCP development:** [MCP Inspector](#mcp-clients-sdks-and-development-tools)

## Using this list

Every entry was checked against an official product page or owner-controlled
repository on 2026-07-21. Verification is point-in-time, not a security audit.
See the [research log](docs/research-log.md) for accepted, rejected, and deferred
resources.

Entries use no more than four labels:

```markdown
- [Name](URL) — Factual description. `Official` `Local` `Write access`
```

- `Official` means the product owner publishes the integration; it does not
  mean endorsement by the MCP project.
- `Community` means an independent project, including a vendor integration that
  is not maintained by the underlying platform.
- `Local` and `Remote` describe where the MCP server can run, not necessarily
  where models, analysis, or data storage operate.
- `Read-only` and `Write access` describe the documented tool surface. Database,
  cloud, and host permissions can restrict it further.

## Angular

- [Angular CLI MCP Server](https://angular.dev/ai/mcp) — Searches current Angular
  documentation, inspects workspaces, serves best practices, controls the
  development server, plans migrations, and runs configured Angular targets.
  MIT-licensed. `Official` `Local` `Write access`

<details>
<summary>Angular CLI access warning</summary>

`run_target` can execute configured build, test, end-to-end, and deployment
targets. Treat project scripts as executable code. The documented `--read-only`
and `--local-only` options reduce the exposed tool set but do not make an
untrusted workspace safe.

</details>

## TypeScript and JavaScript

- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
  — Implements MCP clients and servers for TypeScript, including tools,
  resources, prompts, stdio, and Streamable HTTP across Node.js, Bun, and Deno.
  The repository is transitioning from MIT to Apache-2.0 licensing; verify the
  license for the version used. `Official` `Local` `Remote`

## .NET and ASP.NET Core

- [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) — Implements
  MCP clients and servers for .NET, with hosting and dependency-injection
  support plus ASP.NET Core Streamable HTTP endpoints. Apache-2.0 licensed.
  `Official` `Local` `Remote`

## SQL Server and PostgreSQL

- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) —
  Exposes configuration-defined tools over SQL Server, PostgreSQL, and other
  databases; tools can use prepared statements or explicitly enabled dynamic
  SQL. Apache-2.0 licensed. `Official` `Local` `Remote` `Write access`
- [Neon MCP Server](https://github.com/neondatabase/mcp-server-neon) — Executes
  SQL, inspects schemas and query plans, and manages Neon projects, branches,
  databases, and migrations. A documented read-only grant is available, but
  write and resource-management tools are enabled otherwise. MIT-licensed.
  `Official` `Local` `Remote` `Write access`
- [pgEdge Postgres MCP Server](https://github.com/pgEdge/pgedge-postgres-mcp) —
  Exposes PostgreSQL schema metadata and queries with configurable per-database
  read-only enforcement. The project identifies itself as prerelease and not
  ready for production without testing. PostgreSQL-licensed. `Community`
  `Local` `Remote` `Write access`
- [SQL MCP Server](https://learn.microsoft.com/en-us/sql/mcp/) — Uses Microsoft
  Data API builder to expose typed SQL Server and PostgreSQL entity tools for
  schema description, CRUD, aggregation, and configured stored procedures.
  Entity permissions and database credentials determine effective access.
  MIT-licensed. `Official` `Local` `Remote` `Write access`

<details>
<summary>Database access warning</summary>

None of the entries tagged `Write access` should be assumed safe for production
data. SQL MCP Server can create, update, and delete records and invoke stored
procedures. MCP Toolbox tools are as powerful as their configured SQL and
database role. Neon includes account and database management. pgEdge read-only
mode must be configured and verified.

Use development databases, least-privilege roles, fixed statements where
possible, and explicit review before enabling writes.

</details>

## Azure

- [Azure MCP Server](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/)
  — Exposes selectable tools for Azure resource discovery, management,
  diagnostics, deployment, databases, storage, Monitor, and other Azure
  services. Effective authority follows the signed-in identity and Azure RBAC.
  MIT-licensed. `Official` `Local` `Remote` `Write access`

<details>
<summary>Azure access warning</summary>

Enabled tools can modify or delete cloud resources and query sensitive service
data. Use a development subscription where possible, least-privilege Azure
RBAC, narrow tool namespaces, and read-only mode. Microsoft documents local
Azure MCP use as an internal developer scenario; remote deployments require
authentication and network controls.

</details>

## GitHub and Azure DevOps

- [Azure DevOps MCP Server](https://github.com/microsoft/azure-devops-mcp) —
  Exposes work items, repositories, pull requests, wikis, pipelines, build logs,
  test plans, search, and Advanced Security through local and hosted server
  options. The hosted server was in public preview when verified. MIT-licensed
  local server. `Official` `Local` `Remote` `Write access`
- [GitHub MCP Server](https://github.com/github/github-mcp-server) — Exposes
  repositories, code, issues, pull requests, Actions, releases, notifications,
  and code-security toolsets through GitHub-hosted or local deployment. Strict
  read-only mode and toolset filtering are documented. MIT-licensed.
  `Official` `Local` `Remote` `Write access`

<details>
<summary>Repository and pipeline access warning</summary>

These servers can place private source, issue content, build logs, security
findings, and organization metadata into model context. Write tools can change
work items and pull requests or queue workflows and pipelines. Use narrow
toolsets, read-only mode where available, and least-privilege OAuth or token
scopes.

</details>

## Browser automation and testing

- [BrowserStack MCP Server](https://www.browserstack.com/docs/browserstack-mcp-server/overview)
  — Runs and debugs browser and mobile tests on BrowserStack, launches live
  sessions, and retrieves logs, screenshots, analytics, accessibility, and
  visual-test results. The connector is AGPL-3.0; service terms apply.
  `Official` `Local` `Remote` `Write access`
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)
  — Controls and inspects Chrome for navigation, input, console and network
  analysis, Lighthouse audits, performance traces, emulation, and JavaScript
  evaluation. Apache-2.0 licensed. `Official` `Local` `Write access`
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — Automates
  browsers through structured accessibility snapshots, including navigation,
  interaction, JavaScript evaluation, screenshots, tabs, and network or console
  inspection. Apache-2.0 licensed. `Official` `Local` `Remote` `Write access`

<details>
<summary>Browser-session and hosted-testing warning</summary>

An attached browser may expose authenticated pages, cookies, local storage,
console output, and network bodies. Use isolated profiles and origin
restrictions. BrowserStack sends test commands and artifacts to its hosted
infrastructure even when the local gateway is used; review account-specific
retention and regional-processing terms.

</details>

## Docker and infrastructure

- [AKS-MCP](https://github.com/Azure/aks-mcp) — Exposes constrained Azure CLI
  and kubectl operations for AKS inspection and management. It defaults to
  read-only, while read-write and admin modes enable mutations and sensitive
  cluster operations. MIT-licensed. `Official` `Local` `Remote` `Write access`
- [Docker MCP Gateway](https://github.com/docker/mcp-gateway) — Runs
  containerized MCP servers, manages profiles, routes tools, and brokers
  supported secrets and OAuth connections for MCP clients. Downstream server
  capabilities determine effective access. MIT-licensed. `Official` `Local`
  `Write access`
- [Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server) —
  Retrieves current Terraform Registry documentation and can optionally expose
  HCP Terraform or Terraform Enterprise workspace, variable, policy, and run
  operations. MPL-2.0 licensed. `Official` `Local` `Remote` `Write access`

<details>
<summary>Infrastructure access warning</summary>

Docker isolation reduces risk but does not make downstream tools safe; mounts,
network access, secrets, and enabled servers expand the boundary. AKS-MCP
read-write and admin modes can alter clusters. Terraform's optional service
toolset can start runs that change infrastructure. Keep default read-only
surfaces until a write workflow is required.

</details>

## Documentation and knowledge

- [Context7 MCP](https://github.com/upstash/context7) — Resolves library names
  and retrieves version-aware documentation and code examples from Context7.
  The local package still sends library names and queries to the hosted API.
  MIT-licensed connector; hosted terms apply. `Official` `Local` `Remote`
  `Read-only`
- [Microsoft Learn MCP Server](https://learn.microsoft.com/en-us/training/support/mcp)
  — Searches and retrieves Microsoft Learn documentation and official code
  samples, including .NET, ASP.NET Core, Azure, and Microsoft developer tools.
  Queries go to Microsoft's public hosted endpoint. `Official` `Remote`
  `Read-only`

## Security and PII

- [Nightfall MCP Server](https://help.nightfall.ai/developer-api/nightfall-mcp-documentation)
  — Searches DLP violations and sensitive-data findings, investigates security
  events, and performs documented remediation actions such as resolve, block,
  or delete. It does not document arbitrary text redaction through MCP.
  Commercial service terms apply. `Official` `Remote` `Write access`
- [Snyk MCP Server](https://docs.snyk.io/evo-by-snyk)
  — Uses the Snyk CLI to expose code, dependency, container, infrastructure,
  SBOM, and package-health scans from explicitly trusted folders. The CLI is
  Apache-2.0; Snyk service terms apply. `Official` `Local` `Read-only`
- [SonarQube MCP Server](https://github.com/SonarSource/sonarqube-mcp-server) —
  Analyzes files and exposes issues, quality gates, security hotspots,
  dependency risks, coverage, and project operations for SonarQube deployments.
  Read-only mode is documented. Source-available license and product terms
  apply. `Official` `Local` `Remote` `Write access`

<details>
<summary>Security-tool data-flow warning</summary>

A local security MCP process is not necessarily local-only analysis. Snyk
documents scan-specific source upload and retention behavior. SonarQube may
receive complete file content through the configured deployment. Nightfall
returns sensitive finding and actor details through a hosted endpoint. Review
tenant region, retention, token scope, and model-provider data flow before using
proprietary or regulated data.

</details>

## MCP clients, SDKs and development tools

- [Cursor MCP Host](https://cursor.com/docs/context/mcp) — Connects local and
  remote MCP servers to Cursor, with tools, prompts, resources, OAuth,
  project-level configuration, and approval controls. Proprietary product terms
  apply. `Official` `Local` `Remote` `Write access`
- [MCP Conformance Test Framework](https://github.com/modelcontextprotocol/conformance)
  — Runs standardized client and server protocol scenarios, expected-failure
  baselines, and SDK tier checks in local or CI workflows. Its client mode
  executes the supplied client command. License transition applies by file.
  `Official` `Local` `Write access`
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — Provides
  a local web interface and proxy for inspecting resources, prompts, tools,
  notifications, and logs and for invoking tools against local or remote MCP
  servers. License transition applies by file. `Official` `Local` `Remote`
  `Write access`
- [Visual Studio Code MCP Host](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)
  — Configures and runs local or remote MCP servers and exposes their tools,
  resources, prompts, and MCP Apps to chat. Local server entries can execute
  configured commands. VS Code source is MIT-licensed; product terms apply.
  `Official` `Local` `Remote` `Write access`

<details>
<summary>Client and development-tool warning</summary>

MCP hosts inherit the authority of every configured server and can start local
commands. MCP Inspector can spawn a configured local process and invoke tools;
keep its authenticated proxy bound to localhost. The conformance framework
executes a supplied client command and should use isolated CI workers for
untrusted implementations.

</details>

## Security guidance

Inclusion is not an endorsement, certification, or security audit. Before
enabling an MCP server:

- review its source, dependencies, license, and current documentation;
- identify the complete data path from client to server, vendor, and model;
- use least-privilege credentials and development environments;
- prefer read-only mode and narrow toolsets;
- isolate local tools and untrusted projects;
- avoid production credentials and regulated data where possible;
- verify filesystem, browser-session, database, terminal, and cloud access; and
- check retention, privacy, regional-processing, and commercial terms.

Report repository security concerns according to [SECURITY.md](SECURITY.md).

## Contributing

Contributions are welcome when they improve verified coverage or correct facts.
Read [CONTRIBUTING.md](CONTRIBUTING.md) and the
[inclusion criteria](docs/inclusion-criteria.md). Submissions must use
authoritative sources, disclose affiliations, and describe material security
implications. Paid placement is not accepted.

## Disclaimer

Listed projects are maintained by their respective owners. Inclusion does not
imply endorsement. Capabilities, licenses, URLs, and project status may change.
Users must evaluate each resource's security, legality, and suitability for
their environment.
