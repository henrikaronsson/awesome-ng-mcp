# Positioning

## Recommended direction

`awesome-ng-mcp` should help an Angular or .NET developer answer a practical
question:

> Which MCP tools are credible, relevant to my stack, and safe enough to
> evaluate?

The repository should optimize for decisions rather than collection size. Its
value is the combination of stack relevance, verification, concise capability
descriptions, and visible security boundaries.

## Primary tagline

**Verified MCP tools for Angular and .NET full-stack development.**

This is the recommended primary tagline. It names the differentiating audience,
sets an evidence-based quality expectation, and avoids claiming that the list is
exhaustive.

## Proposed GitHub repository description

> A maintained, security-aware directory of verified MCP servers and agent
> tools for Angular, TypeScript, .NET, Azure, databases, and frontend testing.

## Concrete problem

MCP discovery is fragmented across broad directories, vendor catalogs, package
registries, social posts, and rapidly aging lists. Those sources make it hard
for a full-stack developer to determine:

- whether a project is official or community maintained;
- whether it is active, documented, and licensed;
- what it actually exposes through MCP;
- whether it reads data, writes data, or executes commands;
- where code, schemas, credentials, and prompts are processed;
- whether it fits an Angular and .NET delivery workflow; and
- whether a similarly named project is current, archived, or superseded.

`awesome-ng-mcp` solves this by applying a narrow full-stack relevance test and
publishing enough verified context to support an initial technical and security
evaluation.

## Target audience

The primary audience is developers and technical leads building browser-based
applications with:

- Angular and TypeScript on the frontend;
- .NET and ASP.NET Core APIs and services;
- SQL Server or PostgreSQL;
- Azure hosting and managed services;
- Docker-based local development and delivery;
- GitHub or Azure DevOps; and
- Playwright or related browser-testing tools.

Secondary audiences include platform engineers supporting those teams,
maintainers building MCP integrations for this ecosystem, and security
reviewers evaluating developer tools.

The repository is not primarily for general AI enthusiasts or consumers looking
for unrelated productivity integrations.

## Primary use cases

Visitors should be able to use the list to:

1. find an MCP server for a specific development task;
2. compare credible options without opening many unqualified projects;
3. identify official integrations before considering community alternatives;
4. understand authentication, access, and data-exposure implications;
5. find SDKs for implementing an MCP server in TypeScript or .NET;
6. check whether a project is active, experimental, or archived; and
7. discover tools that fit an Angular-to-database delivery workflow.

These uses give developers a reason to bookmark or star the repository: it
reduces repeated research and exposes operational risks that generic directories
usually omit.

## Scope

### Core scope

Resources are in core scope when they directly support one or more of:

- Angular workspaces, Angular CLI, migrations, documentation, builds, or tests;
- TypeScript tooling used in Angular development;
- .NET or ASP.NET Core application and API development;
- SQL Server, PostgreSQL, or development-focused database access;
- Azure application hosting, data services, diagnostics, or delivery;
- GitHub and Azure DevOps engineering workflows;
- browser automation, frontend inspection, accessibility, or end-to-end tests;
- Docker-based execution or isolation of MCP servers; or
- building MCP clients and servers in TypeScript or C#.

### Supporting scope

A supporting resource may be included when its relevance to the core workflow is
specific and realistic. Examples include controlled filesystem access, API
schema tooling, observability for web applications, and Kubernetes operations
for teams that deploy Angular and .NET workloads.

Supporting resources should state the relevant use case. Being a generally
useful MCP server is not sufficient.

## Explicit non-goals

The repository is not:

- a directory of every MCP server;
- a mirror of vendor catalogs or the MCP Registry;
- a marketplace or paid-placement channel;
- a list of generic AI productivity tools;
- an Angular package or component catalog;
- an MCP implementation tutorial;
- a security certification program;
- a benchmark or popularity leaderboard;
- a place for speculative projects without usable documentation; or
- a source of fabricated entries added to make categories look complete.

Commercial resources may be listed when they provide a relevant, verifiable
capability. Payment, sponsorship, or affiliation must not influence inclusion or
placement.

## Differentiation

Generic MCP directories optimize for coverage. `awesome-ng-mcp` should optimize
for relevance and evaluation.

Its differentiators should be:

- **Stack-specific curation:** every primary entry maps to a credible Angular,
  TypeScript, .NET, database, Azure, or frontend-development use case.
