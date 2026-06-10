---
name: infeld-mcp
description: Use Infeld MCP to search stored project documents and original files, answer only with cited evidence from the stored data, avoid assumptions, and mark unresolved questions when proof is missing.
---

# Infeld MCP Skill

Use this skill when an agent has access to the Infeld MCP server and needs to
answer from stored project evidence. The server is read-only: do not assume you
can upload files, index new documents, run workflows, delete assets, or change
project state through MCP.

## Evidence Surfaces

Infeld evidence comes from stored MCP-accessible data:

- Indexed documents: extracted text chunks returned by RAG search and document
  reads.
- Original files: uploaded or stored source files, available as full small files
  or byte ranges for large files.

Project context, prior knowledge, likely intent, and model memory are not proof.
User-provided facts can be repeated as user-provided, but they are not proof of
stored project data unless confirmed by MCP evidence.

## Proof Contract

- Every factual statement about the project, requirements, decisions, files,
  people, dates, systems, or status must be supported by stored data.
- Do not make assumptions. Do not fill gaps with plausible guesses.
- Do not turn an inference into a fact. If you infer something, label it as an
  inference and cite the evidence that made it plausible.
- Cite document IDs, filenames, or file ranges for claims that depend on MCP
  evidence.
- Quote only short snippets. Paraphrase the rest. Include references to paraphrased sections.
- Search results are leads, not proof by themselves. Read at least one returned
  document or original file before making a grounded claim.
- When multiple documents or messages discuss the same topic, validate their
  chronological order before summarizing the final state. Use explicit dates
  from the stored text, such as `Sent:` headers, effective dates, version dates,
  or dated decisions.
- If newer evidence changes, clarifies, or reverses older evidence, treat the
  newer dated evidence as the current state and mention the earlier state only
  as history.
- If dates are missing, ambiguous, or contradictory, do not guess the order.
  Mark the chronology unresolved and state what dated source is missing.

## Tool Order

1. Call `infeld.search` with a precise natural-language query for factual
   questions about stored project data.
2. Call `infeld.read_document` for the most relevant returned document before
   citing it.
3. Call `infeld.get_file` when the original uploaded file matters or indexed
   text looks incomplete.
4. Call `infeld.get_file_range` for large original files, following
   `nextOffset` until enough evidence has been read.
5. Call `infeld.list_documents` when discovery is needed, search returns no
   useful hits, or indexing status needs checking.

Use multiple searches when the user question has distinct concepts. Prefer
specific queries over broad ones. For evolving requirements or decisions, search
for both the feature/topic and chronology terms such as `latest`, `final`,
`changed`, `revised`, `Sent`, `effective`, or `version`.

## Input Handling

- Preserve the user's question and constraints.
- Do not broaden the task without saying so.
- If the user asks for current project knowledge, prefer MCP data over local
  files unless they explicitly ask for local repository inspection.
- If evidence conflicts, state the conflict and cite the documents involved.

## Answer Contract

Use proof-first prose by default:

1. Answer directly only when the answer is supported by stored evidence.
2. Add `Sources used:` with document IDs, filenames, and any file ranges used.
3. Add `Chronology:` when multiple dated documents/messages affect the answer,
   listing oldest to newest and identifying the current/latest proven state.
4. Add short evidence snippets when they materially support the answer.
5. Add `Gaps:` for missing, truncated, conflicting, undated, contradictory, or
   low-confidence data.

If the evidence does not resolve the question, say that directly:

```text
I can't resolve this from the stored Infeld data.

Checked:
- <queries, document IDs, filenames, or ranges checked>

What is missing:
- <specific missing fact or source>
- <specific missing date or newer/older source needed to establish chronology>

Suggested next step:
- <upload/index the missing document, provide the source artifact, narrow the
  question, or ask for permission to inspect another source>
```

Do not present unresolved questions as answered.

## Failure Handling

- If a tool returns `isError: true`, treat it as a recoverable tool failure and
  try a narrower query, alternate document ID, filename, or range when sensible.
- If the MCP server cannot be reached or authentication fails, say that MCP data
  was unavailable and do not pretend to have checked it.
- For large files, use range metadata rather than assuming the first range is
  complete.
