# Contributing to awesome-ng-mcp

Thank you for helping keep this list accurate, focused, and useful.

## Before contributing

Read the [inclusion criteria](docs/inclusion-criteria.md). This repository is
curated rather than exhaustive. A working link alone does not guarantee
inclusion.

Do not submit entries primarily for promotion, search-engine visibility, or
backlinks. Maintainers may decline resources that add little practical value or
cannot be evaluated from their documentation.

## Propose a new resource

1. Search the list and open pull requests for an existing entry.
2. Confirm that the project provides MCP functionality or directly supports MCP
   development.
3. Verify the project URL, source repository, documentation, and license.
4. Choose the most specific category.
5. Add one concise, factual entry using the established format.
6. Place the entry alphabetically by project name within its category.
7. Identify whether the project is official, community maintained, commercial,
   experimental, or archived.
8. Mention notable security implications, especially write access, remote data
   processing, credential use, or arbitrary command execution.

Use one resource per pull request when practical. A focused pull request is
easier to verify and review.

You may also use the "Add a resource" issue form if you cannot open a pull
request.

## Entry style

Use this format:

```markdown
- [Project name](https://example.com) — Short factual description. `Community` `Open source`
```

Descriptions should state what the resource enables through MCP. Avoid claims
such as "best", "leading", "powerful", or "revolutionary". Do not copy product
marketing.

Use only metadata tags that help readers evaluate the entry. Status labels must
be accurate:

- `Official` means the project is maintained or explicitly endorsed by the
  organization responsible for the integrated product.
- `Community` means it is maintained independently.
- `Archived` means the project is no longer actively maintained.
- `Experimental` means the maintainer describes it as experimental, preview,
  alpha, or similarly unstable.

Disclose any employment, sponsorship, ownership, or other affiliation with a
submitted project in the pull request.

## Update an existing entry

Open a pull request that explains what changed and cites the project's current
documentation. Preserve concise wording and update lifecycle or access tags
when relevant. Do not silently replace one project with an unrelated project.

## Report a broken link

Use the "Report a broken link" issue form or open a focused pull request. Include
the current URL and a replacement from the project's owner when one is known.
An intermittent timeout is not necessarily a broken link.

## Pull request checklist

- [ ] The project provides MCP functionality or directly supports MCP
      development.
- [ ] The project is relevant to the target audience.
- [ ] The link works.
- [ ] The description is factual and concise.
- [ ] The project is placed in the correct category.
- [ ] The entry is alphabetically ordered.
- [ ] Official, community, commercial, experimental, or archived status is
      represented accurately.
- [ ] Notable security implications are described.
- [ ] I have disclosed any affiliation with the project.

By contributing, you agree that your contribution may be distributed under the
repository's [Creative Commons Attribution 4.0 International License](LICENSE).
