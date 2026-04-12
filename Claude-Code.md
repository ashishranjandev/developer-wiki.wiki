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
 
### Building Your Own MCP Server — Python Version
 
Python is the most concise option. The `FastMCP` high-level API uses decorators — very little boilerplate.
 
**Step 1: Install the SDK**
```bash
pip install mcp
```
 
**Step 2: Write `server.py`**
```python
from mcp.server.fastmcp import FastMCP
import os
 
DOCS_FOLDER = "/Users/yourname/requirements"  # 👈 Change this
mcp = FastMCP("requirements-docs")
 
@mcp.tool()
def list_docs() -> str:
    """List all available requirement documents"""
    files = [f for f in os.listdir(DOCS_FOLDER) if f.endswith(".md")]
    return "\n".join(files)
 
@mcp.tool()
def read_doc(filename: str) -> str:
    """Read a specific requirement document"""
    with open(os.path.join(DOCS_FOLDER, filename)) as f:
        return f.read()
 
@mcp.tool()
def search_docs(keyword: str) -> str:
    """Search for a keyword across all requirement docs"""
    results = []
    for filename in os.listdir(DOCS_FOLDER):
        if not filename.endswith(".md"):
            continue
        content = open(os.path.join(DOCS_FOLDER, filename)).read()
        if keyword.lower() in content.lower():
            matching = [
                line for line in content.splitlines()
                if keyword.lower() in line.lower()
            ][:3]
            results.append(f"📄 {filename}:\n  " + "\n  ".join(matching))
    return "\n\n".join(results) if results else "No matches found."
 
if __name__ == "__main__":
    mcp.run()
```
 
**Step 3: Register with Claude Code**
```bash
claude mcp add requirements-docs python /full/path/to/server.py
```
 
**Step 4: Verify**
```
/mcp
```
 
> **Why Python is great for MCP:** The `@mcp.tool()` decorator automatically infers the tool name, description (from docstring), and input schema (from type hints). Almost zero boilerplate.
 
---
 
### Building Your Own MCP Server — Java / Spring Version
 
The Java SDK is built on **Spring Boot** — your team won't need to learn anything new. The pattern is identical to a regular Spring service, with one extra step to expose methods as MCP tools.
 
**Step 1: Add dependencies to `build.gradle`**
```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter'
    implementation 'io.modelcontextprotocol.sdk:mcp-spring-webflux'
}
```
 
**Step 2: Project structure**
```
requirements-mcp-server/
├── build.gradle
└── src/main/java/com/yourteam/mcp/
    ├── RequirementsMcpApplication.java
    ├── RequirementsToolsConfig.java
    └── RequirementsService.java
```
 
**Step 3: Main application** — standard Spring Boot, nothing special
```java
@SpringBootApplication
public class RequirementsMcpApplication {
    public static void main(String[] args) {
        SpringApplication.run(RequirementsMcpApplication.class, args);
    }
}
```
 
**Step 4: The service** — plain `@Service`, your team already knows this
```java
@Service
public class RequirementsService {
 
    private static final String DOCS_FOLDER = "/Users/yourname/requirements";
 
    public String listDocs() {
        return Arrays.stream(new File(DOCS_FOLDER).listFiles())
                .filter(f -> f.getName().endsWith(".md"))
                .map(File::getName)
                .collect(Collectors.joining("\n"));
    }
 
    public String readDoc(String filename) throws IOException {
        return Files.readString(Paths.get(DOCS_FOLDER, filename));
    }
 
    public String searchDocs(String keyword) {
        return Arrays.stream(new File(DOCS_FOLDER).listFiles())
                .filter(f -> f.getName().endsWith(".md"))
                .filter(f -> {
                    try {
                        return Files.readString(f.toPath())
                                    .toLowerCase()
                                    .contains(keyword.toLowerCase());
                    } catch (IOException e) { return false; }
                })
                .map(f -> "📄 " + f.getName())
                .collect(Collectors.joining("\n"));
    }
}
```
 
