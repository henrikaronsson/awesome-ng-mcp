# Security policy

## Scope

This repository contains curated documentation and links. It does not distribute
or operate the listed MCP servers.

Security issues in a listed project must be reported to that project's
maintainer through its published security process. This repository cannot fix
vulnerabilities in third-party projects.

## Reporting an issue in this repository

Do not open a public issue containing credentials, personal information, exploit
details, or other sensitive data.

Use GitHub's private vulnerability reporting feature when it is enabled for this
repository. If it is unavailable, contact the repository owner privately through
their GitHub profile before sharing sensitive details.

For non-sensitive concerns such as a misleading capability description, unsafe
default that should be noted, compromised link, or incorrect security tag, open
a regular issue with only the information safe to publish.

## Using listed resources safely

Inclusion is not a security review. MCP servers can receive source code,
credentials, local files, database content, and cloud access, and some can
execute commands or make persistent changes.

Review the source and dependencies when possible, use least-privilege and
preferably read-only credentials, avoid production data, isolate local tools,
and verify remote data handling before use.
