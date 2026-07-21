# Research log

Research cutoff: 2026-07-21.

## Method

Resources were evaluated from official product documentation,
owner-controlled repositories, license files, release pages, and documented
security or configuration guidance.

An entry was accepted only when the reviewed sources established:

- a real MCP capability or direct MCP development function;
- relevance to the Angular and .NET full-stack audience;
- ownership and deployment model;
- read, write, or command behavior;
- a visible license or applicable commercial terms; and
- recent documentation, release, or repository activity.

Maintenance evidence is point-in-time. Inclusion is not a security audit.

## Result

- Verified resources included: **25**
- Candidates rejected or deferred: **16**
- Categories covered: **11**

## Resources added or retained

### Angular

- [Angular CLI MCP Server](https://angular.dev/ai/mcp) — Accepted from official
  Angular documentation and the Angular CLI repository. Its workspace,
  documentation, migration, development-server, and target-execution tools are
  directly relevant to Angular projects.

### TypeScript and JavaScript

- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
  — Accepted as the official TypeScript client and server SDK. Stable and
  prerelease lines and the in-progress license transition require continued
  attention.

### .NET and ASP.NET Core

- [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) — Accepted as
  the official .NET SDK maintained with Microsoft, with documented hosting,
  dependency injection, stdio, and ASP.NET Core HTTP support.

### SQL Server and PostgreSQL

- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) —
  Accepted from the Google-owned repository and product documentation. It
  supports configuration-defined SQL Server and PostgreSQL tools and documents
  prepared statements, dynamic SQL, and MCP authorization.