**Step 5: Register tools as MCP** — this is the only MCP-specific part
```java
@Configuration
public class RequirementsToolsConfig {
 
    @Autowired
    private RequirementsService requirementsService;
 
    @Bean
    public List<McpServerFeatures.SyncToolSpecification> tools() {
        return List.of(listDocsTool(), readDocTool(), searchDocsTool());
    }
 
    private McpServerFeatures.SyncToolSpecification listDocsTool() {
        var schema = """
            { "type": "object", "properties": {}, "required": [] }
            """;
        return new McpServerFeatures.SyncToolSpecification(
            new McpSchema.Tool("list_docs", "List all requirement documents", schema),
            (exchange, args) -> new McpSchema.CallToolResult(
                List.of(new McpSchema.TextContent(requirementsService.listDocs())), false
            )
        );
    }
 
    private McpServerFeatures.SyncToolSpecification readDocTool() {
        var schema = """
            {
              "type": "object",
              "properties": {
                "filename": { "type": "string", "description": "The .md filename to read" }
              },
              "required": ["filename"]
            }
            """;
        return new McpServerFeatures.SyncToolSpecification(
            new McpSchema.Tool("read_doc", "Read a specific requirement document", schema),
            (exchange, args) -> {
                try {
                    String content = requirementsService.readDoc((String) args.get("filename"));
                    return new McpSchema.CallToolResult(
                        List.of(new McpSchema.TextContent(content)), false
                    );
                } catch (IOException e) {
                    return new McpSchema.CallToolResult(
                        List.of(new McpSchema.TextContent("Error: " + e.getMessage())), true
                    );
                }
            }
        );
    }
 
    private McpServerFeatures.SyncToolSpecification searchDocsTool() {
        var schema = """
            {
              "type": "object",
              "properties": {
                "keyword": { "type": "string", "description": "Keyword to search for" }
              },
              "required": ["keyword"]
            }
            """;
        return new McpServerFeatures.SyncToolSpecification(
            new McpSchema.Tool("search_docs", "Search across all requirement docs", schema),
            (exchange, args) -> new McpSchema.CallToolResult(
                List.of(new McpSchema.TextContent(
                    requirementsService.searchDocs((String) args.get("keyword"))
                )), false
            )
        );
    }
}
```
 
**Step 6: `application.properties`**
```properties
spring.main.web-application-type=none
spring.ai.mcp.server.name=requirements-docs
spring.ai.mcp.server.version=1.0.0
```
 
> `web-application-type=none` is critical — this runs as a **stdio server** (Claude talks to it via stdin/stdout), not an HTTP server.
 
**Step 7: Build and register**
```bash
./gradlew build
claude mcp add requirements-docs java -jar /path/to/requirements-mcp-server.jar
```
 
**Step 8: Verify**
```
/mcp
```
 
---
 
### MCP Server Language Comparison
 
| | JavaScript | Python | Java / Spring |
|---|---|---|---|
| **SDK** | `@modelcontextprotocol/sdk` | `mcp` (FastMCP) | `mcp-spring-webflux` |
| **Install** | `npm install` | `pip install mcp` | Gradle/Maven dependency |
| **Tool definition** | `server.tool(name, desc, schema, fn)` | `@mcp.tool()` decorator | `McpServerFeatures.SyncToolSpecification` |
| **Schema definition** | Zod objects | Inferred from type hints | JSON string |
| **Boilerplate** | Low | Very low ✅ | Medium (but familiar) |
| **Best for** | Quick scripts | Simplicity & speed | Teams already on Spring |
| **Register command** | `claude mcp add ... node server.js` | `claude mcp add ... python server.py` | `claude mcp add ... java -jar server.jar` |
 
> **Bottom line:** All three languages are fully supported. Pick the one your team already knows. For a Java/Spring team, the Java SDK is the natural choice — it's just another Spring Boot microservice.
 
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
 
## 12. Real-World Caveats & Solutions
 
This is what separates someone who *uses* Claude Code from someone who uses it *well*. These are the problems you will hit in practice, and the patterns the community has found to solve them.
 
---
 
