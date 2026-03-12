# Build Process

## Step 0: Fetch Schema (If Database Involved)
1. Create temp workflow: Webhook + getSchema/getAll node
2. Execute to fetch actual field names
3. Use exact field names in main workflow

## Step 1: Create Workflow with Trigger
1. Read `references/triggers.md` (if available, otherwise use native triggers)
2. Create workflow with trigger only
3. Test trigger

## Step 2: Add Each Node
1. Read relevant reference file for this node type
2. **Add ONE node to workflow** with ALL parameters configured (never leave empty)
3. **Connect the node** to the correct upstream/downstream nodes in the same API call
4. **For LangChain nodes** (AI Agent, Vector Store): Also add and connect all required sub-nodes (LLM, memory, embeddings) in the same step
5. **Run the Connection Validation Checklist** (see below) before testing
6. Test workflow
7. If ERROR -> fix -> retry
8. If SUCCESS -> move to next node

## Step 3: Final Verification
1. All nodes added and tested
2. Workflow activated
3. Report success to user

## Node Selection Flow
**Before adding ANY node:**
1. Read the relevant reference file
2. Check if node is in credentials template
3. Get correct typeVersion and parameters
4. If DATABASE node -> FETCH SCHEMA first
5. Add node with correct config
6. Do NOT add Sticky Note nodes (unless user explicitly requests them)

## Connection Validation Checklist (Before Testing)
**Run through this checklist BEFORE every test:**
1. [ ] Node has ALL required parameters configured (no empty code, no missing table names, no blank fields)
2. [ ] Node is connected to at least one other node (incoming or outgoing)
3. [ ] If AI Agent: LLM sub-node is connected via `ai_languageModel` connection type
4. [ ] If Vector Store (insert mode): Embeddings sub-node is connected via `ai_embedding` connection type
5. [ ] If Loop (SplitInBatches): Loop body connects back to the SplitInBatches input node
6. [ ] No duplicate connections exist (same source output -> same target input appearing twice)
7. [ ] All expressions reference valid field names from upstream nodes (e.g., `$json.output` for AI Agent output, NOT `$json.outcome` or `$json.result`)
8. [ ] No orphaned/disconnected nodes in the workflow

## Testing After Each Node
1. **Activate**: `curl -X POST "${N8N_API_URL}/api/v1/workflows/{id}/activate"`
2. **Execute**: `curl -X POST "${N8N_API_URL}/webhook/{path}" -d '{}'`
3. **Check status**: `curl "${N8N_API_URL}/api/v1/executions?limit=1" | jq '.data[0].status'`
4. **Verify node ran**: `curl "${N8N_API_URL}/api/v1/executions/{id}?includeData=true" | jq '.data.resultData.runData | keys'`

**Do NOT proceed until status = "success" and new node appears in runData.**
