# Pitfalls & Critical Rules

## Critical Command Format Rules
**CRITICAL RULES:**
1. **NEVER write JSON files to disk** - Always use API directly
2. **NEVER use `\` line continuations** - Causes errors
3. **Always single-line commands** - Or heredoc for large JSON

### Common Mistakes
- **Substituting user tools**: If the user asks for a specific tool, use it. Do not substitute with "simpler" alternatives.
- **Ignoring errors**: Never simplify the workflow because of an error. Fix the configuration.
- **Using unverified nodes**: Only use nodes that are in the credentials template or explicitly requested.
- **Mocking data**: Do not use placeholder URLs or fake IDs.
- **Deleting workflows**: Never delete or deactivate a workflow during the build process. Update it instead.

### Node Configuration
- **Check node types**: Always copy `type` AND `typeVersion` from the credentials template.
- **Test incrementally**: Add one node, test it, then add the next.
- **Use native nodes**: prioritize native nodes over HTTP requests or Code nodes.

### Data Handling
- **Limit data**: Always set `limit=2` on data-fetching nodes for fast testing.
- **No line continuations**: Avoid `\` in commands.
- **NEVER modify databases without explicit user consent**: Only READ from databases. Never CREATE, UPDATE, DELETE, or ALTER data unless the user explicitly asks for it. Always ask permission before any database modifications.

### Expression & Variable Errors
- **Never invent variable names**: AI Agent nodes output `$json.output`. Do NOT use `$json.outcome`, `$json.result`, `$json.response`, or any other made-up field name.
- **Parse JSON output correctly**: If an AI Agent returns a JSON string, parse it: `{{ JSON.parse($json.output).fieldName }}` — not `{{ $json.output.fieldName }}`.
- **Verify upstream node output**: Before writing an expression referencing another node, check what that node actually outputs by reading the reference template or testing.

### Connection & Topology Errors
- **Every node must be connected**: Never add a node without connecting it in the same API call.
- **Loops must close**: SplitInBatches loops must have a path from the "loop" output (index 1) back to the SplitInBatches input. Without this, only the first batch is processed.
- **No duplicate connections**: Never wire the same output to the same input twice. This causes duplicate data and runtime errors.
- **No orphaned nodes**: If a node has no connections, it will never execute. Remove it or connect it.

### LangChain Sub-Node Errors
- **AI Agent without LLM**: An AI Agent node MUST have an `ai_languageModel` sub-node connected. Without it, the agent cannot function.
- **Vector Store without Embeddings**: A Supabase Vector Store in "insert" mode MUST have an `ai_embedding` sub-node (e.g., Google Gemini Embeddings). Without it, documents cannot be embedded.
- **Connection types matter**: LangChain sub-nodes use special connection types (`ai_languageModel`, `ai_memory`, `ai_tool`, `ai_embedding`, `ai_document`). These are NOT `main` connections. Copy the exact connection type from reference templates.

### Workflow Clutter
- **No Sticky Notes**: Do not add Sticky Note nodes unless explicitly requested. They are visual-only and do not affect workflow execution. Reference templates contain Sticky Notes for human documentation — do NOT copy them into new workflows.
- **No unnecessary nodes**: Only add nodes that serve a functional purpose in the workflow.