### Caveat 1: Context Window — The #1 Productivity Killer
 
The context window is Claude's working memory. Every message, every file it reads, every command output, every tool response — all of it consumes tokens. When it fills up, performance degrades silently.
 
**Symptoms you're hitting the limit:**
- Claude repeats instructions you already gave it
- Claude suggests approaches it already tried and abandoned
- Responses get shorter, vaguer, or more generic
- Claude re-reads files it already read earlier in the session
- It contradicts decisions made earlier in the same session
 
**Solutions:**
 
**a) Targeted file inclusion — the biggest lever**
Don't let Claude explore the codebase broadly. Tell it exactly which files matter:
```
"Read only src/services/billing.ts and src/types/subscription.ts for this task"
```
Vague prompts like "fix the auth bug" make Claude read every auth-related file. Specific prompts send it straight to the right place.
 
**b) `/compact` proactively — before degradation, not after**
Run `/compact` when switching between subtasks within a long session. It summarises conversation history and reclaims token budget without losing key context.
 
**c) One session, one task**
Start a fresh session for each distinct task. Use CLAUDE.md to bridge the gap — it loads automatically at the start of every session so Claude isn't starting from zero.
 
**d) Subagents for research**
When Claude needs to explore the codebase or research something, delegate to a subagent. The main conversation only gets the summary back — not all the file reads.
```
"Use subagents to investigate how our authentication system handles token refresh"
```
 
**e) Handoff notes between sessions**
At the end of a long session, before closing:
```
"Summarize the key decisions we've made in this session so I can load this into the next session"
```
Paste that summary into the start of your next session. You lose nothing.
 
**f) Control auto-compaction threshold**
```bash
# Set environment variable — decimal between 0 and 1
export CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=0.7   # compact early, stay fresh
export CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=0.83  # compact late, preserve more context
# Note: values above ~0.83 may not behave as expected in some versions
```
 
---
 
### Caveat 2: "Rush to Completion" — Claude Fabricates Instead of Checking
 
Claude can exhibit a pattern where it confidently answers without actually verifying — fabricating API versions, package names, commit SHAs, or GUIDs instead of looking them up. This is particularly dangerous for anything version-specific or precise.
 
**Where it happens most:**
- Specific API versions or method signatures
- Package names and dependency versions
- Commit SHAs, GUIDs, identifiers
- External service behaviours
 
**Solutions:**
 
- Explicitly ask Claude to verify before writing: *"Check the Gradle docs for the current version before proceeding"*
- Add `"ultrathink"` to your prompt — forces more reasoning budget upfront
- *"Prove to me this works before making a PR"*
- Interrupt early if it heads the wrong direction — give it a more constrained sub-problem
- Use hooks to block commits unless tests pass (see Section 6)
 
---
 
### Caveat 3: The Convergence Cliff — Complex Codebases Breaking Down
 
Once an AI-assisted codebase reaches a certain size and complexity, it enters a state where fixing one bug causes another. No amount of prompting salvages it at that point. The fix is architectural guardrails *before* you hit that line, not after.
 
**Solutions:**
 
**a) Invest in guardrails first**
Strong typing (Java generics, TypeScript), linting, comprehensive tests. Claude respects these constraints and can't silently break them.
 
**b) Pick the right agentic pattern for each task**
Claude Code has 5 distinct workflow patterns — using the wrong one wastes tokens and causes coordination problems:
 
| Pattern | When to use |
|---|---|
| **Sequential** (default) | Single focused tasks — use this for everything to start |
| **Subagents** | Research, file exploration, isolated subtasks |
| **Agent teams** | Genuinely parallel, independent work (3-4x token cost) |
| **Headless (`-p` flag)** | Fully automated, no interaction — for CI/CD pipelines |
| **Scheduled tasks** | Recurring jobs (PR reviews, dependency audits) — runs even when laptop is off |
 
> The biggest mistake: jumping straight to agent teams for tasks a single sequential session handles perfectly. A well-crafted single prompt with Plan Mode often beats a poorly coordinated team of agents.
 
