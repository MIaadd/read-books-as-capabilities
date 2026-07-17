---
name: read-books-as-capabilities
description: "Read a supplied book completely through NotebookLM and original-source verification, learn the reader's context, and replace passive linear reading with a personalized summary, diagnostic questions, problem-based practice, mental models, reusable skills, and justified specialized agents. Use when a user provides a book, ebook, PDF, EPUB, DOCX, scan, or chapter collection and wants to learn, apply, or operationalize its knowledge."
---

# Read Books as Capabilities

Treat the book as the source, not as a mandatory linear interface. Read and verify the complete source before personalizing what the reader consumes.

## Workflow

1. Confirm the NotebookLM MCP is available and authenticated. Follow [NotebookLM setup](references/notebooklm.md) when it is not.
2. Add the supplied source to a dedicated notebook. Upload only material the user supplied or authorized for this workflow.
3. Ask NotebookLM for the structure, central argument, chapter claims, evidence, examples, exercises, contradictions, limitations, and candidate capabilities with source locations.
4. Independently inspect the original file. Build a coverage ledger for every chapter or substantive unit. Never claim complete reading when any substantive material is blocked.
5. Separate author claims, faithful paraphrase, and new synthesis.
6. Learn the reader's context from the conversation. Ask only questions that materially change relevance: current problem, prior knowledge, application context, depth, time, and constraints.
7. Rank content as essential now, foundational, useful later, or low relevance. Explain meaningful exclusions.
8. Deliver the shortest personalized summary that preserves reasoning, evidence, and boundaries.
9. Teach actively: ask diagnostic questions, explain gaps, create problem-based practice, and test recall, transfer, and judgment.
10. Use the [capability selection rules](references/capability-selection.md) to create the smallest justified references, mental models, skills, or agents.
11. Validate derived behavior on new situations, not only examples from the book.
12. Remain available as the learning assistant: retrieve evidence, challenge conclusions, adapt practice, and revisit weak areas.

## Agent routing

Use the agent briefs in `agents/` only when the work is large enough to benefit from independent roles:

- `source-verifier.md`: verifies complete coverage and source fidelity.
- `learning-designer.md`: personalizes relevance, questions, and practice.
- `capability-builder.md`: turns supported procedures into skills or bounded agents.

The parent assistant owns final synthesis and reader-facing judgment. Never create one agent per chapter.

## Required output

Return concisely:

1. source and coverage status;
2. the book's most important point;
3. reader-specific relevance map;
4. personalized summary;
5. diagnostic questions and problem-based practice;
6. created mental models, skills, or justified agents;
7. limitations and next learning step.

Avoid substantial copyrighted reproduction. Paraphrase and cite chapters, pages, or sections.
