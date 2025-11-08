# My OpenCode Customizations

This directory contains personal customizations, configurations, and documentation for this OpenCode fork.

## Directory Structure

```
CUSTOMIZATION/
├── README.md           # This file - overview of customization setup
├── docs/               # Documentation and guides
│   └── TRANSITION_PLAN.md  # Complete transition guide from Claude Code Web
├── configs/            # Configuration files
│   └── lmstudio.json   # LM Studio configuration for Qwen3-VL-30B
└── examples/           # Example projects and workflows
```

## Quick Links

- **[Transition Plan](docs/TRANSITION_PLAN.md)** - Comprehensive guide for transitioning from Claude Code Web to OpenCode with local models
- **[LM Studio Config](configs/lmstudio.json)** - Production-ready configuration for local model setup

## Using Custom Configurations

### Apply LM Studio Configuration

```bash
# Copy to global config location
cp CUSTOMIZATION/configs/lmstudio.json ~/.config/opencode/opencode.json

# Or use project-specific config
cp CUSTOMIZATION/configs/lmstudio.json ./opencode.json
```

### Custom Commands & Agents

Custom commands and agents should be placed in the `.opencode/` directory at the project root:

```bash
.opencode/
├── agent/      # Custom agent definitions
├── command/    # Custom slash commands
└── mode/       # Custom modes (deprecated, use agents)
```

See the existing examples in `.opencode/` for reference.

## Development Workflow

1. **Test Changes Locally**
   ```bash
   # Run OpenCode in current directory
   opencode tui
   ```

2. **Iterate on Configurations**
   - Edit configs in `CUSTOMIZATION/configs/`
   - Test with: `opencode --config CUSTOMIZATION/configs/lmstudio.json tui`

3. **Document Learnings**
   - Add notes to `CUSTOMIZATION/docs/`
   - Share findings with the community

## Resources

- **Official Docs:** https://opencode.ai/docs
- **Provider Setup:** https://opencode.ai/docs/providers
- **Configuration Guide:** https://opencode.ai/docs/config
- **Discord Community:** https://opencode.ai/discord

## Contributing Back

If you create useful customizations:
1. Document them in this directory
2. Consider contributing to upstream OpenCode
3. Share on Discord for others to benefit

---

**Last Updated:** 2025-11-07
**OpenCode Version:** 1.0.39
**Model:** Qwen3-VL-30B via LM Studio