**c) Git worktrees for parallel agents**
When running multiple agents in parallel, use Git worktrees so agents work in isolated branches and don't step on each other's files.
 
---
 
### Caveat 4: Security & Permissions — The `--dangerously-skip-permissions` Trap
 
Many developers enable this flag for convenience but it removes all guardrails — Claude can execute any command without asking permission.
 
**The better solution: Docker + explicit allow/deny lists**
 
In `.claude/settings.json`:
```json
{
  "allowedTools": [
    "Bash(./gradlew *)",
    "Bash(git add *)",
    "Bash(git commit *)",
    "Bash(git push *)"
  ],
  "deniedTools": [
    "Bash(rm -rf *)",
    "Bash(curl * | bash)",
    "Bash(sudo *)"
  ]
}
```
 
Start with a minimal allow list. Every time Claude asks permission on something routine, add it. Every time you think "that command could cause problems," add it to the denied list. The settings file is version-controlled — your whole team shares the same guardrails.
 
---
 
### Caveat 5: Cross-Session Amnesia — Claude Forgets Everything
 
Every new session starts with an empty context window. All your architectural decisions, debugging history, and context from yesterday are gone unless you explicitly preserve them.
 
**Solutions:**
 
**a) Two-file memory system**
 
| File | Purpose | What goes in it |
|---|---|---|
| `CLAUDE.md` | Stable, permanent context | Architecture, code style, build commands, conventions |
| `memory.md` or `CHANGELOG.md` | Evolving context | Current status, recent decisions, what was tried, what was ruled out |
 
Ask Claude to update `memory.md` at the end of productive sessions:
```
"Update memory.md with the key decisions and current status from this session"
```
 
**b) Gemini CLI as a web-access fallback**
Claude Code's WebFetch tool can't access all sites (e.g. Reddit, some private URLs). You can create a skill that tells Claude to delegate to Gemini CLI as a fallback — Gemini has broader web access. This uses the tmux pattern to start a session, send commands, and capture output.
 
---
 
### Caveat 6: MCP Tool Selection Breaks Down at Scale (>20 tools)
 
Covered in detail in Section 4, but summarised here for completeness:
 
| Tools | What you need |
|---|---|
| < 10 | Good descriptions are enough |
| 10–20 | Good descriptions + subagents with focused tool sets |
| 20–50 | Consider RAG-MCP or mcp-use library |
| 50+ | RAG-MCP is essential |
 
---
 
### Quick Caveats Summary
 
```
Problem                      → Solution
──────────────────────────────────────────────────────────────────
Context fills up             → Targeted file inclusion
                               /compact proactively
                               Subagents for research
                               Handoff notes between sessions
                               CLAUDE_AUTOCOMPACT_PCT_OVERRIDE
 
Claude fabricates            → Ask it to verify first
                               "Prove to me this works"
                               Interrupt early + ultrathink
 
Complex codebase breaks      → Type systems + linting first
                               Pick right agentic pattern
                               Git worktrees for parallelism
 
Security/permissions         → Docker sandbox + allow/deny lists
                               Never rely on skip-permissions alone
 
Cross-session amnesia        → CLAUDE.md (stable context)
                               memory.md (evolving context)
                               Handoff summaries at session end
 
Too many MCP tools           → Better descriptions (<20 tools)
                               Subagents with focused tool sets
                               RAG-MCP / mcp-use (>20 tools)
```
 
---
 
## 13. RAG-MCP — Semantic Tool Filtering
 
### First: What is RAG?
 
Before RAG-MCP makes sense, you need to understand plain **RAG (Retrieval-Augmented Generation)**.
 
It's a pattern where instead of relying on what an LLM has memorized during training, you **retrieve relevant information from an external source at query time** and inject it into the prompt — like an open-book exam instead of a closed-book one.
 
```
Traditional LLM:
  User asks → LLM answers from memory → may be wrong or stale
 
RAG:
  User asks → retrieve relevant docs → inject into prompt → LLM answers with real context
```
 
RAG works in 3 steps:
 
