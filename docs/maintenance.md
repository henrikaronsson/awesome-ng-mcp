# Maintenance guide

This guide keeps `awesome-ng-mcp` useful without turning it into an
unmaintained link dump.

## Review priorities

Maintainers should prioritize:

1. broken, redirected, or compromised links;
2. incorrect security or access descriptions;
3. archived or abandoned projects still presented as active;
4. inaccurate official or community status;
5. duplicate and promotional entries; and
6. category and alphabetical-order consistency.

## Routine maintenance

- Review failed weekly link checks and retry transient failures before changing
  an entry.
- Prefer a new canonical URL published by the project owner over mirrors.
- Periodically inspect project releases, meaningful commits, issue activity,
  documentation, and license status.
- Update descriptions when capabilities or access levels materially change.
- Mark a project `Archived` when its owner archives it or clearly ends
  maintenance.
- Remove entries that become malicious, deceptive, unusable, or irrelevant.
- Keep the Angular and practical full-stack focus when reviewing additions.

## Link-check exclusions

The link workflow should contain no exclusions by default. If a stable,
valuable site consistently blocks automated checks, add the narrowest possible
exclusion and document the URL or domain in the workflow with a reason.

Do not ignore an entire hosting provider to silence one failing link.

## Handling temporary failures

Rate limiting, bot protection, maintenance windows, and network failures can
produce false positives. The automated checker uses retries. Before removing or
replacing a resource:

1. open the URL manually;
2. check the project's source repository or official product page;
3. look for a documented move or archive; and
4. retry after a reasonable interval.

## Review cadence

The automated link check runs weekly. A broader content review should occur
periodically based on repository activity, with high-risk and rapidly changing
resources reviewed first.

## Decision records

Use pull request discussion for non-obvious additions, removals, and category
changes. Keep decisions concise and tie them to the
[inclusion criteria](inclusion-criteria.md).
