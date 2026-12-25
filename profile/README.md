# Duq

**Duq is a self-hosted personal AI assistant.** You talk to it in Telegram — by text or voice — or in live full-duplex
voice on a machine running `duq-node`, and manage it from its Telegram Mini App. It runs on your own server, on the
model engine you choose, and is installed with one command.

| Repository | What it is |
|---|---|
| [duq](https://github.com/duq-ecosystem/duq) | The assistant: the Go core (`duq`), the host node (`duq-node`), the Telegram Mini App (`web/`), the built-in real-time speech service (`voice/`), the installer, and the OpenSpec specifications |

```mermaid
flowchart LR
    owner(["Owner"]) <-->|"Telegram &amp; Mini App (HTTPS)"| core
    node["duq-node<br/>live voice &amp; device link"] <-->|"gRPC · TLS 1.3 + SPKI pin"| core

    subgraph server ["Your server"]
        core["duq, the core"] <-->|"SQL"| pg[("Postgres 18<br/>events &amp; sealed keys")]
        core <-->|"gRPC"| engine["duq engine<br/>antigravity or claude CLI"]
        core <-->|"gRPC"| packages["duq packages<br/>npm &amp; PyPI MCP servers"]
        core <-->|"gRPC"| voice["duq-voice<br/>VAD, Smart Turn, ASR, TTS"]
    end

    core -->|"HTTPS"| provider["Model provider (native)"]
    core <-->|"HTTPS · MCP"| mcp["MCP servers &amp; duq-hub"]
```

- **Open source**, Apache-2.0.
- **Spec-driven**: every capability is an [OpenSpec](https://github.com/Fission-AI/OpenSpec) change before any code is written, verified under a strict two-minute CI/CD pipeline.
- **Three engines behind one port**: Claude Code CLI, Antigravity CLI, and a native engine that calls a model provider's API (`default`, `cheap`, and `strong` tiers).
- **Live device voice and Telegram Mini App**: hands-free wake-word, PipeWire echo cancellation, and barge-in over `duq-node`, plus a direct-HTTPS Telegram Mini App (Let's Encrypt TLS-ALPN-01, even on an IP address without a domain).
- **Standard MCP ecosystem**: connects remote and packaged (npm/PyPI) MCP servers with keyless OAuth sign-in, on-demand tool discovery, live resource subscriptions, and an owner approval gate.

Start with the [README](https://github.com/duq-ecosystem/duq#readme); to propose a change, read
[CONTRIBUTING.md](https://github.com/duq-ecosystem/duq/blob/master/CONTRIBUTING.md).
