# vai-workflow-semantic-code-search

Search a codebase knowledge base using natural language queries, rerank results with a code-optimized model, and generate a structured explanation with file references and code snippets.

## What It Does

This workflow runs a three-step RAG pipeline optimized for code search:

1. **Vector Search** — Embeds your natural language query and searches your codebase collection using MongoDB Atlas Vector Search
2. **Rerank** — Reranks the raw results using Voyage AI's `rerank-2.5` model to surface the most relevant code
3. **Explain** — Sends the top results to an LLM to generate a structured explanation with file paths, function names, and architectural context

## Prerequisites

- A MongoDB Atlas collection with embedded code documents (use `vai ingest` or `vai pipeline` to populate)
- An LLM provider configured (`vai config set llm-provider anthropic` or `openai`)
- A Voyage AI API key configured (`vai config set api-key <key>`)

## Inputs

| Input | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `query` | string | Yes | — | Natural language description of what you're looking for |
| `collection` | string | No | `codebase` | MongoDB collection containing embedded code documents |
| `limit` | number | No | `20` | Maximum results to retrieve before reranking |
| `topK` | number | No | `5` | Number of results to keep after reranking |

## Installation

```bash
vai workflow install vai-workflow-semantic-code-search
```

Or with npm directly:

```bash
npm install vai-workflow-semantic-code-search
```

## Usage

```bash
# Basic search
vai workflow run vai-workflow-semantic-code-search \
  --input query="How does authentication middleware work?"

# Specify a different collection
vai workflow run vai-workflow-semantic-code-search \
  --input query="Where is rate limiting implemented?" \
  --input collection="my-project" \
  --input topK=10

# Dry run to see the execution plan
vai workflow run vai-workflow-semantic-code-search \
  --input query="error handling patterns" \
  --dry-run
```

## Example Output

```
vai workflow: Semantic Code Search
═══════════════════════════════════

  ✔ Search codebase              342 results → 20 returned   [230ms]
  ✔ Rerank with code-aware model 20 → 5 reranked             [180ms]
  ✔ Generate code explanation    Summary generated            [1.2s]

Complete. 3 steps, 1.61s total.

## How Authentication Middleware Works

The authentication system is implemented across three key files:

1. **`src/middleware/auth.js`** — The main Express middleware that validates
   JWT tokens on incoming requests. Uses `jsonwebtoken.verify()` with the
   secret from `config.auth.jwtSecret`.

2. **`src/lib/tokens.js`** — Token generation and refresh logic. The
   `generateTokenPair()` function creates both access (15m) and refresh
   (7d) tokens.

3. **`src/routes/auth.js`** — Login, logout, and token refresh endpoints.
   The `/auth/login` route calls `tokens.generateTokenPair()` after
   validating credentials against the user collection.

**Pattern:** Request → auth middleware checks Bearer token → decoded user
attached to `req.user` → route handler executes. Failed auth returns 401
with a structured error response.

**Notable:** The refresh token rotation in `tokens.js:refreshTokenPair()`
invalidates the old refresh token on use — this prevents token replay
attacks but means clients must store the new refresh token from every
refresh response.
```

## Customization

Fork this workflow to adapt it for your needs:

```bash
# Get the workflow JSON
vai workflow info vai-workflow-semantic-code-search
# Copy and modify workflow.json for your use case
```

Common customizations:
- Change the `systemPrompt` in the `explain` step to focus on specific concerns (security, performance, testing)
- Adjust `limit` and `topK` for broader or narrower searches
- Add a `filter` step between search and rerank to exclude test files or generated code

## How to Build Your Codebase Collection

If you haven't set up a codebase collection yet:

```bash
# Initialize a vai project
vai init

# Ingest your source code
vai pipeline --source ./src --collection codebase \
  --chunk-strategy recursive --chunk-size 512

# Verify it worked
vai query "main entry point" --collection codebase
```

## Author

Michael Lynn — [github.com/mrlynn](https://github.com/mrlynn)

## License

MIT
