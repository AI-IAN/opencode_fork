# OpenCode Configuration Files

This directory contains various configuration files for different setups and use cases.

## Available Configurations

### `lmstudio.json`

**Production-ready configuration for LM Studio with Qwen3-VL-30B**

**Features:**
- ✅ OpenAI-compatible provider setup
- ✅ Tool calling enabled
- ✅ Vision support enabled
- ✅ Agent permissions configured (build, general, plan)
- ✅ All core tools enabled
- ✅ Optimized temperature settings per agent

**Installation:**

```bash
# Global configuration (affects all projects)
mkdir -p ~/.config/opencode
cp lmstudio.json ~/.config/opencode/opencode.json

# Project-specific configuration
cd your-project/
cp path/to/lmstudio.json ./opencode.json
```

**Customization:**

1. **Change LM Studio URL:**
   ```json
   "baseURL": "http://YOUR_IP:1234/v1"
   ```

2. **Add different model:**
   ```json
   "models": {
     "your/model-name": {
       "name": "Your Model Name",
       "tool_call": true,
       "context": 8192
     }
   }
   ```

3. **Adjust agent permissions:**
   ```json
   "agent": {
     "build": {
       "permission": {
         "edit": "prompt",  // Change to "prompt" for confirmation
         "bash": {
           "rm": "deny",    // Deny dangerous commands
           "*": "allow"
         }
       }
     }
   }
   ```

## Testing Configuration

```bash
# Verify LM Studio connection
curl http://10.2.0.2:1234/v1/models

# Test with OpenCode
opencode --config lmstudio.json run "List files in current directory"

# Test TUI
opencode --config lmstudio.json tui
```

## Configuration Priority

OpenCode loads configuration in this order (highest to lowest):

1. `OPENCODE_CONFIG` environment variable
2. Project-level `./opencode.json`
3. Global `~/.config/opencode/opencode.json`
4. Default built-in configuration

**Example:**
```bash
# Override with environment variable
OPENCODE_CONFIG=/path/to/custom.json opencode tui

# Use project-specific config
cd project/ && cp ../lmstudio.json ./opencode.json && opencode tui

# Use global config
cp lmstudio.json ~/.config/opencode/opencode.json && opencode tui
```

## Environment Variables

You can use environment variables in configs:

```json
{
  "provider": {
    "anthropic": {
      "options": {
        "apiKey": "{env:ANTHROPIC_API_KEY}"
      }
    }
  }
}
```

Then:
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
opencode tui
```

## Adding More Configurations

To add configurations for different scenarios:

1. **Create new config file:**
   ```bash
   cp lmstudio.json lmstudio-gpu.json
   ```

2. **Modify for your use case:**
   - Different model
   - Different permissions
   - Different tools enabled

3. **Document it:**
   - Add section to this README
   - Explain use case
   - Provide installation instructions

## Troubleshooting

### "Model not found"
- Verify LM Studio is running: `curl http://10.2.0.2:1234/v1/models`
- Check model ID matches exactly
- Ensure model is loaded in LM Studio

### "Tool calls not working"
- Verify `"tool_call": true` in model config
- Test with: `opencode run "List files then read package.json"`
- Some models don't support function calling

### "Permission denied"
- Check agent permissions in config
- Change from `"deny"` to `"allow"` or `"prompt"`

### "Slow responses"
- Use smaller model (7B-14B instead of 30B)
- Enable GPU acceleration in LM Studio
- Reduce context window size

---

**See also:**
- [Main Customization README](../README.md)
- [Transition Plan](../docs/TRANSITION_PLAN.md)
- [Official Config Docs](https://opencode.ai/docs/config)
