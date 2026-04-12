# Claude Code — My Learning Notes
 
> A complete reference from my learning session on using Claude Code effectively.
 
---
 
## 1. What is Claude Code?
 
Claude Code is an **agentic coding environment** — not just a chatbot. Unlike a regular chat interface that waits for you to ask questions, Claude Code can:
 
- Read your files
- Run commands
- Make changes to your codebase
- Autonomously work through problems
 
The key mindset shift: instead of writing code yourself and asking Claude to review it, you **describe what you want** and Claude figures out how to build it.
 
---
 
## 2. The Core Limitation (and How to Solve It)
 
By default, Claude only knows what's inside its **context window** — the conversation so far, plus any files or text you paste in.
 
This means it has no awareness of:
- Your Gradle build configs
- Your Postgres database schema
- Your JIRA tickets
- Your Figma designs
- Your custom requirement docs
 
The solution to this limitation is **MCP** (see Section 4).
 
---
 
## 3. Foundation Setup
 
### 3.1 CLAUDE.md — Your Project's Constitution
 
The single most important setup step. Run this first in your project root:
 
```bash
/init
```
 
This generates a `CLAUDE.md` file that Claude reads at the **start of every session**. It gives Claude persistent context it can't infer from code alone.
 
**What to include:**
- Build/test commands (e.g., `./gradlew build`, `./gradlew test`)
- Code style rules
- Architecture overview
- File naming conventions
- Key dependencies
 
**Example CLAUDE.md:**
```markdown
# Project: Payments Service
 
## Build Commands
- Build: `./gradlew build`
- Test: `./gradlew test`
- Run: `./gradlew bootRun`
 
## Code Style
- Use constructor injection (not field injection)
- All services must have unit tests
- Use snake_case for database columns
 
## Architecture
- Spring Boot REST API
- PostgreSQL via JPA
- Follows hexagonal architecture
```
 
**Key rule:** Keep it concise. It's loaded into every session and consumes tokens. Don't dump your entire documentation there.
 
---
 
## 4. MCP — Model Context Protocol
 
### What is MCP?
 
MCP is a **standard "plug"** that lets Claude connect to external tools and data sources directly — without you having to copy-paste anything.
 
> Think of it like USB: a universal standard that lets any device connect to any computer. MCP lets any AI connect to any tool.
 
### How It Works
 
```
You say: "Search requirements for payments feature"
         ↓
Claude Code calls: search_docs(keyword="payments")
         ↓
Your MCP Server scans your docs folder
         ↓
Returns matching content back to Claude
         ↓
Claude uses it to write code / answer questions
```
 
### The Simple vs Complex Source Rule
 
| Source | Complexity | Your MCP Server's Job |
|---|---|---|
| Markdown files folder | Simple storage | You build search + file reading logic |
| Confluence / JIRA | Complex system with REST API | Just translate between Claude and the API |
 
> **Principle:** The richer the source system, the thinner the integration layer needs to be.
 
### Pre-built MCP Servers (Ready to Use)
 
| Tool | MCP Server Available? |
|---|---|
| JIRA | ✅ Yes |
| Figma | ✅ Yes |
| PostgreSQL | ✅ Yes |
| Notion | ✅ Yes |
| GitHub | ✅ Yes |
| Custom Markdown docs | ⚙️ Build it yourself (simple) |
 
Add pre-built servers with:
```bash
claude mcp add <server-name>
```
 
### Building Your Own MCP Server (Custom Requirement Docs)
 
**Step 1: Install prerequisites**
```bash
node --version  # Need v18+
npm --version
```
 
**Step 2: Create project**
```bash
mkdir requirements-mcp-server
cd requirements-mcp-server
npm init -y
npm install @modelcontextprotocol/sdk
```
 
