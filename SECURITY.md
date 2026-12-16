# Security

## Reporting a vulnerability

Report vulnerabilities privately through this repository's Security tab ("Report a vulnerability"), not through a public issue. You will get a response within a few business days.

## Scope

The MCP server spawns whatever command the calling agent requests, with the permissions of the user running Claude Code, and keeps those sessions in memory only. It opens no network listeners. Treat access to its tools as shell access.
