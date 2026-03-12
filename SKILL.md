 \---  
name: n8n  
description: Build, test, and deploy n8n workflows via REST API with incremental testing. Expert automation for n8n with dynamic documentation context.  
\---

\# n8n Automation Skill

Build, test, and deploy n8n workflows via REST API with incremental testing.

\#\# When This Skill Loads (DO THIS IMMEDIATELY)

\#\#\# Step 1: Read Reference Files  
\`\`\`  
Use the Read tool to read these files NOW:  
1\. Read references/pitfalls.md (critical command format rules)  
2\. Read references/build-process.md (step-by-step build workflow)  
\`\`\`

\#\#\# Step 2: Check .env Configuration  
\`\`\`  
Read the .env file in the working directory to verify:  
\- N8N\_API\_URL is set  
\- N8N\_API\_KEY is set  
\- N8N\_CREDENTIALS\_TEMPLATE\_URL is set  
\`\`\`  
If any values are missing, ask the user for ALL of them in a single prompt.

Use the credentials template /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/credentials_template_n8nskill Kopie.md to get the credentials for the nodes.

### Credentials Usage Rules
- Credentials can be found in `credentials_template_n8nskill Kopie.md`
- **Credentials are NOT to be shared without permission**
- The only use without permission is for updating or creating new workflows and adding the credentials into those workflows

\#\#\# Step 3: Check for Latest Documentation Context  
\`\`\`  
Ask the user if they want to provide any specific documentation context.  
\- "Do you have any specific documentation you want me to use for this task?"  
\- If yes, use the \`read\_url\_content\` tool to fetch the documentation provided by the user.  
\- always check out the references folder in which you can find many templates for n8n Nodes and Workflows that we premade.   
\`\`\`

\#\#\# Step 4: Create a Todo List  
After understanding the user's request and context, create a todo list using TaskCreate.

\`\`\`  
SKILL LOADS \-\> READ FILES IMMEDIATELY \-\> CHECK .env \-\> CHECK DOCS \-\> RESPOND  
\`\`\`

\#\# Critical Rules

\#\#\# 1\. USE THE TOOLS THE USER SPECIFIES  
\*\*If the user mentions specific tools, nodes, or services \- YOU MUST USE THEM.\*\*  
\`\`\`  
User says "use Apify" \-\> You use Apify node  
User says "use OpenAI" \-\> You use OpenAI Chat Model  
\`\`\`  
Never substitute, skip, or defer user-requested tools.

\#\#\# 2\. NEVER Simplify When Hitting Errors \- FIX THE ISSUE  
\`\`\`  
Loop node has error \-\> Debug why \-\> Fix the loop configuration  
\`\`\`  
Don't switch to "simpler" approaches. Keep the correct architecture.

\#\#\# 3\. Only Use Nodes From Credentials Template  
Never add nodes requiring authentication unless:  
1\. The node exists in the user's credentials template, OR  
2\. The user explicitly asks to use that specific tool/service

\#\#\# 4\. Only Use Node Types/Versions That Are INSTALLED  
Always copy \`type\` AND \`typeVersion\` from the credentials template.

\#\#\# 5\. One Node at a Time  
\`\`\`  
ADD NODE \-\> TEST \-\> ADD NEXT NODE \-\> TEST \-\> REPEAT  
\`\`\`  
\*\*NEVER add 2+ nodes without testing between them.\*\*

\#\#\# 6\. NEVER Delete or Deactivate Workflows \- UPDATE Instead  
\`\`\`  
Node fails \-\> Debug the error \-\> Update the same workflow (PUT)  
\`\`\`  
One workflow ID for the entire build process.

\#\#\# 7\. ALWAYS Use Native n8n Nodes When Available  
**Before using HTTP Request or Code nodes, ALWAYS check if a native n8n node exists for the service/action.** Native nodes are easier to maintain, less error-prone, and handle authentication automatically.  
| Priority | Use When |  
|----------|----------|  
| 1\. Native node | Built-in exists (Slack, Sheets, Supabase, Telegram, etc.) |  
| 2\. AI Agent node | For ANY AI/LLM task |  
| 3\. Loop node | For processing multiple items |  
| 4\. HTTP Request | Native has issues OR no node exists |  
| 5\. Code node | Complex logic only |  

**Example:** In the `2.1.1.3_Portfolio-Briefing Production Workflow`, data was uploaded to Supabase via HTTP Request / Code nodes — but n8n has a **native Supabase node** (`n8n-nodes-base.supabase`) that handles insert/update/upsert operations directly. The native node should have been used instead.  
```
WRONG: HTTP Request node with manual Supabase REST API calls + auth headers  
WRONG: Code node building Supabase API requests manually  
RIGHT: Native Supabase node with credentials from template → simpler, safer, auto-authenticated  
```  
**Always search the n8n node library and the credentials template for a matching native node BEFORE resorting to HTTP Request or Code.**

\#\#\# 8\. No Mock Data  
Never use placeholder URLs, fake IDs, or "REPLACE\_ME" values.

\#\#\# 9\. Test with 2 Items  
Always set \`limit=2\` on data-fetching nodes for fast testing.

\#\#\# 10\. Only Work With User-Specified Workflows  
Never check, run, or modify workflows the user didn't mention.

\#\#\# 11\. VALIDATE Expressions Against Actual Node Output
Never invent or guess variable names in expressions. AI Agent nodes output \`$json.output\` (not \`$json.outcome\`, \`$json.result\`, etc.).
\`\`\`
WRONG: {{ $json.outcome }}     <- does not exist
RIGHT: {{ $json.output }}      <- actual AI Agent output field
RIGHT: {{ JSON.parse($json.output).field }}  <- if agent returns JSON string
\`\`\`
Before writing any expression, verify the exact field names from the upstream node's output schema or reference template.

\#\#\# 12\. ALWAYS Connect Required Sub-Nodes for LangChain Nodes
AI Agent nodes and Vector Store nodes require sub-nodes connected via special connection types:
\`\`\`
AI Agent REQUIRES:
  - ai_languageModel (MANDATORY) -> LLM provider (OpenRouter, OpenAI, Gemini)
  - ai_memory (optional) -> Memory node (Postgres, Buffer Window)
  - ai_tool (optional) -> Tool nodes (Supabase, Calculator, Code, Google Docs)

Vector Store (Supabase) REQUIRES when in "insert" mode:
  - ai_embedding (MANDATORY) -> Embeddings node (Google Gemini Embeddings)
  - ai_document (optional) -> Data Loader node
\`\`\`
\*\*NEVER create an AI Agent without connecting an LLM provider sub-node.\*\*
\*\*NEVER create a Vector Store in insert mode without connecting an Embeddings sub-node.\*\*

\#\#\# 13\. NEVER Leave Nodes Empty or Unconfigured
Every node MUST have its parameters fully configured before testing. This applies to ALL node types, including "If" nodes.
\`\`\`
WRONG: Add Code node with empty jsCode -> test -> configure later
RIGHT: Add Code node with working code -> test
WRONG: Add Supabase node with no tableName set -> test
RIGHT: Add Supabase node with tableName and filters configured -> test
WRONG: Add If node with empty conditions (no rules defined) -> test
RIGHT: Add If node with actual comparison conditions configured -> test
\`\`\`
\*\*"If" nodes are especially prone to being left empty.\*\* An If node without conditions will always route to the "true" branch, making it useless. Every If node MUST have:
- At least one condition with a valid left value (expression or fixed), operator, and right value
- Example from reference: checking if \`$json.aktienname\` equals \`$json.company\_name\`
If you don't know what parameters a node needs, read the relevant reference template first.

\#\#\# 14\. EVERY Node Must Be Connected
Every non-trigger node MUST have at least one incoming connection. Every non-terminal node MUST have at least one outgoing connection.
\`\`\`
WRONG: Add Code node that sits disconnected in the workflow
RIGHT: Add Code node AND connect it to the previous node's output
\`\`\`
\*\*Add the connection in the SAME API call (PUT) that adds the node.\*\*

\#\#\# 15\. Loops MUST Connect Back
When using SplitInBatches (loop), the topology MUST be:
\`\`\`
SplitInBatches output[0] ("done") -> continues to next stage
SplitInBatches output[1] ("loop") -> processing nodes -> back to SplitInBatches input
\`\`\`
The loop body MUST connect back to the SplitInBatches node. Without this, only the first batch is processed.

\#\#\# 16\. NO Duplicate Connections
Never create two identical connections between the same output port and input port. This causes nodes to receive duplicate data and errors.
\`\`\`
WRONG: Node A main[0] -> Node B main[0] (twice)
RIGHT: Node A main[0] -> Node B main[0] (once)
\`\`\`

\#\#\# 17\. Do NOT Add Sticky Notes
Never add Sticky Note nodes unless the user explicitly requests them. They are visual annotations only and add clutter. The reference templates contain Sticky Notes for human documentation — do NOT copy them into new workflows.

\#\#\# 18\. NEVER Confuse Credential IDs with Folder/Document IDs (Google Drive, Google Docs)
Credential IDs, Folder IDs, Drive IDs, and Document IDs are COMPLETELY DIFFERENT values. Never substitute one for another.
\`\`\`
Google Drive node has THREE separate ID fields:
  - credentials.googleDriveOAuth2Api.id  -> Credential ID (e.g. "[CREDENTIAL_ID]") — for AUTHENTICATION only
  - parameters.driveId.value             -> Drive ID (e.g. "[DRIVE_ID]") — identifies which shared drive
  - parameters.folderId.value            -> Folder ID (e.g. "[FOLDER_ID]") — identifies which folder

WRONG: Setting folderId to the credential ID "[CREDENTIAL_ID]"
WRONG: Setting driveId to the credential ID "[CREDENTIAL_ID]"
RIGHT: Using the actual folder/drive IDs from the credentials template "Default Folders" section
\`\`\`
Google Docs Tool node also has separate fields:
\`\`\`
  - credentials.googleDocsOAuth2Api.id   -> Credential ID (for authentication)
  - parameters.folderId                  -> Folder ID (e.g. "[FOLDER_ID]") — where to create docs
  - parameters.documentURL               -> Document URL/ID — which doc to read

WRONG: Putting the credential ID into folderId or documentURL
RIGHT: Using the actual folder ID from the credentials template "Default Folder" section
\`\`\`
\*\*Always look up the correct IDs from the "Default Folders" / "Default Folder" sections of the credentials template, NOT the credential authentication ID.\*\*

\#\#\# 19\. Chat Trigger Required for AI Agent Workflows With Database Tools
Any workflow where an AI Agent uses database tools (Supabase Tool, Postgres, Vector Store) as \`ai\_tool\` sub-nodes MUST have a Chat Trigger node (\`@n8n/n8n-nodes-langchain.chatTrigger\`) as the entry point.
\`\`\`
WRONG: AI Agent with Supabase Tool connected but no trigger -> workflow cannot receive input
WRONG: AI Agent with database tools but only a Manual Trigger -> chat context is lost
RIGHT: Chat Trigger -> AI Agent (with Supabase Tool, Calculator, etc. as ai_tool sub-nodes)
\`\`\`
The Chat Trigger provides the user's message as input to the AI Agent and enables conversational context. Without it, the agent has no input to process and the workflow will fail or sit idle.
\*\*Whenever you build a workflow with an AI Agent that has database/knowledge tools, ALWAYS include a Chat Trigger node and connect it to the Agent.\*\*

\#\# Resources  
Read the references folder, in which you can find general n8n information:    
\- \[Build Process\](references Kopie/build-process.md)  
\- \[Pitfalls & Rules\](references Kopie/pitfalls.md)  
\- \[API Reference\](references Kopie/api-reference.md)  
\- \[Expressions\](references Kopie/expressions.md)  
\- \[Code Nodes\](references Kopie/code-nodes.md)

But more importantly many premade nodes and workflows that you should use as a base/ can directly copy/ slightly adapt: 
1. for a general well build workflow:  /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/vorlageworkflow_HoI.md 
2. when you need to integrate a ticker search or EODHD request /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/subworkflow(EODHD API)_HoI.md
3. Supabase nodes to get Datasources /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/subabasenodes_HoI.md
4. Apify scraper nodes /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/scraper_HoI.md
5. Multimodal nodes /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/multimodalnodes_HoI.md
6. When using Http requests /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/loop(stock data)workflow_HoI.md
7. http requests, here set up with EODHD (financial data) /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/httpnodes_HoI.md
8. formatting nodes /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/formattingnodes_HoI.md
9. formatting nodes  /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/expressions.md
10. Data provider nodes /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/dataprovidernodes_HoI.md
11. creating images or audio /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/creation(audio,imadge)workflow_HoI.md
12. communication via telegram /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/communicationnodes_HoI.md
13. code nodes (calculator) /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/codenodes(calculator)_HoI.md
14. AI Agents (some already connected with other tools) /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references Kopie/agentnodes(with tools)_HoI.md
15. Code Node Patterns & Learnings (batch processing, deduplication) /Users/claracharlotte/Desktop/antigravity-trigger-dev-main/Antigravity/Skills/n8n/references/codenodes_learnings.md