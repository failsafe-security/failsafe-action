# FailSafe Harness Security Audit — GitHub Action

Run autonomous AI security audits, vulnerability checks, and code reviews in GitHub Actions using **FailSafe Harness** (`v1.7.2`) — model-agnostic BYOK support for **FailSafe GlassBreak 3.6 Cyber**, Gemini, OpenAI, Anthropic, DeepSeek, MiniMax, and custom OpenAI-compatible endpoints.

## Usage

```yaml
name: FailSafe Security Audit

on:
  pull_request:
  workflow_dispatch:

jobs:
  security-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run FailSafe Harness Audit
        uses: failsafe-security/failsafe-action@v1
        with:
          api-key: ${{ secrets.GLASSBREAK_API_KEY }}
          provider: glassbreak
          model: failsafe.glassbreak-3.6-cyber
          target-path: "."
```

## Inputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `api-key` | **Yes** | — | API key for your chosen LLM provider |
| `provider` | No | `glassbreak` | `glassbreak`, `gemini`, `openai`, `anthropic`, or `custom` |
| `model` | No | `failsafe.glassbreak-3.6-cyber` | Model identifier |
| `base-url` | No | `""` | Optional HTTPS custom gateway base URL |
| `target-path` | No | `.` | Directory to audit |
| `command` | No | `scan` | Subcommand (`scan` or `run`) |
| `extra-args` | No | `""` | Additional CLI flags |
| `version` | No | `1.7.2` | Pinned FailSafe Harness release version |

## IDE Extensions & CLI

- **VS Code Marketplace:** [failsafe-security.failsafe-harness](https://marketplace.visualstudio.com/items?itemName=failsafe-security.failsafe-harness)
- **Open VSX (Cursor, Windsurf, Cognition, VSCodium, Trae, Kiro):** [failsafe-security/failsafe-harness](https://open-vsx.org/extension/failsafe-security/failsafe-harness)
- **Homebrew:** `brew install failsafe-security/tap/failsafe-harness`
- **Direct Installer:** `curl -fsSL https://raw.githubusercontent.com/failsafe-security/homebrew-tap/main/install.sh | sh`

## License & Support

Proprietary — FailSafe Security EULA (`LICENSE`).
Support & Enterprise Inquiries: [https://getfailsafe.com/contact-us](https://getfailsafe.com/contact-us)
