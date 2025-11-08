# OpenCode Examples & Workflows

This directory contains example projects, workflows, and templates to help you get started with OpenCode.

## Example Custom Commands

These are examples you can copy to `.opencode/command/` in your projects.

### Full-Stack Development

**`/fullstack-init`** - Initialize a full-stack project
- Sets up React frontend + Express backend
- Configures TypeScript, ESLint, Prettier
- Creates Docker setup
- Initializes git repository

**`/deploy`** - Full deployment workflow
- Runs tests
- Builds production bundles
- Creates Docker images
- Pushes to registry
- Updates deployment

### GitHub Workflow

**`/pr-create`** - Create pull request
- Commits current changes
- Pushes to branch
- Creates PR with description
- Links related issues

**`/issue-fix`** - Link work to GitHub issue
- Fetches issue details
- Creates branch
- Commits with issue reference
- Creates PR

### Testing & Quality

**`/test-all`** - Comprehensive test suite
- Unit tests
- Integration tests
- E2E tests
- Coverage report

**`/quality-check`** - Code quality audit
- Linting
- Type checking
- Security audit
- Bundle size analysis

## Example Custom Agents

These are examples you can copy to `.opencode/agent/` in your projects.

### `frontend-expert.md`
Specialized React + TypeScript frontend development

### `backend-api.md`
RESTful API development with Node.js/Express

### `devops.md`
Docker, Kubernetes, CI/CD focused agent

### `data-science.md`
Python, Jupyter, data analysis focused

## Example Projects

### Todo CLI App
Simple Python CLI application to learn OpenCode basics

**Features:**
- Click library for CLI
- JSON storage
- Rich library for output
- Pytest tests

**Prompt:**
See `prompts/todo-cli.md`

### NYC Parking App
Full-stack application example

**Tech Stack:**
- React + TypeScript + TailwindCSS
- Express + PostgreSQL
- Mapbox integration
- Docker setup

**Prompt:**
See `prompts/nyc-parking-app.md`

### Resume Customizer
AI-powered resume tailoring application

**Tech Stack:**
- Flask backend
- PDF generation (ReportLab)
- File upload handling
- OpenAI integration

**Prompt:**
See `prompts/resume-customizer.md`

## Workflow Templates

### Starting a New Project

1. **Initialize:**
   ```bash
   mkdir my-project && cd my-project
   git init
   ```

2. **Configure OpenCode:**
   ```bash
   cp path/to/CUSTOMIZATION/configs/lmstudio.json ./opencode.json
   ```

3. **Start TUI:**
   ```bash
   opencode tui
   ```

4. **Use project template:**
   ```
   "Initialize a [React/Python/Node.js] project with:
   - [List requirements]
   - [Tech stack]
   - [Features]"
   ```

### Iterative Development

1. **Feature development:**
   ```
   "Add [feature] with:
   - [Specific requirements]
   - Include tests
   - Update documentation"
   ```

2. **Review changes:**
   ```
   "Show me what files were changed and explain the modifications"
   ```

3. **Commit:**
   ```
   "Commit these changes with a semantic commit message"
   ```

### Debugging Workflow

1. **Identify issue:**
   ```
   "I'm getting this error: [paste error]
   Context: [what you were trying to do]"
   ```

2. **Investigate:**
   ```
   "Search the codebase for similar error handling"
   ```

3. **Fix:**
   ```
   "Fix the error and add proper error handling"
   ```

4. **Test:**
   ```
   "Add a test that reproduces this bug and verifies the fix"
   ```

## Tips & Best Practices

### Writing Effective Prompts

**Bad:**
```
"Make a website"
```

**Good:**
```
"Build a portfolio website with:

Technical Requirements:
- React 18 + TypeScript
- TailwindCSS for styling
- Vite for bundling
- React Router for navigation

Features:
- Responsive design (mobile-first)
- Projects showcase with filtering
- Contact form (EmailJS integration)
- Dark/light mode toggle
- Smooth scroll animations

Structure:
- Hero section
- About section
- Projects grid
- Skills list
- Contact form
- Footer

Start with project setup and basic structure."
```

### Incremental Development

Instead of asking for everything at once:

**Phase 1:**
```
"Set up the project structure and basic React app with routing"
```

**Phase 2:**
```
"Build the Hero and About sections with responsive design"
```

**Phase 3:**
```
"Add the Projects showcase with filtering and modal views"
```

**Phase 4:**
```
"Implement contact form with validation and EmailJS"
```

### Leveraging Context

OpenCode remembers your conversation:

```
You: "Create a UserService class for managing users"
OpenCode: [Creates UserService.ts]

You: "Now add authentication methods to it"
OpenCode: [Knows which file, adds methods]

You: "Write tests for the authentication methods"
OpenCode: [Creates tests for the specific methods]
```

### Session Management

**Save important sessions:**
```bash
opencode tui --session <id>  # Resume later
```

**Export for sharing:**
```bash
opencode session <id> --export > session.json
```

**Share with team:**
```bash
opencode share <id>
# → https://opencode.ai/session/...
```

## Next Steps

1. **Try the Todo CLI example**
   - Start with something simple
   - Learn the workflow
   - Understand file manipulation

2. **Build a past project**
   - Compare to your Claude Code Web experience
   - Note differences
   - Evaluate quality and speed

3. **Create custom commands**
   - Automate your frequent workflows
   - Share with the community

4. **Experiment with agents**
   - Create specialized agents
   - Compare output quality

---

**See also:**
- [Transition Plan](../docs/TRANSITION_PLAN.md)
- [Configuration Guide](../configs/README.md)
- [Official Examples](https://github.com/sst/opencode/tree/dev/.opencode)
