# Configure Claude Code and Codex on Your EC2 Machine

Complete, copy-pasteable commands to run **Claude Code** (natively) and **Codex** (via a LiteLLM proxy) against **Amazon Bedrock** on an EC2 instance.

These instructions assume the EC2 instance has an **IAM instance/exec role with Bedrock access** attached. With that role in place, the AWS SDK picks up credentials automatically — no access keys on disk.

- `Claude Code -> Bedrock` is **native** (Bedrock support is built in).
- `Codex -> LiteLLM proxy -> Bedrock` uses a local OpenAI-compatible proxy, because Bedrock's API is not OpenAI-compatible.

> Set `AWS_REGION` to a region where the Claude models are enabled in **Amazon Bedrock -> Model access**, and fix any model IDs if an invoke returns "model not found" (verify with `aws bedrock list-inference-profiles`).

## Contents

- [Prerequisites: Node.js](#prerequisites-nodejs)
- [Verify the exec role](#verify-the-exec-role)
- [Part 1: Claude Code through Bedrock](#part-1-claude-code-through-bedrock)
  - [CLI](#cli)
  - [VS Code extension](#vs-code-extension)
- [Part 2: Codex through Bedrock (LiteLLM proxy)](#part-2-codex-through-bedrock-litellm-proxy)
- [Verify](#verify)

## Prerequisites: Node.js

Install Node.js 18+ (via nvm — cleanest on EC2):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm install 22
```

## Verify the exec role

Confirm the instance role resolves and can reach AWS:

```bash
aws sts get-caller-identity
```

The IAM principal needs at least `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` (add `bedrock:ListInferenceProfiles` if you use inference profiles).

## Part 1: Claude Code through Bedrock

Install Claude Code:

```bash
npm install -g @anthropic-ai/claude-code
```

### CLI

For the terminal CLI, exporting the Bedrock env vars in your shell profile is enough:

```bash
cat >> ~/.bashrc <<'EOF'
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=us-east-1
export ANTHROPIC_MODEL='us.anthropic.claude-opus-4-8[1m]'
export ANTHROPIC_SMALL_FAST_MODEL='us.anthropic.claude-haiku-4-5-20251001'
EOF
source ~/.bashrc
```

Launch it and check `/status` shows Bedrock:

```bash
claude
```

### VS Code extension

The VS Code extension is **not a login shell**, so it does not read `~/.bashrc`. Put the Bedrock config in the `env` block of `~/.claude/settings.json` instead — this is what makes the extension skip the login screen and connect to Bedrock directly:

```bash
mkdir -p ~/.claude
cat > ~/.claude/settings.json <<'EOF'
{
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "AWS_REGION": "us-east-1",
    "ANTHROPIC_MODEL": "us.anthropic.claude-opus-4-8[1m]",
    "ANTHROPIC_SMALL_FAST_MODEL": "us.anthropic.claude-haiku-4-5-20251001"
  }
}
EOF
```

> If `~/.claude/settings.json` already exists, merge the `env` keys into it instead of overwriting.

Then **fully restart VS Code** (quit and reopen, or restart the Remote-SSH / code-server process) — "Developer: Reload Window" is often not enough, because the extension host reads `settings.json` on boot. The "Bedrock, Foundry, or Vertex" button on the login screen is just a docs link; the env vars are the actual config.

On Remote-SSH, `~/.claude/settings.json` must live on the **remote EC2 box** for that user, not your laptop.

## Part 2: Codex through Bedrock (LiteLLM proxy)

Codex is OpenAI's CLI and does not speak to Bedrock natively. Run a local **LiteLLM proxy** that exposes an OpenAI-compatible endpoint and translates to Bedrock, picking up the instance exec role automatically:

```
Codex CLI -> localhost LiteLLM proxy -> Bedrock (via exec role)
```

**1. Install the LiteLLM proxy:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv tool install 'litellm[proxy]'
```

**2. Configure the proxy to serve Bedrock:**

```bash
mkdir -p ~/litellm
cat > ~/litellm/config.yaml <<'EOF'
model_list:
  - model_name: claude-opus-4-8
    litellm_params:
      model: bedrock/us.anthropic.claude-opus-4-8-v1:0
      aws_region_name: us-east-1
  - model_name: claude-haiku-4-5
    litellm_params:
      model: bedrock/us.anthropic.claude-haiku-4-5-20251001-v1:0
      aws_region_name: us-east-1

general_settings:
  master_key: sk-litellm-local   # local auth token Codex will send
EOF
```

> LiteLLM's boto3 client uses the instance exec role automatically — nothing to configure for credentials. Adjust `aws_region_name` and fix model IDs if Bedrock returns "model not found".

**3. Run the proxy (use systemd or tmux for something durable):**

```bash
litellm --config ~/litellm/config.yaml --port 4000 &
curl -s http://localhost:4000/v1/models -H "Authorization: Bearer sk-litellm-local"
```

**4. Install Codex and point it at the proxy:**

```bash
npm install -g @openai/codex

mkdir -p ~/.codex
cat > ~/.codex/config.toml <<'EOF'
model = "claude-opus-4-8"
model_provider = "litellm"

[model_providers.litellm]
name = "LiteLLM (Bedrock)"
base_url = "http://localhost:4000/v1"
env_key = "LITELLM_API_KEY"
wire_api = "chat"
EOF

# the key Codex sends must match master_key above
echo 'export LITELLM_API_KEY=sk-litellm-local' >> ~/.bashrc
source ~/.bashrc
```

> `wire_api = "chat"` matters — Codex defaults to OpenAI's `/responses` API, but the chat-completions path is what LiteLLM -> Bedrock supports most reliably (including tool calls). Codex was tuned against OpenAI models, so expect occasional rough edges around tool-call formatting.

## Verify

```bash
# Claude models available to your account/region
aws bedrock list-inference-profiles --region us-east-1 \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId,'claude')].inferenceProfileId"

# Claude Code (CLI): run /status inside the session to confirm Bedrock
claude

# Codex: ask it something simple
codex
```