```
1. EMBED    — Convert documents into vectors (numbers capturing meaning)
              Store in a vector database (Pinecone, Weaviate, FAISS, ChromaDB)
 
2. RETRIEVE — Embed the user's query. Find the most semantically similar
              document vectors in the database (top-k nearest neighbours)
 
3. INJECT   — Pass the retrieved documents into the LLM prompt as context
              before generating an answer
```
 
---
 
### What is RAG-MCP?
 
RAG-MCP applies the exact same retrieval idea — but **to tool descriptions instead of documents**.
 
> **Classic RAG** = retrieve relevant *documents* for a query
> **RAG-MCP** = retrieve relevant *tools* for a query
> Same idea. Different thing being retrieved.
 
Instead of giving Claude all 30+ tool descriptions upfront, you:
1. Store all tool descriptions in a vector database
2. When a query arrives, semantically search for the most relevant tools
3. Only give Claude the top 3-5 matching tools
 
```
User: "Find requirements about the login feature"
              ↓
   Embed the query into a vector
              ↓
   Semantic search across all tool description vectors
              ↓
   Top 3 matches: search_docs, read_doc, list_docs
              ↓
   Only these 3 tools given to Claude (not all 30+)
              ↓
   Claude picks correctly almost every time
```
 
---
 
### The Architecture
 
```
┌────────────────────────────────────────────────────────────┐
│                 OFFLINE (One-time setup)                   │
│                                                            │
│  Tool descriptions → Embedding Model → Vector Database     │
│                                                            │
│  "Search requirement docs" → [0.23, 0.87, 0.12, ...]      │
│  "Read a specific file"    → [0.11, 0.92, 0.34, ...]      │
│  "Run a SQL query"         → [0.76, 0.21, 0.55, ...]      │
└────────────────────────────────────────────────────────────┘
 
┌────────────────────────────────────────────────────────────┐
│                 ONLINE (Per query)                         │
│                                                            │
│  User query → Embed → Vector search → Top K tools          │
│                                   ↓                        │
│              Claude sees only those K tools                 │
│                                   ↓                        │
│              Claude picks correctly, calls tool             │
└────────────────────────────────────────────────────────────┘
```
 
---
 
### How Embeddings Work (The Core Mechanism)
 
An **embedding model** converts text into a list of numbers (a vector) capturing its *meaning*. Texts with similar meaning get similar vectors:
 
```
"Search requirement docs"     → [0.23, 0.87, 0.12, 0.45...]
"Find specs for a feature"    → [0.25, 0.84, 0.14, 0.43...]  ← very similar!
"Run a SQL query on database" → [0.76, 0.21, 0.55, 0.09...]  ← very different
```
 
When you query "Find requirements for the login feature", the embedding of that query is closest to `search_docs` — so that's the tool retrieved. `run_query` is geometrically far away in vector space, so it's filtered out.
 
**Why semantic beats keyword matching:**
Keyword matching misses synonyms and contextual equivalence. Semantic search understands that "find specs" and "search requirement docs" mean the same thing, even with no shared words.
 
---
 
### The Numbers
 
The RAG-MCP research paper results:
- **~50% reduction** in prompt tokens
- **3.2× improvement** in tool selection accuracy (43.13% vs 13.62% baseline)
 
The improvement is especially dramatic as tool count grows — without RAG-MCP, accuracy collapses past 20 tools. With RAG-MCP, accuracy stays stable regardless of how many total tools you have.
 
---
 
### Current State (Honest Assessment)
 
RAG-MCP is **research-stage** — the paper proves it works, but no official open-source implementation exists yet. The ecosystem is catching up.
 
**What you can use today:**
 
| Option | Language | What it is |
|---|---|---|
| `mcp-use` library | Python | Closest ready-to-use semantic tool search for MCP |
| LlamaIndex tool retrieval | Python | Built-in tool retrieval — apply same idea |
| LangChain tool retrieval | Python | Built-in tool retrieval with vector store |
| Spring AI + vector store | Java | Pair Spring AI tool calling with a vector store |
 
