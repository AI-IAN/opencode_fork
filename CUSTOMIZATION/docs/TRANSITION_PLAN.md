# OpenCode Transition Plan: From Claude Code Web to Local Models

**Author:** AI-IAN
**Date:** 2025-11-08
**OpenCode Version:** 1.0.39
**Target Model:** Qwen3-VL-30B via LM Studio

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [OpenCode Architecture Overview](#opencode-architecture-overview)
3. [Feature Comparison](#feature-comparison)
4. [Current Configuration Analysis](#current-configuration-analysis)
5. [Recommended Configuration](#recommended-configuration)
6. [Workflow Transformation](#workflow-transformation)
7. [Key Features & Capabilities](#key-features--capabilities)
8. [Practical Implementation Guide](#practical-implementation-guide)
9. [Important Considerations](#important-considerations)
10. [Hybrid Workflow Strategy](#hybrid-workflow-strategy)
11. [Action Plan](#action-plan)
12. [Technical Deep Dive](#technical-deep-dive)

---

## Executive Summary

This document provides a comprehensive guide for transitioning from **Claude Code Web** to **OpenCode with locally-hosted models** (LM Studio). The goal is to maintain the productivity and capabilities you've experienced building projects like your NYC parking app and resume customizer, while gaining:

- **100% privacy** with local model execution
- **Zero API costs** (free inference after hardware investment)
- **Full customization** through open-source codebase
- **Provider flexibility** (not locked to Anthropic)
- **Terminal-native workflow** (built for developers)

### Current Setup
- **Provider:** LM Studio (OpenAI-compatible API)
- **Model:** Qwen3-VL-30B (30B parameter vision-language model)
- **Network:** LM Studio running at `http://10.2.0.2:1234/v1`

### Key Transition Points
- **Interface:** Web browser → Terminal UI (TUI)
- **File handling:** Copy/paste code → Direct file manipulation
- **Version control:** Manual git operations → Integrated git workflow
- **Customization:** Limited → Fully extensible (agents, commands, tools)

---

## OpenCode Architecture Overview

OpenCode follows a clean, modular architecture that separates concerns:

```
┌─────────────────────────────────────┐
│     USER INTERFACE LAYER            │
├───────────┬───────────┬─────────────┤
│ TUI (CLI) │  Console  │  Desktop    │
│ SolidJS   │  Astro    │  Electron   │
└───────────┴───────────┴─────────────┘
            │
            ↓
┌─────────────────────────────────────┐
│   SESSION MANAGER                   │
│   - Message storage                 │
│   - Conversation history            │
│   - State tracking                  │
│   - Todo management                 │
└──────────────┬──────────────────────┘
               │
               ↓
┌─────────────────────────────────────┐
│   AGENT SYSTEM                      │
│   - build (primary coding)          │
│   - general (research/exploration)  │
│   - plan (architecture planning)    │
│   - Custom agents via .opencode/    │
└──────────────┬──────────────────────┘
               │
               ↓
┌─────────────────────────────────────┐
│   PROVIDER SYSTEM                   │
│   - Multi-provider support          │
│   - Credential management           │
│   - Model selection                 │
│   - Vercel AI SDK integration       │
└──────────────┬──────────────────────┘
               │
               ↓
┌─────────────────────────────────────┐
│   TOOL SYSTEM                       │
│   bash, edit, read, write, grep,    │
│   glob, webfetch, lsp-*, mcp-*      │
└──────────────┬──────────────────────┘
               │
               ↓
┌─────────────────────────────────────┐
│   LLM API / LOCAL SERVER            │
│   - LM Studio (localhost:1234)      │
│   - Ollama (localhost:11434)        │
│   - Or any OpenAI-compatible API    │
└─────────────────────────────────────┘
```

### Key Components

#### 1. **Session Management** (`packages/opencode/src/session/`)
- Stores entire conversation history
- Manages message compaction to optimize tokens
- Supports undo/redo operations
- Session sharing and export
- Embedded todo tracking

#### 2. **Agent System** (`packages/opencode/src/agent/`)
Three built-in agents with different specializations:

- **build** - Primary coding agent (like Claude Code)
  - Full edit permissions
  - Bash execution
  - Tool calling
  - Default for most development tasks

- **general** - Research and exploration
  - File searching
  - Codebase analysis
  - Multi-round exploration
  - Runs as sub-agent

- **plan** - Architecture planning
  - Restricted bash access
  - Focus on design and analysis
  - Lower temperature for consistency

Custom agents can be defined in `.opencode/agent/*.md`

#### 3. **Provider System** (`packages/opencode/src/provider/`)
- **75+ supported providers** via Models.dev API
- Dynamic provider loading from:
  - Environment variables
  - Config files (global/project)
  - Stored credentials
  - Plugins with custom loaders

- **OpenAI-compatible support** for local models:
  - LM Studio
  - Ollama
  - LocalAI
  - Text Generation WebUI
  - Any server implementing OpenAI API spec

#### 4. **Tool Ecosystem** (`packages/opencode/src/tool/`)

Available tools for model to use:
- **File Operations:** read, write, edit, multiedit, patch
- **Search:** grep (ripgrep), glob (file patterns)
- **Execution:** bash (shell commands with sandboxing)
- **Web:** webfetch (HTTP requests)
- **LSP:** lsp-hover, lsp-diagnostics, lsp-completion
- **Task Management:** task, todoread, todowrite
- **MCP:** Dynamic tools from Model Context Protocol servers

#### 5. **Configuration System** (`packages/opencode/src/config/`)

Config priority (highest to lowest):
1. `OPENCODE_CONFIG` environment variable
2. Project-level `opencode.json` (git root)
3. Global `~/.config/opencode/opencode.json`
4. Environment variables via `{env:VAR_NAME}` syntax

---

## Feature Comparison

| Feature | Claude Code Web | OpenCode + LM Studio |
|---------|----------------|----------------------|
| **Hosting** | Cloud (Anthropic servers) | Self-hosted locally |
| **Models** | Claude models only | 75+ providers + local |
| **Privacy** | Data sent to Anthropic | 100% local processing |
| **Cost** | ~$3-15/million tokens | Free (after hardware) |
| **Interface** | Web browser | Terminal UI (TUI) |
| **Response Time** | ~1-3 seconds | 5-30+ seconds (local) |
| **Context Window** | 200K tokens (Sonnet 4.5) | Varies (typically 8K-128K) |
| **Tool Calling** | Native support | Model-dependent |
| **Customization** | Limited | Fully extensible |
| **Open Source** | ❌ Proprietary | ✅ 100% open source |
| **GitHub Integration** | Native | Via git CLI + gh CLI |
| **File Editing** | Code blocks in chat | Direct file manipulation |
| **Session Persistence** | Web-based | Local database |
| **Offline Work** | ❌ Requires internet | ✅ Fully offline capable |
| **Multi-provider** | ❌ Claude only | ✅ Switch anytime |
| **LSP Support** | ❌ Not available | ✅ Built-in |
| **MCP Support** | ❌ Not available | ✅ Full MCP integration |
| **Custom Agents** | ❌ Fixed behavior | ✅ User-defined agents |
| **API Access** | Web only | CLI, TUI, HTTP, SDK |

---

## Current Configuration Analysis

### Your Initial Config

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "lmstudio": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "LM Studio (local)",
      "options": {
        "baseURL": "http://10.2.0.2:1234/v1"
      },
      "models": {
        "qwen/qwen3-vl-30b": {
          "name": "Qwen3-VL-30B (local)"
        }
      }
    }
  }
}
```

### ✅ What's Correct

1. **Provider Definition**
   - Correctly uses `@ai-sdk/openai-compatible` npm package
   - Proper baseURL structure
   - Valid provider ID: `lmstudio`

2. **Network Setup**
   - LM Studio accessible via network (`10.2.0.2`)
   - Standard OpenAI-compatible port (1234)

3. **Model Definition**
   - Qwen3-VL-30B is a capable 30B parameter model
   - Supports vision (image understanding)
   - Good for multi-modal tasks

### ⚠️ What's Missing

1. **No Default Model**
   - OpenCode doesn't know which model to use by default
   - Must specify with `--model` flag or in TUI

2. **No Tool Call Configuration**
   - Missing `"tool_call": true` flag
   - Model may not properly execute function calls

3. **No Agent Configuration**
   - Default agent settings not customized
   - No permission controls defined

4. **No Small Model**
   - `small_model` used for quick tasks (titles, summaries)
   - Falls back to main model (slower, wasteful)

5. **No Cost Tracking**
   - Missing cost metadata (should be 0 for local)

6. **No Tool Permissions**
   - Tools not explicitly enabled
   - May require manual approval

---

## Recommended Configuration

Save this to `~/.config/opencode/opencode.json` or `./opencode.json`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",

  // ============================================
  // MODEL CONFIGURATION
  // ============================================

  // Primary model for coding tasks
  "model": "lmstudio/qwen/qwen3-vl-30b",

  // Smaller/faster model for lightweight tasks
  // (titles, summaries, quick responses)
  // If you have a smaller model loaded, uncomment:
  // "small_model": "lmstudio/qwen/qwen-2-7b",

  // ============================================
  // PROVIDER CONFIGURATION
  // ============================================

  "provider": {
    "lmstudio": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "LM Studio (local)",
      "options": {
        "baseURL": "http://10.2.0.2:1234/v1"
        // No API key needed for local models
      },
      "models": {
        "qwen/qwen3-vl-30b": {
          "name": "Qwen3-VL-30B (local)",
          "tool_call": true,  // Enable function calling
          "vision": true,     // Model supports vision
          "cost": {
            "input": 0,       // Free (local)
            "output": 0
          },
          "context": 32768    // Adjust based on your model
        }
      }
    }
  },

  // ============================================
  // AGENT CONFIGURATION
  // ============================================

  "agent": {
    // Primary coding agent
    "build": {
      "model": "lmstudio/qwen/qwen3-vl-30b",
      "temperature": 0.7,
      "top_p": 0.9,
      "permission": {
        "edit": "allow",     // Allow file editing
        "bash": {
          "*": "allow"       // Allow all bash commands
        },
        "webfetch": "allow"  // Allow web requests
      }
    },

    // Research/exploration agent
    "general": {
      "model": "lmstudio/qwen/qwen3-vl-30b",
      "temperature": 0.5
    },

    // Planning agent
    "plan": {
      "model": "lmstudio/qwen/qwen3-vl-30b",
      "temperature": 0.3,  // Lower temp for consistent planning
      "permission": {
        "edit": "deny",    // Read-only for planning
        "bash": {
          "ls": "allow",
          "find": "allow",
          "cat": "allow"
        }
      }
    }
  },

  // ============================================
  // TOOL CONFIGURATION
  // ============================================

  "tools": {
    // File operations
    "read": true,
    "write": true,
    "edit": true,
    "multiedit": true,

    // Code search
    "grep": true,
    "glob": true,

    // Execution
    "bash": true,

    // Web access
    "webfetch": true,

    // LSP integration
    "lsp-hover": true,
    "lsp-diagnostics": true,
    "lsp-completion": true,

    // Task management
    "task": true,
    "todowrite": true,
    "todoread": true
  },

  // ============================================
  // UI CONFIGURATION
  // ============================================

  "theme": "opencode",  // or "claude", "dark", "light"

  // ============================================
  // CUSTOM COMMANDS
  // ============================================

  "command": {
    // Custom commands go here
    // Also can be defined in .opencode/command/*.md
  },

  // ============================================
  // MCP SERVERS (optional)
  // ============================================

  "mcp": {
    // Example: GitHub MCP server
    // "github": {
    //   "type": "local",
    //   "command": ["npx", "@modelcontextprotocol/server-github"],
    //   "env": {
    //     "GITHUB_TOKEN": "{env:GITHUB_TOKEN}"
    //   }
    // }
  }
}
```

---

## Workflow Transformation

### Before: Claude Code Web Workflow

```
1. Open browser → claude.ai
2. Start new conversation
3. Type/paste project requirements
4. Claude generates code in chat bubbles
5. Copy each code block manually
6. Paste into local files
7. Create directory structure
8. Fix import paths
9. Test locally
10. Commit to git manually
11. Push to GitHub
```

**Pain Points:**
- ❌ Manual copy/paste for every file
- ❌ Lost formatting sometimes
- ❌ No direct file editing (regenerate entire files)
- ❌ Git operations separate from AI workflow
- ❌ No undo/redo for AI changes

### After: OpenCode Workflow

```bash
# 1. Navigate to project
cd ~/projects/my-new-app

# 2. Initialize git (if needed)
git init

# 3. Start OpenCode TUI
opencode tui

# 4. Natural conversation
> "Build a full-stack NYC parking app with:
  - React + TypeScript frontend
  - Express backend
  - PostgreSQL database
  - NYC Open Data API integration
  - Real-time parking availability
  - Price comparison
  - User notifications"

# 5. OpenCode automatically:
#    ✓ Creates directory structure
#    ✓ Writes all files (frontend, backend, DB schema)
#    ✓ Installs dependencies (npm install)
#    ✓ Sets up environment files
#    ✓ Runs initial tests
#    ✓ All changes in your local directory

# 6. Iterate naturally
> "Add rate limiting to the API"
#    ✓ OpenCode edits files with diffs shown
#    ✓ Adds rate-limit middleware
#    ✓ Updates tests

# 7. Commit (OpenCode can do this too!)
> "Commit these changes with a good message"
#    ✓ git add .
#    ✓ git commit -m "feat: NYC parking app with real-time data"
#    ✓ git push
```

**Benefits:**
- ✅ Zero copy/paste
- ✅ Direct file manipulation
- ✅ Diffs shown for every edit
- ✅ Git integration
- ✅ Undo/redo support
- ✅ Session persistence

---

## Key Features & Capabilities

### 1. Direct File Manipulation

```
You: "Add error handling to app.py"

OpenCode shows diff:
────────────────────────────────────
 app.py
────────────────────────────────────
  import flask
+ import logging
+ from flask import jsonify

  app = flask.Flask(__name__)
+ logger = logging.getLogger(__name__)

  @app.route('/api/parking')
  def get_parking():
-     data = fetch_nyc_data()
-     return data
+     try:
+         data = fetch_nyc_data()
+         return jsonify(data)
+     except Exception as e:
+         logger.error(f"Failed to fetch: {e}")
+         return jsonify({"error": str(e)}), 500
────────────────────────────────────
```

### 2. Persistent Sessions

```bash
# List all sessions
$ opencode sessions

Sessions:
  abc123  NYC Parking App          2 hours ago
  def456  Resume Customizer        1 day ago
  ghi789  Portfolio Website        3 days ago

# Resume any session
$ opencode tui --session abc123

# Share session
$ opencode share abc123
→ https://opencode.ai/session/abc123
```

### 3. Custom Slash Commands

Create `.opencode/command/deploy.md`:

```markdown
Deploy the application to production:

1. Run full test suite (pytest)
2. Build production bundle (npm run build)
3. Run security audit (npm audit)
4. Commit any pending changes
5. Push to GitHub
6. Trigger deployment webhook
7. Monitor deployment logs

Report status at each step.
```

Usage:
```
You: /deploy
OpenCode: Running deployment sequence...
         ✓ Tests passed (47 tests)
         ✓ Production build complete
         ✓ No security vulnerabilities
         ✓ Changes committed
         ✓ Pushed to main
         ✓ Deployment triggered
         ✓ App live at https://...
```

### 4. Custom Agents

Create `.opencode/agent/frontend-expert.md`:

```markdown
You are a frontend development expert specializing in:
- React with TypeScript
- Modern hooks-based architecture
- TailwindCSS for styling
- Accessibility (WCAG 2.1 AA)
- Performance optimization

Always:
- Use functional components
- Implement proper prop types
- Add JSDoc comments
- Write comprehensive tests
- Follow React best practices

Never:
- Use class components
- Inline styles (use Tailwind)
- Skip accessibility attributes
```

Usage:
```bash
# In TUI, switch agent
/agent frontend-expert

You: "Build a responsive navbar component"
# Agent follows the custom prompt guidelines
```

### 5. MCP Integration

Add GitHub MCP server to `opencode.json`:

```json
{
  "mcp": {
    "github": {
      "type": "local",
      "command": ["npx", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "{env:GITHUB_TOKEN}"
      }
    }
  }
}
```

Now OpenCode can:
- Create/close GitHub issues
- Manage pull requests
- Search repositories
- Update GitHub Actions
- All through natural language

### 6. LSP Integration (Code Intelligence)

Out-of-the-box support for:
- **Diagnostics:** Linting errors, type errors
- **Hover:** Type information, documentation
- **Completion:** Autocomplete suggestions

OpenCode automatically:
```
You: "Fix the type errors in UserService.ts"

OpenCode:
1. Runs LSP diagnostics
2. Identifies: Property 'email' does not exist on type 'User'
3. Fixes the interface definition
4. Re-runs diagnostics to verify
```

### 7. Multi-Model Support

Switch models on the fly:

```bash
# In TUI
/model lmstudio/qwen/qwen3-vl-30b    # Your local model
/model anthropic/claude-sonnet-4.5   # Cloud model (if configured)
/model openai/gpt-4                   # OpenAI (if configured)

# Or in command
opencode run --model lmstudio/qwen/qwen3-vl-30b "Build a calculator"
```

### 8. Session Compaction

Automatically optimizes token usage:

```
Original session: 50,000 tokens (approaching context limit)
After compaction: 15,000 tokens (old messages summarized)

Behavior preserved:
- Recent messages kept verbatim
- Old tool calls and code preserved
- Context maintained for coherent conversation
```

---

## Practical Implementation Guide

### Phase 1: Setup & Installation (Day 1)

#### Step 1: Install OpenCode

```bash
# Option 1: Quick install
curl -fsSL https://opencode.ai/install | bash

# Option 2: npm
npm install -g opencode-ai@latest

# Option 3: Package manager (macOS)
brew install opencode

# Verify installation
opencode --version
```

#### Step 2: Configure LM Studio Connection

```bash
# Create config directory
mkdir -p ~/.config/opencode

# Copy your enhanced config
cp CUSTOMIZATION/configs/lmstudio.json ~/.config/opencode/opencode.json

# Verify LM Studio is running
curl http://10.2.0.2:1234/v1/models

# Expected output:
# {
#   "object": "list",
#   "data": [
#     {
#       "id": "qwen/qwen3-vl-30b",
#       ...
#     }
#   ]
# }
```

#### Step 3: Test Basic Functionality

```bash
# Simple test
opencode run "What is 2+2?"

# File operation test
opencode run "List all Python files in current directory"

# Code generation test
opencode run "Create a hello.py that prints 'Hello, OpenCode!'"
```

#### Step 4: Launch TUI

```bash
opencode tui

# Keyboard shortcuts:
# Ctrl+P - Model selection
# Ctrl+N - New session
# Ctrl+R - Browse sessions
# Ctrl+D - Exit
# ? - Help
```

### Phase 2: First Project (Days 2-3)

**Project:** Simple Todo CLI App

This familiarizes you with OpenCode's file manipulation and workflow.

```bash
# Create project directory
mkdir ~/projects/todo-cli
cd ~/projects/todo-cli
git init

# Start OpenCode
opencode tui
```

**Conversation:**

```
You: "Build a Python CLI todo app with these features:

Core Functionality:
- Add todos
- Remove todos by ID
- List all todos
- Mark todos as complete
- Filter by status (all/active/completed)

Technical Requirements:
- Use Click library for CLI
- Store data in JSON file (todos.json)
- Use Rich library for colored output
- Add proper error handling
- Include pytest tests
- Add README with usage instructions

Project structure:
todo_cli/
├── todo.py          # Main CLI
├── storage.py       # JSON storage logic
├── models.py        # Todo data models
├── tests/           # Pytest tests
├── requirements.txt
└── README.md"

OpenCode will:
1. Create directory structure
2. Write all files
3. Show you diffs
4. Set up virtual environment (if requested)
5. Run initial tests

You can then iterate:
"Add a 'priority' field (low/medium/high) to todos"
"Add due date support"
"Export todos to CSV"
```

### Phase 3: Replicate Past Project (Week 1)

**Choose one:** NYC Parking App or Resume Customizer

#### Example: NYC Parking App Rebuild

```bash
mkdir ~/projects/nyc-parking-v2
cd ~/projects/nyc-parking-v2
git init
opencode tui
```

**Comprehensive prompt:**

```
You: "I'm rebuilding my NYC parking application. Here's the spec:

FRONTEND (React + TypeScript)
- Interactive map using Mapbox GL JS
- Real-time parking spot availability
- Filter by:
  - Price range
  - Distance from location
  - Parking type (street/garage/lot)
- Price comparison table
- User location detection
- Mobile-responsive design with TailwindCSS

BACKEND (Node.js + Express)
- REST API endpoints:
  - GET /api/parking/nearby?lat=&lng=&radius=
  - GET /api/parking/prices
  - GET /api/parking/availability
- Integration with NYC Open Data API
- Rate limiting (100 req/hour per IP)
- Caching (Redis) for API responses
- Error handling and logging
- CORS configuration

DATA
- NYC Open Data API for:
  - Parking meters
  - Parking lots
  - Garage locations
  - Pricing information

INFRASTRUCTURE
- Docker setup for local development
- Environment variable management
- Database: PostgreSQL for user favorites
- Testing: Jest + React Testing Library
- CI/CD: GitHub Actions

FEATURES
- Save favorite locations
- Price alerts (notify when price drops)
- Historical pricing data
- Parking duration calculator

Start with the project structure and basic setup."
```

OpenCode will systematically build the entire application.

### Phase 4: Advanced Customization (Week 2+)

#### Create Project-Specific Agent

`.opencode/agent/fullstack-nyc.md`:

```markdown
You are a full-stack expert for the NYC Parking App.

Tech Stack:
- Frontend: React 18, TypeScript, TailwindCSS, Mapbox
- Backend: Node.js, Express, PostgreSQL, Redis
- Testing: Jest, React Testing Library, Supertest
- Infrastructure: Docker, GitHub Actions

Code Standards:
- TypeScript strict mode
- ESLint + Prettier
- 80%+ test coverage
- Semantic commit messages
- API documentation with OpenAPI

NYC Open Data APIs:
- Parking Meters: https://data.cityofnewyork.us/...
- Parking Lots: https://data.cityofnewyork.us/...
- Remember: Rate limits, caching required

Always:
- Validate API responses
- Handle rate limiting gracefully
- Cache aggressively (24hr TTL for static data)
- Log all API failures
- Use TypeScript for type safety
```

#### Custom Deploy Command

`.opencode/command/deploy-parking.md`:

```markdown
Deploy NYC Parking App to production:

1. Run full test suite
   ```bash
   npm run test:coverage
   ```
   Ensure 80%+ coverage

2. Build frontend
   ```bash
   npm run build:frontend
   ```

3. Build backend
   ```bash
   npm run build:backend
   ```

4. Run security audit
   ```bash
   npm audit --production
   ```

5. Build Docker images
   ```bash
   docker build -t nyc-parking:latest .
   ```

6. Push to registry
   ```bash
   docker push registry.example.com/nyc-parking:latest
   ```

7. Update Kubernetes deployment
   ```bash
   kubectl set image deployment/nyc-parking app=nyc-parking:latest
   ```

8. Monitor rollout
   ```bash
   kubectl rollout status deployment/nyc-parking
   ```

Report status and any failures at each step.
```

---

## Important Considerations

### Model Performance: Qwen3-VL-30B

**Capabilities:**
- ✅ 30B parameters (capable for most tasks)
- ✅ Vision support (can analyze images)
- ✅ Tool calling (with proper config)
- ✅ Code generation
- ✅ Multi-language support

**Limitations vs Claude Sonnet 4.5:**
- ⚠️ Response quality may be lower
- ⚠️ Tool calling might be less reliable
- ⚠️ Context window typically smaller (32K vs 200K)
- ⚠️ Slower inference (local hardware)

**Performance Tips:**
1. **Test tool calling thoroughly**
   ```bash
   opencode run "List files, then read package.json"
   # Verify it uses tools correctly
   ```

2. **Adjust temperature for task type**
   - Code generation: 0.7
   - Planning/architecture: 0.3
   - Creative tasks: 0.9

3. **Monitor context usage**
   ```bash
   # In TUI, check session token count
   # Use /compact to summarize old messages
   ```

### Hardware Requirements

**For 30B Model:**
- **GPU (Recommended):**
  - VRAM: 20GB+ (RTX 3090, RTX 4090, A100)
  - Inference: ~1-3 seconds per response

- **CPU (Fallback):**
  - RAM: 32GB+ (64GB recommended)
  - Inference: 10-30+ seconds per response
  - Painful for interactive use

**Optimization:**
- Use quantized models (Q4, Q5) to reduce memory
- Consider smaller models for faster iteration:
  - Qwen 2.5 7B/14B
  - Llama 3.1 8B
  - Mistral 7B

### Network Configuration

Your LM Studio at `10.2.0.2:1234`:

**Verify connectivity:**
```bash
# Test latency
time curl -s http://10.2.0.2:1234/v1/models > /dev/null

# Should be <100ms for local network
```

**Firewall:**
```bash
# Ensure port 1234 is open
# On LM Studio machine:
sudo ufw allow 1234/tcp  # Linux
# Or configure Windows Firewall
```

**Recommendation:**
- Run OpenCode on same machine as LM Studio for best performance
- Use `http://127.0.0.1:1234/v1` for local
- Network setup only needed for remote access

### Limitations vs Claude Code Web

| Aspect | Limitation | Mitigation |
|--------|-----------|------------|
| **GitHub Integration** | No native UI | Use `gh` CLI + custom commands |
| **Model Quality** | Local model < Claude | Use Claude for complex tasks |
| **Speed** | Slower (local inference) | Smaller models, GPU acceleration |
| **Context Window** | Typically smaller | Session compaction, focused prompts |
| **Tool Calling** | Model-dependent reliability | Test thoroughly, fallback to Claude |
| **Collaboration** | Local sessions | Share via `opencode share <session>` |
| **Mobile Access** | TUI not mobile-friendly | Use web console (packages/console/) |

---

## Hybrid Workflow Strategy

**Recommended approach:** Don't choose one exclusively.

### Use OpenCode For:

1. **Private/Sensitive Projects**
   - Client work with NDAs
   - Personal projects with sensitive data
   - Experiments you don't want logged

2. **Learning & Experimentation**
   - Testing new frameworks
   - Code exploration
   - Offline development

3. **Cost-Sensitive Projects**
   - High iteration count
   - Large codebases (many tokens)
   - Long-running conversations

4. **Customization Needs**
   - Custom agents/commands
   - MCP integrations
   - Specialized workflows

### Use Claude Code Web For:

1. **Complex Architecture**
   - Large-scale system design
   - Performance-critical code
   - Advanced algorithms

2. **Time-Sensitive Work**
   - Quick prototypes
   - Client demos
   - Production bug fixes

3. **Maximum Quality**
   - Critical business logic
   - Security-sensitive code
   - Public-facing APIs

### Hybrid Example Workflow

**Week 1-2: Prototyping**
- Use OpenCode + LM Studio
- Rapid iteration
- Explore ideas
- Build basic structure
- Cost: $0

**Week 3-4: Production Polish**
- Switch to Claude Code Web
- Refine architecture
- Optimize performance
- Add comprehensive tests
- Security hardening
- Cost: $5-20 (depending on usage)

**Maintenance:**
- OpenCode for routine changes
- Claude for major refactors

---

## Action Plan

### Week 1: Foundation

**Day 1: Setup**
- [ ] Install OpenCode
- [ ] Configure LM Studio connection
- [ ] Test basic commands
- [ ] Explore TUI interface
- [ ] Verify tool calling works

**Day 2-3: First Project**
- [ ] Build Todo CLI app (guided above)
- [ ] Practice file editing workflow
- [ ] Test git integration
- [ ] Experience session persistence
- [ ] Note any pain points

**Day 4-5: Documentation**
- [ ] Document your setup process
- [ ] Note performance characteristics
- [ ] Test different temperature settings
- [ ] Compare output quality to Claude
- [ ] Create troubleshooting notes

### Week 2: Intermediate

**Day 6-7: Past Project Rebuild**
- [ ] Choose project (NYC Parking or Resume Customizer)
- [ ] Rebuild with OpenCode
- [ ] Compare development time
- [ ] Evaluate code quality
- [ ] Note differences in workflow

**Day 8-9: Customization**
- [ ] Create 2-3 custom commands
- [ ] Define project-specific agent
- [ ] Set up git workflow commands
- [ ] Test MCP integration (optional)

**Day 10: Evaluation**
- [ ] Compare OpenCode vs Claude Code Web
- [ ] Measure performance (speed, quality)
- [ ] Decide on hybrid strategy
- [ ] Document decision points

### Week 3: Advanced

**Day 11-12: New Project**
- [ ] Start fresh project with OpenCode
- [ ] Use custom agents/commands
- [ ] Full end-to-end workflow
- [ ] Deploy to production

**Day 13-14: Optimization**
- [ ] Fine-tune configuration
- [ ] Optimize model settings
- [ ] Create project templates
- [ ] Document best practices

### Week 4: Mastery

**Day 15-16: Integration**
- [ ] Set up MCP servers
- [ ] GitHub integration via MCP
- [ ] Custom tool development (if needed)
- [ ] Advanced session management

**Day 17-18: Sharing Knowledge**
- [ ] Document your workflow
- [ ] Create video walkthrough
- [ ] Share on Discord/Twitter
- [ ] Contribute back to OpenCode

### Long-term (Month 2+)

- [ ] Contribute custom agents to community
- [ ] Report bugs/feature requests
- [ ] Optimize local model setup
- [ ] Explore other local models
- [ ] Build OpenCode plugins

---

## Technical Deep Dive

### Provider System Architecture

OpenCode's provider system is highly flexible:

**File:** `packages/opencode/src/provider/provider.ts`

```typescript
// Provider loading priority:
1. Custom loaders (plugins)
2. Config file (opencode.json)
3. Environment variables
4. Stored credentials (~/.local/share/opencode/auth.json)

// Example provider structure:
interface Provider {
  npm: string;           // e.g., "@ai-sdk/openai-compatible"
  name: string;          // Display name
  options: {
    baseURL?: string;    // API endpoint
    apiKey?: string;     // Credentials
    headers?: object;    // Custom headers
  };
  models: {
    [modelId: string]: {
      name: string;
      tool_call?: boolean;
      vision?: boolean;
      cost?: { input: number; output: number };
      context?: number;
    };
  };
}
```

**Your LM Studio Provider:**

```typescript
{
  npm: "@ai-sdk/openai-compatible",  // Uses OpenAI SDK
  options: {
    baseURL: "http://10.2.0.2:1234/v1"  // LM Studio endpoint
  }
}
```

**How it works:**
1. OpenCode loads provider config
2. Dynamically imports `@ai-sdk/openai-compatible`
3. Creates model instance: `createOpenAI({ baseURL: "..." })`
4. Uses Vercel AI SDK's `streamText()` for inference
5. Handles streaming, tool calls, errors

### Session Storage

**Location:** `~/.local/share/opencode/sessions/`

**Format:** SQLite database

```sql
-- sessions table
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  title TEXT,
  model TEXT,
  created_at INTEGER,
  updated_at INTEGER,
  metadata JSON
);

-- messages table
CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  session_id TEXT,
  role TEXT,  -- 'user', 'assistant', 'system'
  content JSON,
  tool_calls JSON,
  created_at INTEGER,
  FOREIGN KEY (session_id) REFERENCES sessions(id)
);
```

**Session Compaction:**

When session grows large (>50K tokens):
1. Identify old messages (before last 10 exchanges)
2. Generate summary of old content
3. Replace old messages with summary
4. Keep recent messages verbatim
5. Preserve all tool calls (for context)

### Tool Execution Flow

```typescript
// 1. Model requests tool call
{
  "role": "assistant",
  "content": "",
  "tool_calls": [
    {
      "id": "call_123",
      "type": "function",
      "function": {
        "name": "read",
        "arguments": "{\"file_path\": \"/path/to/file.py\"}"
      }
    }
  ]
}

// 2. OpenCode routes to tool handler
// File: packages/opencode/src/tool/read.ts
async function execute({ file_path }) {
  const content = await fs.readFile(file_path, 'utf-8');
  return {
    success: true,
    content: content,
    metadata: { lines: content.split('\n').length }
  };
}

// 3. Result returned to model
{
  "role": "tool",
  "tool_call_id": "call_123",
  "content": "def hello():\n    print('Hello')\n"
}

// 4. Model continues with tool result
```

### Agent Permission System

```typescript
// File: packages/opencode/src/agent/agent.ts
interface AgentPermissions {
  edit: "allow" | "deny" | "prompt";
  bash: {
    [command: string]: "allow" | "deny" | "prompt";
  };
  webfetch: "allow" | "deny" | "prompt";
}

// Example: Plan agent (read-only)
{
  edit: "deny",
  bash: {
    "ls": "allow",
    "cat": "allow",
    "find": "allow",
    "*": "deny"  // Deny all others
  }
}

// Example: Build agent (full access)
{
  edit: "allow",
  bash: {
    "*": "allow"  // Allow all commands
  },
  webfetch: "allow"
}
```

### MCP Integration

**Model Context Protocol** extends OpenCode with external tools.

**Example:** GitHub MCP Server

```typescript
// Config
{
  "mcp": {
    "github": {
      "type": "local",
      "command": ["npx", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "{env:GITHUB_TOKEN}"
      }
    }
  }
}

// MCP server exposes tools:
- create_issue
- close_issue
- create_pull_request
- merge_pull_request
- search_repositories
- etc.

// These become available to the model automatically
```

**File:** `packages/opencode/src/mcp/index.ts`

The MCP client:
1. Spawns MCP server process
2. Establishes JSON-RPC connection
3. Discovers available tools
4. Registers tools with OpenCode
5. Routes tool calls to MCP server

---

## Troubleshooting

### Common Issues

#### 1. "Model not found"

```bash
# Check LM Studio is running
curl http://10.2.0.2:1234/v1/models

# Verify model ID matches config
# In config: "qwen/qwen3-vl-30b"
# Must match LM Studio model ID exactly
```

#### 2. Slow responses

```bash
# Check LM Studio hardware acceleration
# GPU should be at 90%+ utilization during inference

# Try smaller model
# 7B model ~5x faster than 30B

# Reduce context
/compact  # In TUI, compress session
```

#### 3. Tool calls not working

```json
// Add to model config:
{
  "models": {
    "qwen/qwen3-vl-30b": {
      "tool_call": true  // ← Add this
    }
  }
}

// Some models don't support function calling
// Test with: opencode run "List files then read one"
```

#### 4. Network errors

```bash
# Test connectivity
ping 10.2.0.2
curl -v http://10.2.0.2:1234/v1/models

# Check firewall
sudo ufw status  # Linux
# Windows: Check Windows Defender Firewall

# Try local instead
# Change baseURL to: http://127.0.0.1:1234/v1
```

#### 5. Permission denied errors

```bash
# Check OpenCode data directory
ls -la ~/.local/share/opencode

# Fix permissions
chmod -R 755 ~/.local/share/opencode

# Check git permissions
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## Appendix: Useful Commands

### OpenCode CLI

```bash
# Basic usage
opencode run "Your prompt here"
opencode run --model lmstudio/qwen/qwen3-vl-30b "Prompt"
opencode run --agent plan "Analyze this codebase"

# TUI
opencode tui
opencode tui --session <session-id>
opencode tui --model <provider/model>

# Session management
opencode sessions                    # List all
opencode session <id>                # Show details
opencode session <id> --export       # Export to JSON
opencode share <id>                  # Generate share link

# Configuration
opencode models                      # List available models
opencode auth                        # Manage credentials
opencode config                      # Show current config

# Server mode
opencode serve                       # Start HTTP server
opencode serve --port 3000           # Custom port

# Utilities
opencode --version
opencode --help
```

### TUI Keyboard Shortcuts

```
Navigation:
  ↑/↓       Scroll messages
  Ctrl+U/D  Page up/down
  Home/End  Top/bottom

Session:
  Ctrl+N    New session
  Ctrl+R    Browse sessions
  Ctrl+S    Save session
  Ctrl+L    Clear screen

Model:
  Ctrl+P    Select model
  Ctrl+A    Select agent

Editing:
  Ctrl+E    Open in editor
  Ctrl+Z    Undo
  Ctrl+Y    Redo

Other:
  /         Command mode
  ?         Help
  Ctrl+D    Exit
```

### Slash Commands (in TUI)

```
/model <provider/model>    Switch model
/agent <agent-name>        Switch agent
/compact                   Compact session
/export                    Export session
/share                     Share session
/clear                     Clear screen
/help                      Show help

# Custom commands from .opencode/command/
/deploy                    Your custom deploy
/test                      Your custom test
# etc.
```

---

## Resources

### Official Documentation
- **Main Docs:** https://opencode.ai/docs
- **Providers:** https://opencode.ai/docs/providers
- **Configuration:** https://opencode.ai/docs/config
- **Agents:** https://opencode.ai/docs/agents
- **MCP:** https://opencode.ai/docs/mcp

### Community
- **Discord:** https://opencode.ai/discord
- **GitHub:** https://github.com/sst/opencode
- **Twitter:** https://x.com/opencode

### LM Studio
- **Website:** https://lmstudio.ai
- **Models:** https://huggingface.co/models
- **Docs:** https://lmstudio.ai/docs

### Model Context Protocol
- **Spec:** https://modelcontextprotocol.io
- **Servers:** https://github.com/modelcontextprotocol/servers
- **SDK:** https://github.com/modelcontextprotocol/sdk

---

**End of Transition Plan**

*This document will be updated as you progress through your OpenCode journey. Add notes, findings, and customizations in the sections above.*

**Last Updated:** 2025-11-08
**Version:** 1.0
**Status:** Initial Planning Phase
