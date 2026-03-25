# LiteLLM integration guide

LiteLLM is an open-source Python framework (MIT license) that provides a unified API gateway for 100+ LLM providers. It allows Spec-Flow users to route AI coding agent requests through a single proxy, enabling provider flexibility, cost tracking, and centralized management.

- **Repository**: [BerriAI/litellm](https://github.com/BerriAI/litellm) (40k+ stars)
- **Docs**: [docs.litellm.ai](https://docs.litellm.ai)

## Why use LiteLLM with Spec-Flow

Spec-Flow supports multiple AI coding tools (Claude Code, Codex CLI, Gemini CLI, Cursor). LiteLLM acts as a central gateway between these tools and LLM providers:

```
Claude Code  ──┐
Codex CLI    ──┤── LiteLLM Proxy ──┬── Anthropic (Claude)
Gemini CLI   ──┤   (localhost:4000) ├── OpenAI (GPT)
Cursor       ──┘                    ├── Google (Gemini)
                                    ├── Local models (Ollama, vLLM)
                                    └── Other providers
```

**Key benefits**:

- **Provider independence**: Switch between cloud and local models without code changes
- **Cost control**: Track spend per project, user, or team through a single dashboard
- **Fallback routing**: Automatic failover if a provider is unavailable
- **Privacy**: Route sensitive code through on-premise models while using cloud for general tasks
- **Unified auth**: Manage all API keys in one place

## Setup

### 1. Install LiteLLM

```bash
pip install 'litellm[proxy]'
```

### 2. Create proxy configuration

Create a `litellm-config.yaml` file (keep this outside your repo or in `.gitignore`):

```yaml
model_list:
  # Anthropic Claude (primary for Claude Code)
  - model_name: claude-sonnet-4-20250514
    litellm_params:
      model: anthropic/claude-sonnet-4-20250514
      api_key: os.environ/ANTHROPIC_API_KEY

  # OpenAI GPT (for Codex CLI)
  - model_name: gpt-4o
    litellm_params:
      model: openai/gpt-4o
      api_key: os.environ/OPENAI_API_KEY

  # Local model via Ollama (for private/offline work)
  - model_name: local-coder
    litellm_params:
      model: ollama/codellama
      api_base: http://localhost:11434
```

### 3. Start the proxy

```bash
litellm --config litellm-config.yaml
# Proxy runs at http://0.0.0.0:4000
```

### 4. Point your AI tools at the proxy

**Claude Code**:

```bash
export ANTHROPIC_BASE_URL="http://localhost:4000"
claude
```

**Codex CLI**:

```bash
export OPENAI_BASE_URL="http://localhost:4000"
codex
```

**Cursor**: Set the API base URL in Cursor settings to `http://localhost:4000`.

## Advanced configuration

### Load balancing across providers

Route requests across multiple providers for reliability:

```yaml
model_list:
  - model_name: claude-sonnet-4-20250514
    litellm_params:
      model: anthropic/claude-sonnet-4-20250514
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: claude-sonnet-4-20250514
    litellm_params:
      model: azure/claude-sonnet-4-20250514
      api_key: os.environ/AZURE_API_KEY
      api_base: os.environ/AZURE_API_BASE

router_settings:
  routing_strategy: least-busy
  num_retries: 3
  timeout: 120
```

### Spend tracking

LiteLLM tracks costs per request. View spend in the built-in dashboard:

```bash
litellm --config litellm-config.yaml --detailed_debug
# Dashboard at http://localhost:4000/ui
```

### Using local models for privacy

For proprietary codebases, route through local inference:

```yaml
model_list:
  - model_name: claude-sonnet-4-20250514
    litellm_params:
      model: hosted_vllm/your-local-model
      api_base: http://localhost:8000/v1
      api_key: not-needed
```

## Spec-Flow workflow considerations

- LiteLLM is transparent to Spec-Flow commands — all `/feature`, `/plan`, `/implement`, etc. commands work unchanged
- Token budgets in Spec-Flow still apply; LiteLLM adds its own usage tracking layer
- For team setups, deploy the LiteLLM proxy as a shared service so all developers use the same gateway
- Add `litellm-config.yaml` to `.gitignore` to avoid committing API keys

## Tradeoffs

| Pros | Cons |
|------|------|
| Unified multi-provider access | Adds proxy latency (~10-50ms per request) |
| Centralized cost tracking | Additional service to deploy and maintain |
| Automatic failover/retries | Initial configuration complexity |
| Provider-agnostic workflows | Some provider-specific features may not translate |

## Resources

- [LiteLLM documentation](https://docs.litellm.ai)
- [Claude Code quickstart guide](https://docs.litellm.ai/docs/tutorials/claude_responses_api)
- [LiteLLM GitHub repository](https://github.com/BerriAI/litellm)
- [Proxy configuration reference](https://docs.litellm.ai/docs/proxy/configs)
