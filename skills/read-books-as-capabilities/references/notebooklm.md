# NotebookLM MCP

The plugin declares `notebooklm-mcp` in `.mcp.json` using:

```json
{
  "command": "npx",
  "args": ["-y", "notebooklm-mcp@latest"]
}
```

Requirements: Node.js, `npx`, network access, and a Google account with NotebookLM access.

## First use

1. Call the NotebookLM health tool.
2. If unauthenticated, run its authentication setup. The user completes Google sign-in once; never request or store their password.
3. Create or select a dedicated notebook.
4. Add the authorized book source and wait until processing completes.
5. Reuse the returned notebook and session identifiers for grounded follow-up questions.

If NotebookLM cannot ingest a local file directly, extract the book faithfully into chapter-bounded text sources. Preserve page or section markers. Report this conversion clearly.

NotebookLM output is a grounded analytical pass, not final truth. Always verify important claims and coverage against the original source.