- [Neon MCP Server](https://github.com/neondatabase/mcp-server-neon) — Accepted
  as Neon's official server for its managed PostgreSQL platform, with documented
  SQL, schema, project, branch, database, and migration operations.
- [pgEdge Postgres MCP Server](https://github.com/pgEdge/pgedge-postgres-mcp) —
  Accepted as a vendor-maintained PostgreSQL project with explicit prerelease
  status and configurable read-only enforcement. It is labeled community rather
  than official PostgreSQL.
- [SQL MCP Server](https://learn.microsoft.com/en-us/sql/mcp/) — Accepted from
  Microsoft Data API builder documentation and source. It exposes governed
  entity CRUD, aggregation, schema description, and configured stored
  procedures for SQL Server and PostgreSQL.

### Azure

- [Azure MCP Server](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/)
  — Accepted as Microsoft's broad Azure MCP implementation. Documentation
  establishes selectable namespaces, Azure Identity authentication, RBAC, local
  and self-hosted remote operation, and read/write cloud actions.

### GitHub and Azure DevOps

- [Azure DevOps MCP Server](https://github.com/microsoft/azure-devops-mcp) —
  Accepted from Microsoft source and Learn documentation. Local stdio is
  generally available; the hosted remote server was public preview at the
  research cutoff.
- [GitHub MCP Server](https://github.com/github/github-mcp-server) — Accepted as
  GitHub's current official local and hosted server, with documented toolsets,
  strict read-only mode, OAuth or token authentication, and repository workflow
  operations.

### Browser automation and testing

- [BrowserStack MCP Server](https://www.browserstack.com/docs/browserstack-mcp-server/overview)
  — Accepted as BrowserStack's official connector and hosted integration for
  browser, mobile, accessibility, visual, and test-management workflows.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)
  — Accepted from the Chrome DevTools-owned repository. It documents browser
  control, console and network inspection, Lighthouse, performance traces,
  emulation, and JavaScript execution.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — Accepted from
  Microsoft's repository and Playwright documentation. It provides
  accessibility-snapshot-based browser automation with local stdio and
  self-hosted HTTP options.

### Docker and infrastructure

- [AKS-MCP](https://github.com/Azure/aks-mcp) — Accepted as Azure's AKS-specific
  server with documented read-only, read-write, and admin modes and constrained
  Azure CLI and kubectl tool surfaces.
- [Docker MCP Gateway](https://github.com/docker/mcp-gateway) — Accepted as the
  open-source component behind Docker's MCP Toolkit, with profiles,
  containerized server execution, routing, secrets, and OAuth support.
- [Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server) —
  Accepted as HashiCorp's official server for Registry documentation and
  optionally enabled HCP Terraform or Terraform Enterprise operations.

### Documentation and knowledge

- [Context7 MCP](https://github.com/upstash/context7) — Accepted as Upstash's
  documented MCP implementation for retrieving version-aware library
  documentation. Its local package still calls the hosted Context7 API.
- [Microsoft Learn MCP Server](https://learn.microsoft.com/en-us/training/support/mcp)
  — Accepted as Microsoft's read-only hosted documentation and code-sample
  service, with direct relevance to .NET, ASP.NET Core, Azure, and TypeScript.

### Security and PII

- [Nightfall MCP Server](https://help.nightfall.ai/developer-api/nightfall-mcp-documentation)
  — Accepted only for its documented DLP finding investigation and remediation
  tools. No claim is made that its MCP server scans or redacts arbitrary text.
- [Snyk MCP Server](https://docs.snyk.io/evo-by-snyk)
  — Accepted from Snyk documentation and CLI source for code, dependency,
  container, infrastructure, SBOM, and package-health scans.
- [SonarQube MCP Server](https://github.com/SonarSource/sonarqube-mcp-server) —
  Accepted from SonarSource documentation and source for file analysis, issues,
  quality gates, security hotspots, dependency risks, and project operations.

### MCP clients, SDKs and development tools

- [Cursor MCP Host](https://cursor.com/docs/context/mcp) — Accepted from current
  product documentation for local and remote transports, tools, prompts,
  resources, OAuth, and approval controls.
- [MCP Conformance Test Framework](https://github.com/modelcontextprotocol/conformance)
  — Accepted as the official protocol conformance framework for client, server,
  and SDK validation.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — Accepted
  as the official interactive tool for inspecting and invoking MCP resources,
  prompts, tools, notifications, and logs.
- [Visual Studio Code MCP Host](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)
  — Accepted from Microsoft documentation for local and remote MCP server
  configuration, execution, and approval controls.

## Rejected or deferred resources

1. [Archived PostgreSQL reference server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/postgres)
   — Rejected because it is archived, no longer maintained, and receives no
   security updates. It should not be presented as a current recommendation.
2. [Filesystem reference server](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)
   — Rejected from this starter set because it is generic filesystem access and
   does not add enough Angular or .NET-specific discovery value.
3. [Everything reference server](https://github.com/modelcontextprotocol/servers/tree/main/src/everything)
   — Rejected because it is protocol test infrastructure explicitly intended to
   exercise features, not a useful production server.
4. Azure MCP's Azure SQL toolset as a separate entry — Rejected as duplication.
   It is part of Azure MCP and manages Azure SQL control-plane resources; its
   documented page does not establish row-level T-SQL execution.
5. Azure MCP's Azure Database for PostgreSQL toolset as a separate entry —
   Rejected as duplication. Its raw-query and server-parameter risks are covered
   by the parent Azure MCP entry.
6. [Microsoft PostgreSQL extension MCP](https://learn.microsoft.com/en-us/azure/postgresql/development/vs-code-extension/mcp-server)
   — Deferred because credential handling and the relationship between the
   repository's MIT statement and unavailable original extension TypeScript
   require clearer verification.
7. [Aiven MCP Server](https://github.com/Aiven-Open/mcp-aiven) — Deferred to
   keep the starter set focused. It is active and documented, but overlaps the
   included managed PostgreSQL options and requires a separate review of secret
   exposure, hosted availability, and account terms.
8. [Prisma MCP](https://github.com/prisma/mcp) — Deferred because a license for
   the separate remote MCP artifacts and a current remote service release signal
   were not established clearly enough.
9. Azure-Samples MSSQL MCP sample — Rejected as a recommended server because
   Microsoft labels it experimental or educational and not intended for
   production; SQL MCP Server supersedes its main discovery use case.
10. Community Angular documentation MCP servers — Rejected from the starter set
    because Angular CLI MCP already provides official documentation search and
    Angular-specific workspace tools with stronger provenance.
11. [Pangea MCP Server](https://github.com/pangeacyber/pangea-mcp-server) —
    Rejected because the official repository is archived despite its relevant
    redaction and prompt-guard tools.
12. Semgrep MCP — Deferred because the reviewed official sources did not
    establish a complete deployment, license, maintenance, and data-flow record
    without inference.
13. [MCP Lifecycle Operator](https://github.com/kubernetes-sigs/mcp-lifecycle-operator)
    — Deferred because it is an alpha cluster operator for deploying MCP
    servers, not a direct developer tool for the primary audience.
14. [Kubernetes MCP Server](https://github.com/containers/kubernetes-mcp-server)
    — Deferred to keep infrastructure coverage focused on Azure and Docker. It
    is community maintained rather than Kubernetes or CNCF owned and has a much
    broader pod-exec and cluster-write surface.
15. Pulumi MCP Server — Deferred because the research did not establish a
    dedicated canonical implementation page with complete license, tool,
    authentication, and maintenance evidence.
16. [Docker MCP Catalog](https://github.com/docker/mcp-registry) — Rejected as a
    resource entry because it is a discovery catalog, not one MCP capability.
    Individual catalog entries still require independent verification.

## Items requiring later verification

- Recheck TypeScript SDK v2 and C# SDK v2 after the planned 2026-07-28 protocol
  release; update stability and license wording only from final documentation.
- Recheck the Angular CLI MCP tool list and read-only annotations for each new
  Angular major version.
- Confirm the current stable SQL MCP Server release and test stored-procedure
  side effects under documented entity roles.
- Recheck pgEdge production-readiness guidance and read-only enforcement after a
  stable release.
- Recheck Neon's current read-only grant configuration and whether it applies to
  all SQL and account-management tools.
- Recheck Azure MCP's stable versus beta release lines, available namespaces,
  and read-only coverage.
- Recheck Azure DevOps hosted-server preview status and OAuth client support
  outside Visual Studio and Visual Studio Code.
- Confirm BrowserStack account-specific test artifact retention, residency, and
  regional processing.
- Confirm Context7 private-document retention, residency, and connector scopes
  before recommending it for internal documentation.
- Obtain scan-type-specific data-flow and residency guidance for Snyk Code,
  open-source, container, infrastructure, and SBOM scans.
- Recheck whether Nightfall adds direct MCP scanning or redaction tools; current
  documentation lists finding investigation and remediation only.
- Recheck SonarQube hosted MCP's fixed toolset, default read-only behavior, and
  source-available and product terms.
- Recheck MCP Inspector security advisories and recommended proxy defaults
  before suggesting a pinned version.
- Pin or recommend reviewed package versions and container digests only after a
  repeatable update policy is established.
