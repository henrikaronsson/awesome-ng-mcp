# awesome-ng-mcp

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Link check](https://img.shields.io/badge/link%20check-weekly-blue?logo=githubactions)](.github/workflows/link-check.yml)

A curated list of MCP servers, tools and resources for Angular, TypeScript,
.NET, databases, Azure and modern full-stack development.

Angular is the central theme. Closely related tools are included when they are
useful in realistic Angular and full-stack workflows.

## What is MCP?

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) is an open
protocol that lets AI applications connect to tools and data sources through a
standard interface. An MCP server can expose capabilities such as searching
documentation, inspecting a project, querying a database, controlling a
browser, or working with cloud resources. An MCP client or host discovers those
capabilities and makes them available to an AI model.

Because MCP tools can act on real systems and sensitive data, evaluate their
permissions and trust boundaries before use.

## Contents

- [Using this list](#using-this-list)
- [Angular](#angular)
- [TypeScript and JavaScript](#typescript-and-javascript)
- [.NET and ASP.NET Core](#net-and-aspnet-core)
- [Databases](#databases)
  - [SQL Server](#sql-server)
  - [PostgreSQL](#postgresql)
  - [SQLite](#sqlite)
  - [General database tools](#general-database-tools)
- [Azure and cloud](#azure-and-cloud)
- [GitHub and source control](#github-and-source-control)
- [Azure DevOps](#azure-devops)
- [Browsers and frontend testing](#browsers-and-frontend-testing)
- [Testing and quality assurance](#testing-and-quality-assurance)
- [Documentation](#documentation)
- [API development](#api-development)
- [Docker and containers](#docker-and-containers)
- [Kubernetes](#kubernetes)
- [Files and storage](#files-and-storage)
- [Search and knowledge retrieval](#search-and-knowledge-retrieval)
- [Security and PII](#security-and-pii)
- [Observability and diagnostics](#observability-and-diagnostics)
- [AI coding tools](#ai-coding-tools)
- [General-purpose MCP servers](#general-purpose-mcp-servers)
- [MCP clients and hosts](#mcp-clients-and-hosts)
- [SDKs and libraries](#sdks-and-libraries)
- [Learning resources](#learning-resources)
- [Example projects](#example-projects)
- [Related awesome lists](#related-awesome-lists)
- [Resource quality indicators](#resource-quality-indicators)
- [Security](#security)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

## Using this list

Entries use this format:

```markdown
- [Project name](https://example.com) — Short factual description. `Official` `Open source`
```

Tags indicate relevant ownership, delivery, access, or lifecycle information.
They are not ratings. Verify each project's current documentation before use.

## Angular

- [Angular CLI MCP Server](https://angular.dev/ai/mcp) — Gives MCP clients
  access to Angular documentation search, workspace analysis, configured
  targets, development-server controls, and migration assistance. `Official`
  `Open source` `Local`

## TypeScript and JavaScript

See the [MCP TypeScript SDK](#sdks-and-libraries).

## .NET and ASP.NET Core

See the [MCP C# SDK](#sdks-and-libraries).

## Databases

Database servers often expose sensitive schemas and data. Confirm whether an
entry is read-only before connecting it to any non-development database.

### SQL Server

<!-- TODO: Add a verified SQL Server entry after reviewing its default access. -->

### PostgreSQL

- [PostgreSQL reference server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/postgres)
  — Provides schema inspection and read-only PostgreSQL queries; retained as a
  reference implementation and no longer actively maintained. `Official`
  `Open source` `Read-only` `Archived`

### SQLite

<!-- TODO: Add a verified and maintained SQLite MCP resource. -->

### General database tools

## Azure and cloud

- [Azure MCP Server](https://github.com/microsoft/mcp) — Lets MCP clients
  inspect and manage supported Azure resources, query selected data services,
  and use Azure developer tooling. Review enabled tools and Azure RBAC before
  use. `Official` `Open source` `Local`

## GitHub and source control

- [GitHub MCP Server](https://github.com/github/github-mcp-server) — Exposes
  repositories, code, issues, pull requests, and workflow operations through
  GitHub APIs, with remote and local deployment options. `Official`
  `Open source` `Cloud` `Write access`

## Azure DevOps

- [Azure DevOps MCP Server](https://github.com/microsoft/azure-devops-mcp) —
  Exposes work items, repositories, pull requests, builds, test plans, and
  related Azure DevOps operations to MCP clients. `Official` `Open source`
  `Local` `Write access`

## Browsers and frontend testing

- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — Lets MCP
  clients automate browser navigation and interaction through Playwright using
  structured accessibility snapshots. `Official` `Open source` `Local`

## Testing and quality assurance

## Documentation

## API development

## Docker and containers

- [Docker MCP Gateway](https://github.com/docker/mcp-gateway) — Runs and
  manages MCP servers through Docker profiles and exposes them to compatible
  clients through a gateway. `Official` `Open source` `Local`

## Kubernetes

<!-- TODO: Add a verified Kubernetes resource with clear RBAC guidance. -->

## Files and storage

- [Filesystem reference server](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)
  — Provides configurable read and write operations within explicitly allowed
  local directories. `Official` `Open source` `Local` `Write access`

## Search and knowledge retrieval

## Security and PII

## Observability and diagnostics

## AI coding tools

## General-purpose MCP servers

- [MCP reference servers](https://github.com/modelcontextprotocol/servers) —
  Contains maintained reference servers and links to archived examples for
  demonstrating MCP features and SDK usage. `Official` `Open source`

## MCP clients and hosts

- [Cursor MCP support](https://docs.cursor.com/context/model-context-protocol)
  — Connects local and remote MCP servers to Cursor's coding agents and exposes
  their tools during development sessions. `Commercial` `Local` `Cloud`

## SDKs and libraries

- [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) — Enables
  .NET applications to host or consume MCP servers, including ASP.NET Core
  HTTP integrations. `Official` `Open source`
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
  — Enables TypeScript applications to implement MCP clients and servers across
  common JavaScript runtimes. `Official` `Open source`

## Learning resources

- [MCP documentation](https://modelcontextprotocol.io/docs) — Explains MCP
  concepts, architecture, client and server development, and connection
  patterns. `Official`
- [MCP specification](https://modelcontextprotocol.io/specification/latest) —
  Defines protocol messages, transports, lifecycle behavior, authorization,
  tools, resources, and prompts. `Official`

## Example projects

- [MCP TypeScript SDK examples](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples)
  — Demonstrates TypeScript client and server implementations, transports,
  tools, resources, prompts, and authentication flows. `Official`
  `Open source`

## Related awesome lists

- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) —
  Curates MCP servers across a broad range of products and use cases.
  `Community` `Open source`

## Resource quality indicators

Before adopting or proposing a resource, consider:

- the source repository and license;
- the date and substance of the last meaningful update;
- installation and usage documentation;
- supported operating systems;
- local or remote execution;
- authentication requirements;
- read-only or write capabilities;
- whether arbitrary command execution is possible; and
- whether issues, releases, and maintenance activity indicate active support.

These indicators support evaluation; they do not guarantee quality or safety.
See the full [inclusion criteria](docs/inclusion-criteria.md).

## Security

MCP servers may receive or gain access to:

- source code;
- database schemas and records;
- credentials and access tokens;
- local files;
- terminal or command execution;
- cloud subscriptions and resources; and
- personal, confidential, or regulated information.

Inclusion in this list is not an endorsement, certification, or security audit.
Before enabling a server:

- review its source code and dependency chain when possible;
- use least-privilege credentials;
- prefer read-only access where practical;
- isolate tools in containers or other sandboxes;
- avoid production credentials and production data;
- verify what data is sent to remote services; and
- check the project's license, privacy policy, and commercial terms.

Report security concerns according to [SECURITY.md](SECURITY.md). Do not include
sensitive vulnerability details in a public issue.

## Contributing

Contributions are welcome when they improve accuracy and usefulness. Read
[CONTRIBUTING.md](CONTRIBUTING.md) before proposing a resource. Submissions must
meet the inclusion criteria, use factual language, disclose affiliations, and
identify meaningful security implications.

## Disclaimer

Listed projects are maintained by their respective owners. Inclusion does not
imply endorsement. Links, capabilities, licenses, and project status may change.
Users are responsible for evaluating each resource's security, legality, and
suitability for their environment.