**Step 3: Write `server.js`**
```javascript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import fs from "fs";
import path from "path";
 
const DOCS_FOLDER = "/Users/yourname/requirements"; // 👈 Change this
 
const server = new McpServer({ name: "requirements-docs", version: "1.0.0" });
 
// Tool 1: List all docs
server.tool("list_docs", "List all requirement documents", {}, async () => {
  const files = fs.readdirSync(DOCS_FOLDER).filter(f => f.endsWith(".md"));
  return { content: [{ type: "text", text: files.join("\n") }] };
});
 
// Tool 2: Read a specific doc
server.tool(
  "read_doc",
  "Read a specific requirement document",
  { filename: z.string().describe("The .md filename to read") },
  async ({ filename }) => {
    const content = fs.readFileSync(path.join(DOCS_FOLDER, filename), "utf-8");
    return { content: [{ type: "text", text: content }] };
  }
);
 
// Tool 3: Search across all docs
server.tool(
  "search_docs",
  "Search for a keyword across all requirement docs",
  { keyword: z.string().describe("Keyword to search for") },
  async ({ keyword }) => {
    const files = fs.readdirSync(DOCS_FOLDER).filter(f => f.endsWith(".md"));
    const results = [];
    for (const file of files) {
      const content = fs.readFileSync(path.join(DOCS_FOLDER, file), "utf-8");
      if (content.toLowerCase().includes(keyword.toLowerCase())) {
        const matchingLines = content.split("\n")
          .filter(line => line.toLowerCase().includes(keyword.toLowerCase()))
          .slice(0, 3);
        results.push(`📄 ${file}:\n  ${matchingLines.join("\n  ")}`);
      }
    }
    return {
      content: [{
        type: "text",
        text: results.length > 0 ? results.join("\n\n") : "No matches found."
      }]
    };
  }
);
 
const transport = new StdioServerTransport();
await server.connect(transport);
```
 
**Step 4: Register with Claude Code**
```bash
claude mcp add requirements-docs node /full/path/to/requirements-mcp-server/server.js
```
 
**Step 5: Verify**
```
/mcp
```
You should see `requirements-docs` listed.
 
**Step 6: Use it naturally**
- *"List all my requirement docs"*
- *"Read the payments-feature.md doc"*
- *"Search my requirements for anything about user authentication"*
 
---
 
## 5. Custom Commands
 
Custom commands are **reusable prompt templates** — shortcuts for tasks you do repeatedly.
 
### Where to Create Them
 
| Location | Scope |
|---|---|
| `.claude/commands/` | Project-specific (shared with team via git) |
| `~/.claude/commands/` | Personal (available in all projects) |
 
### How to Create One
 
Create a Markdown file. The filename becomes the command name.
 
**Example: `.claude/commands/new-component.md`**
```markdown
Create a new React component called $COMPONENT_NAME with:
- A TypeScript interface for props
- Proper JSDoc comments
- A corresponding `.test.tsx` file with basic render test
- Export from the components index file
```
 
**Usage:**
```
/new-component UserAvatar
```
 
### Useful Commands to Create for Your Stack
 
| Command | What It Does |
|---|---|
| `/new-feature` | Creates user story, acceptance criteria, technical approach, and test strategy |
| `/refactor-plan` | Identifies code smells, proposes changes, assesses risks |
| `/api-endpoint` | Creates route, controller, validation, tests, and documentation |
| `/fix-issue` | Reads a JIRA ticket and implements the fix |
| `/security-review` | Reviews code for vulnerabilities |
 
### Advanced: Custom Slash Commands with Arguments
 
```markdown
# .claude/commands/fix-issue.md
Read the JIRA issue $ISSUE_ID using the JIRA MCP tool.
Understand the requirements, find the relevant code, implement a fix,
write tests, and open a PR with a clear description.
```
 
Usage: `/fix-issue PROJ-1234`
 
---
 
## 6. Hooks
 
Hooks are **automated actions that trigger at specific points** in Claude's workflow — perfect for enforcing rules with zero exceptions.
 
### When Hooks Fire
 
| Hook Type | When It Triggers |
|---|---|
| `PreToolUse` | Before Claude runs a tool (e.g., before running bash, before writing a file) |
| `PostToolUse` | After a tool completes |
| `PreCommit` | Before Claude makes a git commit |
 
### The Golden Rule of Hooks
 
> **Block at commit time, not at write time.**
 