- **Verified claims:** names, ownership, URLs, capabilities, licenses, and
  lifecycle labels are checked against authoritative sources.
- **Security context:** entries identify meaningful access and data boundaries,
  not merely installation commands.
- **Official versus community clarity:** ownership status is explicit and does
  not imply endorsement.
- **Concise comparisons:** when multiple tools solve the same problem, the list
  explains their practical differences without a large feature matrix.
- **Visible maintenance:** stale links, archived projects, and changed
  capabilities are reviewed and corrected.
- **No paid placement:** ordering and inclusion are based on usefulness and
  quality criteria.

## Current repository assessment

### What already works

- The Angular-first intent is stated clearly.
- The initial entries are few and generally high confidence.
- Official, community, access, and lifecycle tags establish a useful baseline.
- Security risks are visible in both the README and policy documents.
- Inclusion, contribution, link-checking, and maintenance processes already
  discourage spam and abandoned links.
- The C# and TypeScript SDKs anchor the repository in its intended development
  ecosystem.

### Categories that are weak, broad, or redundant

- **TypeScript and JavaScript** and **.NET and ASP.NET Core** currently contain
  only links to the SDK section. They should gain task-specific resources or be
  represented through a focused "Build MCP servers" section until enough
  entries exist.
- **Browsers and frontend testing** overlaps with **Testing and quality
  assurance**. Keep browser automation as a strong primary category and use
  testing for non-browser tools only, or merge them.
- **Documentation** overlaps with **Search and knowledge retrieval**. A single
  category based on documentation and codebase knowledge would be easier to
  navigate until the collection grows.
- **AI coding tools** overlaps with **MCP clients and hosts**. The useful
  distinction is between hosts that consume MCP and tools that expose developer
  capabilities through MCP; define that boundary or merge the sections.
- **General-purpose MCP servers** creates pressure to become a generic list. It
  should be limited to foundational reference servers with a demonstrated
  full-stack development use case.
- **Security and PII** is too broad as a resource category. Security is already
  a cross-cutting evaluation requirement. Keep the category only if credible
  tools specifically support secrets, privacy, or defensive analysis.
- **Files and storage** is too generic without a stated application-development
  use case.
- **Kubernetes** is adjacent rather than central. It should remain a lower
  priority than Azure, Docker, databases, and browser testing.
- **Learning resources**, **Example projects**, and **Related awesome lists**
  are useful but secondary. They can eventually sit under one compact
  "MCP development resources" group.

Empty categories make the list appear less curated. Until a category has a
verified entry, omitting it is usually stronger than displaying an empty
heading.

### Missing information in resource entries

Current descriptions explain capabilities and provide a few tags, but they do
not yet provide enough information for consistent evaluation. Each entry should
eventually identify, where applicable:

- canonical product page and source repository;
- official or community ownership;
- open-source license or commercial status;
- last verification date;
- maintenance or lifecycle status;
- installation documentation;
- implementation language and runtime requirements;
- supported operating systems;
- local, self-hosted, or vendor-hosted execution;
- supported MCP transports;
- authentication method and required credential scopes;
- read-only, write, administrative, or command-execution capabilities;
- data that can leave the developer's machine or network;
- relevant Angular or .NET use case;
- important limitations or maturity status; and
- a concise reason to choose it over a nearby alternative.

Not every fact belongs in the main list line. A compact second line or linked
resource note can preserve readability. A large comparison table would be
premature and risks becoming difficult to maintain.

## Quality promise

The project should make this promise:

> Every listed resource has a working authoritative link, a verifiable MCP
> capability, a specific use in the Angular and .NET full-stack ecosystem, and
> a factual description of its ownership, lifecycle, and material security
> boundaries.

The promise does not mean that maintainers have audited source code or guarantee
safety. It means that inclusion claims are evidence-based and that uncertainty
is stated rather than filled with assumptions.

No entry should be added solely to populate a category. No project name, URL,
capability, maintenance claim, or security claim should be fabricated.

## Maintenance promise

Maintainers should publicly commit to:

- automated weekly link checks;
- review of link-check failures before removal;
- verification of new entries against authoritative sources;
- prompt correction of ownership, lifecycle, and access labels;
- quarterly review of high-risk and fast-changing entries;
- clear marking or removal of archived and superseded projects;
- documented reasons for unusual exclusions or removals; and
- no paid placement or preferential ordering.