**Python example with mcp-use:**
```bash
pip install mcp-use
```
```python
from mcp_use import MCPAgent, MCPClient
 
# mcp-use handles semantic tool selection automatically
client = MCPClient.from_config(config)
agent = MCPAgent(llm=llm, client=client, max_steps=15)
result = await agent.run("Find requirements about the login feature")
```
 
---
 
### When Do You Actually Need This?
 
| Tools you have | What you need |
|---|---|
| < 10 tools | Good tool descriptions are enough |
| 10–20 tools | Good descriptions + subagents with focused tool sets |
| 20–50 tools | Consider RAG-MCP or mcp-use |
| 50+ tools | RAG-MCP is essential |
 
For a typical team starting out (requirements MCP + JIRA + Figma + Postgres = ~15 tools total), you don't need RAG-MCP yet. But knowing it exists means you won't be caught off-guard when your tool ecosystem grows.
 
---
 
### Also: RAG for Your Requirement Docs Themselves
 
A separate but related use: instead of using your MCP server's simple keyword `search_docs` tool, you could use **proper RAG** inside the MCP server — embedding your requirement docs into a vector database so Claude can find semantically relevant docs even when the exact keywords don't match.
 
```
User: "Find requirements about user identity"
         ↓
Simple keyword search → finds nothing (docs use "authentication", not "identity")
         ↓
Semantic RAG search   → finds authentication docs (same meaning, different words)
```
 
This is a natural upgrade path for your requirements MCP server as your doc library grows.
 
---
 
## 14. Prompt Caching — Understanding the Cost Model
 
### Why This Matters
 
Every time you send a message in Claude Code, the **entire conversation is re-sent to the API** — your message, Claude's previous responses, all file contents read so far, tool definitions, and your CLAUDE.md. Even typing "hey" carries the full context weight.
 
Without caching, this means paying to reprocess the same stable content on every single turn. Caching solves this.
 
---
 
### The Chef Analogy
 
Think of it like a chef who receives the same 10-page recipe book before every order. Reading the book each time wastes hours. But if the book is already sitting on the counter, open to the right page — the chef just glances at it. Same result, far less work.
 
Claude stores a processed snapshot of the **stable, unchanging parts** of your prompt. On subsequent messages it reads that snapshot instead of reprocessing from scratch.
 
---
 
### The Two Events: Cache Write vs Cache Read
 
This is what your teammate was referring to:
 
```
First message in a session (or after cache expires):
  Everything is new → CACHE WRITE
  Claude processes & stores a snapshot of stable content
  Cost: 1.25× normal input price (25% surcharge)
 
Every subsequent message (stable parts unchanged):
  Snapshot found → CACHE READ
  Claude skips reprocessing, reads snapshot directly
  Cost: 0.1× normal input price (90% cheaper!)
```
 
**The maths:** You break even after just **one cache read** following the initial write. Every read after that is pure savings.
 
| Token type | Cost multiplier |
|---|---|
| Normal input (no cache) | 1.0× baseline |
| Cache write (first time) | 1.25× |
| Cache read (all future times) | 0.1× ← **90% cheaper** |
 
**Real-world impact:** Without caching, a long Opus coding session (100 turns) can cost $50–100 in input tokens. With caching, $10–19. This is why subscription plans are economically viable.
 
---
 
### What Gets Cached
 
The stable parts of every message:
- Your CLAUDE.md content
- Claude Code's system prompt
- Tool definitions (all your MCP server tools)
- Conversation history up to the previous turn
 
What is NOT cached:
- Your new message (changes every turn)
- Command outputs from the current turn
- Anything that changes between turns
 
---
 
### The 5-Minute Expiry Rule
 
The cache expires after **5 minutes of inactivity**. Each message you send resets the timer.
 
```
Active session (messages every 30–90 seconds) → cache stays warm indefinitely
3–4 minute pause reading Claude's response   → cache still holds
15-minute meeting / lunch break              → cache EXPIRES, next message is a cold write
```
 
**Practical habit:** Stay active in a session. Batch related tasks together rather than spreading them across multiple short sessions with gaps.
 
