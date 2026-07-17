# Read Books as Capabilities

A Codex plugin that treats a book as a verified source and AI as its adaptive interface.

It reads the complete source through NotebookLM plus independent verification, learns what matters to the reader, builds a personalized learning path, and converts supported ideas into problem-based practice, mental models, reusable skills, or bounded agents.

## Included

- `read-books-as-capabilities` skill
- NotebookLM MCP configuration
- source-verifier agent
- personalized-learning-designer agent
- capability-builder agent
- capability-selection and NotebookLM references

## Requirements

- Codex plugin support
- Node.js and `npx`
- Google account with NotebookLM access

## Install

Clone the repository, then install the plugin from its root according to your Codex plugin workflow. On first use, the NotebookLM MCP opens Google authentication; the user completes sign-in directly.

## Core principle

Books are not deprecated. The fixed, linear way of accessing their knowledge is.

The plugin reads the whole source, but teaches each reader only what changes their understanding or action.