Blocking Claude mid-plan (e.g., while it's editing files) confuses it. Let it finish its work, then enforce rules at the commit stage.
 
### Practical Example: Enforce Tests Before Every Commit
 
This hook prevents Claude from committing unless all tests pass:
 
**`.claude/hooks/pre-commit.sh`**
```bash
#!/bin/bash
 
echo "Running tests before commit..."
./gradlew test
 
if [ $? -ne 0 ]; then
  echo "❌ Tests failed. Commit blocked."
  exit 1
fi
 
echo "✅ Tests passed. Proceeding with commit."
exit 0
```
 
**Register the hook in `.claude/settings.json`:**
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash(git commit*)",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/pre-commit.sh"
          }
        ]
      }
    ]
  }
}
```
 
Now whenever Claude tries to `git commit`, it must pass your tests first. If they fail, Claude enters an automatic **test-and-fix loop** until they pass.
 
### Other Useful Hook Ideas
 
| Hook | What It Enforces |
|---|---|
| Block commit if linting fails | Code style consistency |
| Block commit if secrets detected | Security — no API keys in code |
| Run database migrations after schema change | Data integrity |
| Notify Slack after a PR is created | Team awareness |
| Auto-format code before commit | Consistent formatting |
 
---
 
## 7. Subagents
 
Subagents let Claude **delegate isolated tasks** without cluttering the main conversation context.
 
### When to Use Subagents
 
- Tasks that need to read many files (e.g., security review of entire codebase)
- Specialized focused work (e.g., database query optimization)
- Tasks you want to run in parallel
 
### How to Create a Subagent
 
Create a file in `.claude/agents/`:
 
```markdown
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob, Bash
model: opus
---
 
You are a senior security engineer. Review code for:
- Injection vulnerabilities (SQL, XSS, command injection)
- Authentication and authorization flaws
- Secrets or credentials in code
- Insecure data handling
 
Provide specific line references and suggested fixes.
```
 
**Usage:**
```
"Use a subagent to review this code for security issues."
"Use subagents to throw more compute at this problem."
```
 
---
 
## 8. Context Management
 
### Key Commands
 
| Command | What It Does |
|---|---|
| `/clear` | Reset context — use when switching to a new task |
| `/compact` | Condense a long session to free up context |
| `/context` | See how much of your context window is used |
| `/resume` | Recover a lost session and continue working |
 
### Rules of Thumb
 
- Use `/clear` every time you switch to a different task
- Run `/context` mid-session to check token usage
- A fresh session in a large monorepo can cost 10%+ of your context just loading CLAUDE.md and project structure — plan accordingly
- Keep CLAUDE.md short so it doesn't eat context every session
 
---
 
## 9. The Feedback Loop Principle
 
> The single most important practice for advanced Claude Code usage: **always give Claude a way to verify its own output.**
 
This improves output quality 2-3x compared to just asking Claude to write code and hope it works.
 
**The pattern:**
1. Ask Claude to write tests first (from your specs)
2. Ask Claude to implement the feature
3. Claude runs the tests
4. If tests fail → Claude fixes and retries automatically
5. Only commits when tests pass (enforced by hooks)
 
This mirrors **Test-Driven Development** and works especially well with AI agents.
 
---
 
## 10. Useful Prompting Patterns
 
| What You Want | Prompt Pattern |
|---|---|
| More compute on a hard problem | *"Use subagents to solve this"* |
| Learn and use an unfamiliar CLI | *"Use 'foo-cli --help' to learn the tool, then use it to do X"* |
| Peer review before PR | *"Grill me on these changes before making a PR"* |
| Rethink a mediocre solution | *"Knowing everything you know now, scrap this and implement the elegant solution"* |
| Verify visually (with Chrome connected) | *"Look at this page, click around, and tell me what looks inconsistent"* |
| Force high-effort reasoning | Add *"ultrathink"* to your prompt |
 
---
 
## 11. Safety Habits
 
- **Commit often** — after every meaningful change Claude makes, so rollbacks are trivial
- **Use plan mode** before big changes — review Claude's plan before it executes
- **Don't skip code review** — Claude is a teammate, not a replacement for review
- **Use `--dangerously-skip-permissions` carefully** — convenient but removes permission prompts
- **Hooks enforce your non-negotiables** — tests, linting, secret detection
 
---
 
## 12. Quick Reference Card
 
```
Setup
  /init                    → Generate CLAUDE.md
  claude mcp add <server>  → Connect an MCP server
  /mcp                     → List connected MCP servers
 
Context
  /clear                   → Reset context (use between tasks)
  /compact                 → Condense long session
  /context                 → Check token usage
 
Commands
  /fix-issue 1234          → Run a custom command
  /new-component Button    → Custom command with argument
 
Models
  /model                   → Switch model
  Opus                     → Best quality (used by default until 50% usage)
  Sonnet                   → Cost-efficient fallback
 
Other
  /usage                   → Check plan limits
  /config                  → Configure settings
```
 
---