---
 
### What BREAKS the Cache (Critical — Costs You Money)
 
Each of these forces a full cache rebuild, making your next turn 5× more expensive:
 
| Action | Why it breaks cache |
|---|---|
| Editing CLAUDE.md mid-session | Changes the stable prefix |
| Adding/removing an MCP server | Changes tool definitions |
| Switching models (`/model`) | Each model has its own separate cache |
| Going idle for >5 minutes | Cache TTL expires |
 
**Rules to follow:**
- Make all CLAUDE.md edits before starting a session, not during
- Add all MCP servers before starting a session
- If you switch tasks, use `/clear` intentionally rather than letting the cache expire with stale context
- Avoid switching models mid-session unless necessary
 
---
 
### Extended Caching (1-Hour TTL)
 
For workflows where turns are spaced more than 5 minutes apart, you can use a 1-hour TTL cache. The write cost doubles (2× instead of 1.25×), but it survives longer gaps. Breakeven is after 2 cache reads instead of 1. Useful for:
- Batch/pipeline systems reusing the same system prompt across many requests
- Teams where developers work in longer focused blocks with breaks in between
 
---
 
### Cache is Per-Model
 
Each Claude model (Opus, Sonnet, Haiku) has its own separate cache. If you switch from Opus to Sonnet mid-session, Sonnet starts cold and rebuilds its own cache from scratch.
 
---
 
## 15. Skills — Specialist Playbooks for Claude
 
### What is a Skill?
 
A skill is a **specialist playbook** — a folder containing a `SKILL.md` file with instructions Claude reads when handling a specific class of task. It's the way to teach Claude your team's conventions, workflows, and standards so it applies them automatically without you having to repeat yourself every session.
 
**The analogy:** MCP is the kitchen — knives, pots, ingredients. A skill is the recipe that tells you how to use them.
 
---
 
### Skills vs Custom Commands vs CLAUDE.md
 
| | CLAUDE.md | Custom Command | Skill |
|---|---|---|---|
| **Loaded** | Every session, always | Only when you type it | Auto when relevant, or on demand |
| **Best for** | Stable project facts | Repetitive multi-step tasks you invoke | Specialist workflows Claude applies intelligently |
| **Context cost** | Always consumes tokens | Only when invoked | Minimal at startup (~100 tokens) |
| **Team sharing** | Via git | Via git | Via git |
| **Example** | "Use constructor injection" | `/fix-issue 1234` | Spring service creation best practices |
 
The key difference from custom commands: **skills are model-invoked** — Claude automatically decides when to use them based on context. Custom commands are **user-invoked** — you explicitly type the slash command.
 
---
 
### How Skills Are Loaded — Progressive Disclosure
 
This is what makes skills efficient. Claude does NOT load all skill content at startup. Instead it loads in 3 stages:
 
```
Session start:
  Claude reads ONLY name + description of every installed skill
  (~100 tokens per skill — almost free, no context penalty)
         ↓
You ask something relevant:
  Claude recognises the skill applies based on its description
  Loads the full SKILL.md body into context
         ↓
Task needs reference files or scripts:
  Claude loads only the specific files needed for this task
  (not everything bundled in the skill folder)
```
 
This means you can have many skills installed without bloating every session's context.
 
---
 
### Where to Put Skills
 
```
~/.claude/skills/           ← Personal (available in ALL your projects)
  └── skill-name/
      └── SKILL.md
 
.claude/skills/             ← Project-specific (shared with team via git)
  └── skill-name/
      └── SKILL.md
```
 
---
 
### Anatomy of a SKILL.md
 
Every skill has two parts: YAML frontmatter (metadata) and markdown instructions.
 
