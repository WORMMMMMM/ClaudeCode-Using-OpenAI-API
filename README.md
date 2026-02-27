# Claude Code Cross-Device Setup (with `api-vip.codex-for.me`)

This document is for setting up a new device from scratch, starting from downloading Claude Code, then configuring it to use your existing API gateway.

Tested flow date: 2026-02-26.

## 0) Prerequisites

- OS: macOS + `zsh` (this doc uses macOS commands).
- If you use a local proxy, prepare your proxy address (example: `127.0.0.1:7897`).
- Have your API key ready.

## 1) Install Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Verify:

```bash
export PATH="$HOME/.local/bin:$PATH"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

claude --version
claude doctor
```

If install fails due to network, set proxy in current shell first:

```bash
export http_proxy="http://127.0.0.1:7897"
export https_proxy="http://127.0.0.1:7897"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"
```

## 2) Install Node.js and Claude Code Router

Claude Code Router (`ccr`) is needed to connect Claude Code to your OpenAI-compatible gateway.

```bash
brew install node
npm install -g @musistudio/claude-code-router
```

Verify:

```bash
node -v
npm -v
ccr version
```

## 3) Create router plugins

Create `strip-thinking` plugin (removes `thinking` fields that can break upstream parsing):

```bash
mkdir -p ~/.claude-code-router/plugins
cat > ~/.claude-code-router/plugins/strip-thinking.js <<'EOF'
module.exports = class StripThinkingTransformer {
  name = "stripthinking";

  async transformRequestIn(request) {
    if (!request || typeof request !== "object") return request;
    if (Array.isArray(request.messages)) {
      request.messages = request.messages.map((msg) => {
        if (!msg || typeof msg !== "object") return msg;
        const cleanMsg = { ...msg };
        if ("thinking" in cleanMsg) delete cleanMsg.thinking;
        if (Array.isArray(cleanMsg.content)) {
          cleanMsg.content = cleanMsg.content
            .filter((block) => !(block && typeof block === "object" && block.type === "thinking"))
            .map((block) => {
              if (block && typeof block === "object" && "thinking" in block) {
                const cleanBlock = { ...block };
                delete cleanBlock.thinking;
                return cleanBlock;
              }
              return block;
            });
        }
        return cleanMsg;
      });
    }
    return request;
  }

  async transformResponseOut(response) {
    return response;
  }
};
EOF
```

Create `force-stream` plugin (your upstream requires `stream=true` for `/v1/chat/completions`):

```bash
cat > ~/.claude-code-router/plugins/force-stream.js <<'EOF'
module.exports = class ForceStreamTransformer {
  name = "forcestream";

  async transformRequestIn(request) {
    if (request && typeof request === "object") request.stream = true;
    return request;
  }

  async transformResponseOut(response) {
    return response;
  }
};
EOF
```

## 4) Configure `~/.claude-code-router/config.json`

Replace `YOUR_API_KEY` with your key:

```bash
mkdir -p ~/.claude-code-router
cat > ~/.claude-code-router/config.json <<'EOF'
{
  "transformers": [
    {
      "path": "/Users/YOUR_USER/.claude-code-router/plugins/strip-thinking.js"
    },
    {
      "path": "/Users/YOUR_USER/.claude-code-router/plugins/force-stream.js"
    }
  ],
  "PORT": 3456,
  "PROXY_URL": "http://127.0.0.1:7897",
  "API_TIMEOUT_MS": 600000,
  "LOG": false,
  "Providers": [
    {
      "name": "codexrelay",
      "api_base_url": "https://api-vip.codex-for.me/v1/chat/completions",
      "api_key": "YOUR_API_KEY",
      "models": [
        "gpt-5.3-codex"
      ],
      "transformer": {
        "use": [
          "forcestream",
          "stripthinking"
        ]
      }
    }
  ],
  "Router": {
    "default": "codexrelay,gpt-5.3-codex",
    "background": "codexrelay,gpt-5.3-codex",
    "think": "codexrelay,gpt-5.3-codex",
    "longContext": "codexrelay,gpt-5.3-codex",
    "webSearch": "codexrelay,gpt-5.3-codex"
  }
}
EOF
```

Important:

- Replace `YOUR_USER` in plugin paths with your actual macOS username.
- Do not add `enhancetool` in this setup; it may break tool argument streaming in this upstream path.

## 5) Start router and verify

```bash
ccr restart
ccr status
curl -sS http://127.0.0.1:3456/health
```

Expected health result:

```json
{"status":"ok", ...}
```

## 6) Activate Claude Code to use router

Current shell:

```bash
eval "$(ccr activate)"
```

Then start Claude Code:

```bash
claude
```

## 7) Make it persistent across terminal restarts

Append this to `~/.zshrc`:

```bash
cat >> ~/.zshrc <<'EOF'
export PATH="$HOME/.local/bin:$PATH"
if command -v ccr >/dev/null 2>&1; then
  if ! curl -fsS --max-time 1 "http://127.0.0.1:3456/health" >/dev/null 2>&1; then
    nohup ccr start >/dev/null 2>&1 &
    sleep 0.2
  fi
  eval "$(ccr activate 2>/dev/null)"
fi
EOF

source ~/.zshrc
```

## 8) Fast checks after setup

```bash
echo "$ANTHROPIC_BASE_URL"
echo "$ANTHROPIC_AUTH_TOKEN"
ccr status
```

Expected:

- `ANTHROPIC_BASE_URL=http://127.0.0.1:3456`
- `ANTHROPIC_AUTH_TOKEN=test`
- `ccr` status is running

## 9) Common issues and fixes

### A) `InputValidationError: Glob ... required parameter pattern is missing`

Usually caused by broken tool-argument streaming in conversion chain.

Fix:

- Keep only:
  - `forcestream`
  - `stripthinking`
- Avoid adding `enhancetool` in this route.
- Ensure upstream is `/v1/chat/completions` (not mixed with `openai-responses` in the same chain).

### B) `Stream must be set to true`

Your upstream rejects non-stream chat requests.

Fix:

- Ensure `forcestream` plugin is loaded and in provider transformer `use`.

### C) Claude home screen shows `No recent activity`

History is usually still saved. Use:

```bash
claude -c
# or
claude -r
```

### D) API key changed

Quickly sync key from `~/.codex/auth.json` to `~/.claude-code-router/config.json`:

```bash
python3 - <<'PY'
import json, pathlib
auth = pathlib.Path.home()/'.codex'/'auth.json'
cfg = pathlib.Path.home()/'.claude-code-router'/'config.json'
key = json.loads(auth.read_text()).get('OPENAI_API_KEY')
data = json.loads(cfg.read_text())
for p in data.get('Providers', []):
    if p.get('name') == 'codexrelay':
        p['api_key'] = key
cfg.write_text(json.dumps(data, ensure_ascii=False, indent=2))
print('api_key updated')
PY
ccr restart
```

## References

- Claude Code overview: https://docs.anthropic.com/en/docs/claude-code/overview
- Claude Code setup: https://docs.anthropic.com/en/docs/claude-code/setup
- Claude Code model configuration: https://docs.anthropic.com/en/docs/claude-code/model-config
- Claude Code Router: https://github.com/musistudio/claude-code-router