Each resource should carry a lightweight "verified" date once the list has
enough entries for scheduled review. High-risk resources with cloud write access
or command execution should receive priority during maintenance.

## What builds visitor trust

Trust will come from observable maintenance rather than broad claims:

- link descriptions to source repositories or official documentation;
- show when an entry was last verified;
- distinguish verified facts from maintainer judgment;
- state access and data risks in direct language;
- keep archived resources separate from recommended active tools;
- publish the inclusion and removal criteria prominently;
- disclose contributor affiliations;
- reject paid placement and promotional copy;
- keep the list intentionally small when evidence is weak; and
- use pull request discussion as a visible record for non-obvious decisions.

Stars, download counts, and vendor status may inform review, but none should
replace technical verification.

## What encourages contributions

Contributing should be rigorous but low friction. The project should:

- maintain a short research backlog for missing high-priority categories;
- label focused tasks such as "verify SQL Server access model";
- provide one complete example of an accepted entry and its evidence;
- state the expected review time for small resource pull requests;
- allow corrections and broken-link reports without requiring a full entry;
- explain common rejection reasons with examples;
- recognize research, corrections, and maintenance contributions;
- keep one-resource pull requests as a preference rather than a rigid rule; and
- ask maintainers of listed projects to correct facts without granting them
  preferential treatment.

The issue form already collects useful information. Its fields should evolve
with the entry format so contributors do not research facts that are then
discarded.

## What can be removed or reduced

To keep the project focused:

- remove empty category headings until a verified entry exists;
- reduce repeated generic MCP explanations across documents;
- avoid duplicating SDK entries across language and SDK categories;
- move archived reference implementations into a clearly labeled subsection;
- remove entries whose connection to Angular or .NET workflows cannot be
  explained in one sentence;
- avoid generic client listings unless they materially affect how developers
  use the curated servers;
- keep related awesome lists brief and secondary; and
- do not add broad categories merely because generic MCP directories have them.

The current policy files are useful and should remain. Focus should come from a
smaller visible taxonomy, not from weakening contribution or security guidance.

## Recommended GitHub topics

Use a focused set of searchable technologies and use cases:

- `angular`
- `typescript`
- `dotnet`
- `aspnet-core`
- `mcp`
- `model-context-protocol`
- `awesome-list`
- `ai-agents`
- `developer-tools`
- `full-stack`
- `azure`
- `sql-server`
- `postgresql`
- `docker`
- `github`
- `azure-devops`
- `playwright`
- `browser-automation`

Avoid broad topics such as `ai`, `tools`, or `awesome` when a more specific
topic is available.

## 30-day improvement roadmap

### Days 1–7: sharpen the contract

- Adopt the primary tagline and repository description.
- Define the minimum required facts for a resource entry.
- Decide which overlapping categories to merge or defer.
- Remove empty headings from the visible taxonomy.
- Add an explicit no-paid-placement statement to the contribution policy.
- Create focused research issues for SQL Server, PostgreSQL, Azure DevOps,
  browser testing, and Angular-specific tools.

### Days 8–14: build the trusted core

- Verify every existing entry against authoritative documentation.
- Record a verification date and source repository for each entry.
- Confirm authentication, read/write behavior, hosting model, and command
  execution for every existing server.
- Separate active recommendations from archived references.
- Add only high-confidence resources for the highest-priority gaps.

The initial target should be depth across 15–25 relevant resources, not rapid
growth.

### Days 15–21: improve decision support

- Add concise "best fit" or limitation notes where alternatives exist.
- Introduce a compact entry format that includes security-relevant metadata.
- Document category boundaries with examples.
- Add contribution examples for a strong submission and a rejected promotional
  submission.
- Create issue labels for verification, broken links, security metadata,
  research, and good first contributions.

### Days 22–30: establish visible maintenance

- Run the first manual lifecycle review and record the result.
- Add a quarterly review process for high-risk entries.
- Confirm that automated link checks produce actionable reports.
- Invite factual review from Angular, .NET, database, Azure, and Playwright
  communities without offering preferred placement.
- Review repository traffic, stars, issues, and outbound link usage only to
  improve navigation and research priorities.
- Publish the next set of category-specific research tasks.

At day 30, success should mean a smaller but more informative list, complete
security metadata for every active entry, no unverified claims, and a visible
queue of focused maintenance work.