```markdown
---
name: spring-service
description: >
  Create a new Spring Boot service class with constructor injection,
  proper logging, and a unit test. Use when asked to create a new
  service, component, or bean.
allowed-tools: Read Grep Bash
---
 
# Spring Service Creator
 
When creating a new Spring Boot service:
 
1. Always use constructor injection (never @Autowired field injection)
2. Annotate with @Service
3. Add SLF4J logger:
   `private static final Logger log = LoggerFactory.getLogger(X.class);`
4. Create a corresponding test in src/test/ with @ExtendWith(MockitoExtension.class)
5. Follow naming convention: XxxService.java / XxxServiceTest.java
 
## Output
- Service: src/main/java/com/yourteam/{package}/{Name}Service.java
- Test:    src/test/java/com/yourteam/{package}/{Name}ServiceTest.java
```
 
**Frontmatter fields:**
 
| Field | Required | Purpose |
|---|---|---|
| `name` | Optional | Becomes the `/slash-command` |
| `description` | **Recommended** | How Claude decides when to auto-trigger the skill |
| `allowed-tools` | Optional | Restrict which tools the skill can use |
| `disable-model-invocation` | Optional | Prevent Claude from auto-triggering (manual only) |
 
> **The description is the most important field.** A poorly written description means Claude never auto-triggers the skill even when it should.
 
---
 
### The 3 Skill Patterns
 
**Pattern A — Instructions only** *(start here)*
Just a SKILL.md with markdown. No scripts, no external files.
Good for: coding standards, commit message formatting, code review checklists, API conventions.
 
```
skills/commit-message/
  └── SKILL.md    ← just instructions
```
 
**Pattern B — Instructions + Scripts**
Add a `scripts/` folder for deterministic processing — validation, file transformation, anything requiring exact computation rather than LLM judgment.
 
```
skills/generate-entity/
  ├── SKILL.md
  └── scripts/
      └── validate-schema.py
```
 
**Pattern C — Instructions + MCP/Subagents**
For multi-step workflows involving external services. Claude orchestrates MCP tools from within the skill.
Example: read JIRA ticket → create branch → implement → open PR.
 
> **Rule:** Start with Pattern A. Add complexity only when the simple version isn't enough. Simplifying an overly complex skill is harder than adding to a simple one.
 
---
 
### Skills Useful for a Java/Spring Team
 
```
.claude/skills/
  ├── spring-service/        → Creates @Service with constructor injection + test
  ├── spring-endpoint/       → Creates REST controller + validation + integration test  
  ├── jpa-entity/            → Creates @Entity with proper JPA/Hibernate annotations
  ├── commit-message/        → Formats commits using Conventional Commits standard
  ├── pr-description/        → Generates PR descriptions from git diff + JIRA ticket
  └── implement-requirement/ → Reads requirement doc via MCP, implements the feature
```
 
---
 
### Installing Pre-built Skills
 
**Official Anthropic skills:**
```bash
npx skills add anthropics/claude-code --skill frontend-design
```
 
**Community skills** — browse and install from GitHub repositories. The community ecosystem now has thousands of published skills across every domain.
 
> **Security note:** Only install skills from trusted sources. Review the SKILL.md content before enabling — skills can contain scripts that execute code. Treat them like any open-source dependency.
 
---
 
### Using a Skill
 
Once installed, you can:
 
**Let Claude auto-trigger it** — just describe what you want:
```
"Create a new service for handling payment processing"
→ Claude reads the spring-service skill description, recognises it applies, loads and follows it
```
 
**Invoke it explicitly** — use the slash command:
```
/spring-service PaymentProcessing
```
 
**With arguments:**
```
/implement-requirement PROJ-1234
```
 
---
 
### Skills vs MCP — When to Use Which
 
A common confusion: when should something be a skill vs an MCP server?
 
| Use a Skill when... | Use MCP when... |
|---|---|
| You want to encode *how* Claude should work | You want Claude to *access* external data or systems |
| It's a workflow, convention, or playbook | It's a live data source or API |
| Example: "Always create services this way" | Example: "Read my JIRA tickets" |
| No external system needed | Needs to call an external service |
 
They are complementary. A skill can orchestrate MCP tools as part of its workflow (Pattern C above). Sentry's code review skill, for example, defines the PR analysis workflow in a skill and fetches error data via MCP.
 
---
 
## 16. Quick Reference Card
 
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
 