# Configure Claude Code and Codex on Your EC2 Machine

Complete, copy-pasteable commands to run **Claude Code** and **Codex** against **Amazon Bedrock** on an EC2 instance — both **natively**, with no proxy.

These instructions assume the EC2 instance has an **IAM instance/exec role with Bedrock access** attached. With that role in place, the AWS SDK picks up credentials automatically — no access keys on disk.

- `Claude Code -> Bedrock` is native (Bedrock support is built in via `CLAUDE_CODE_USE_BEDROCK=1`).
- `Codex -> Bedrock` is native too, using Codex's built-in `amazon-bedrock` provider. Recent Codex talks directly to Bedrock's OpenAI-compatible endpoint (`bedrock-mantle`) and authenticates with the exec-role credential chain — **no LiteLLM proxy required**.

> A local LiteLLM proxy is no longer needed for Codex. The native provider landed in Codex around v0.144; on older builds, see [Appendix: LiteLLM proxy (legacy)](#appendix-litellm-proxy-legacy).

> Set the region to one where your models are enabled in **Amazon Bedrock -> Model access**, and fix any model IDs if an invoke returns "model not found" (verify with the Models API or `aws bedrock list-inference-profiles`). The GPT-5.6 models are region-scoped — see [Pick a region](#pick-a-region-for-gpt-56).

## Contents

- [Prerequisites: Node.js](#prerequisites-nodejs)
- [Verify the exec role](#verify-the-exec-role)
- [Part 1: Claude Code through Bedrock](#part-1-claude-code-through-bedrock)
  - [CLI](#cli)
  - [VS Code extension](#vs-code-extension)
- [Part 2: Codex through Bedrock (native provider)](#part-2-codex-through-bedrock-native-provider)
  - [Pick a region for GPT-5.6](#pick-a-region-for-gpt-56)
- [Verify](#verify)
- [Appendix: LiteLLM proxy (legacy)](#appendix-litellm-proxy-legacy)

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

## Part 2: Codex through Bedrock (native provider)

Recent Codex ships a built-in `amazon-bedrock` provider that talks directly to Bedrock's OpenAI-compatible endpoint (`bedrock-mantle`) and authenticates with the AWS SDK credential chain — so the EC2 exec role is used automatically, with no proxy and no bearer token to manage.

```
Codex CLI -> Bedrock (native amazon-bedrock provider, via exec role)
```

**1. Install (or upgrade) Codex.** The native `amazon-bedrock` provider landed around **v0.144**, so make sure you're on a current build:

```bash
npm install -g @openai/codex
codex --version   # ensure >= 0.144
```

> If an older Codex is first on your `PATH` (for example a `snap` install at `/snap/bin/codex`), the npm global bin from nvm should take precedence. Confirm with `which -a codex` and that `codex --version` reports the npm build.

**2. Confirm the exec role can reach Bedrock:**

```bash
aws sts get-caller-identity
```

The role needs the `bedrock-mantle` (OpenAI-compatible) endpoint, which serves the Responses and Chat Completions APIs. The quickest grant is the AWS-managed policy `AmazonBedrockLimitedAccess` (`arn:aws:iam::aws:policy/AmazonBedrockLimitedAccess`) — it covers both the classic `bedrock-runtime` API and `bedrock-mantle`.

**3. Try it directly (no config file needed):**

```bash
codex exec \
  --skip-git-repo-check \
  -c model_provider="amazon-bedrock" \
  -c model_providers.amazon-bedrock.aws.region="us-east-2" \
  -c model="openai.gpt-5.6-terra" \
  "say pong"
```

The startup banner should show `provider: amazon-bedrock` and `model: openai.gpt-5.6-terra`, followed by the model's reply. (`--skip-git-repo-check` is only needed outside a git repo or trusted folder.)

**4. Make it the default** so you can just run `codex` with no flags:

```bash
mkdir -p ~/.codex
cat > ~/.codex/config.toml <<'EOF'
# Codex -> Amazon Bedrock (native provider, exec-role credentials)

model_provider = "amazon-bedrock"
model_providers.amazon-bedrock.aws.region = "us-east-2"

# GPT-5.6 on Bedrock. Options: openai.gpt-5.6-sol (coding/flagship),
# openai.gpt-5.6-terra (balanced default), openai.gpt-5.6-luna (high-volume/low-latency).
model = "openai.gpt-5.6-terra"
EOF
```

> The `aws.region` in `config.toml` scopes Codex to Bedrock in that region without touching a global `AWS_REGION` — handy when Claude Code is pointed at a different region (for example Claude in `us-east-1`, GPT-5.6 in `us-east-2`).

You can also run Codex against Claude models on Bedrock through this same provider — set `model` to a Bedrock model ID such as `us.anthropic.claude-sonnet-5`. Codex was tuned against OpenAI models, so GPT-5.6 is the smoother experience, but Claude works.

### Pick a region for GPT-5.6

The GPT-5.6 models are region-scoped and don't all run in the same regions. At the time of writing:

| Model | Model ID              | Regions                       | Best for                          |
| ----- | --------------------- | ----------------------------- | --------------------------------- |
| Sol   | `openai.gpt-5.6-sol`  | us-east-1, us-east-2          | coding, security, research        |
| Terra | `openai.gpt-5.6-terra`| us-east-1, us-east-2, us-west-2 | everyday production work        |
| Luna  | `openai.gpt-5.6-luna` | us-east-1, us-east-2, us-west-2 | high-volume, low-latency        |

Asking a region that doesn't host your model returns an HTTP 404 (`The model '...' does not exist`). To see what a region actually hosts, query the `bedrock-mantle` Models API with a Bedrock bearer token derived from your exec role:

```bash
export AWS_REGION=us-east-2
pip install aws-bedrock-token-generator   # or: uv tool run --from aws-bedrock-token-generator ...
export AWS_BEARER_TOKEN_BEDROCK=$(python3 -c "from aws_bedrock_token_generator import provide_token; print(provide_token(region='$AWS_REGION'))")

curl -s "https://bedrock-mantle.$AWS_REGION.api.aws/v1/models" \
  -H "Authorization: Bearer $AWS_BEARER_TOKEN_BEDROCK" | grep -o '"id":"[^"]*"' | sort
```

> `aws bedrock list-foundation-models` does **not** list the GPT-5.6 models — they run exclusively on `bedrock-mantle`, not the classic `bedrock-runtime` endpoint.

## Verify

```bash
# What a region's bedrock-mantle endpoint hosts (needs AWS_BEARER_TOKEN_BEDROCK, see above)
curl -s "https://bedrock-mantle.us-east-2.api.aws/v1/models" \
  -H "Authorization: Bearer $AWS_BEARER_TOKEN_BEDROCK" | grep -o '"id":"[^"]*"' | sort

# Claude inference profiles available to your account/region
aws bedrock list-inference-profiles --region us-east-1 \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId,'claude')].inferenceProfileId"

# Claude Code (CLI): run /status inside the session to confirm Bedrock
claude

# Codex: with ~/.codex/config.toml in place, no flags needed
codex exec --skip-git-repo-check "say pong"
```

## Appendix: LiteLLM proxy (legacy)

Before Codex had the native `amazon-bedrock` provider, the way to reach Bedrock was a local **LiteLLM proxy** exposing an OpenAI-compatible endpoint that translated to Bedrock. This is no longer necessary on current Codex, but it still works and is useful on older Codex builds or to route to Bedrock models the native provider doesn't expose.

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
      model: bedrock/us.anthropic.claude-opus-4-8
      aws_region_name: us-east-1
  - model_name: claude-haiku-4-5
    litellm_params:
      model: bedrock/us.anthropic.claude-haiku-4-5-20251001-v1:0
      aws_region_name: us-east-1

general_settings:
  master_key: sk-litellm-local   # local auth token Codex will send
EOF
```

> LiteLLM's boto3 client uses the instance exec role automatically — nothing to configure for credentials. Adjust `aws_region_name` and fix model IDs if Bedrock returns "model not found" (verify with `aws bedrock list-inference-profiles`; note some profiles have no `-v1:0` suffix).

**3. Run the proxy (use systemd or tmux for something durable):**

```bash
litellm --config ~/litellm/config.yaml --port 4000 &
curl -s http://localhost:4000/v1/models -H "Authorization: Bearer sk-litellm-local"
```

**4. Point Codex at the proxy:**

```bash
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

> `wire_api = "chat"` matters — Codex defaults to OpenAI's `/responses` API, but the chat-completions path is what LiteLLM -> Bedrock supports most reliably (including tool calls).
