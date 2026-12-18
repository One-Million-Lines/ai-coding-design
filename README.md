# AI Coding Design

For most projects, writing code by hand is not worth it anymore.

Let AI write, debug, refactor and test the code. You design the system. You make the decisions. You own what ships.

## Coding models

- Google - [Gemini](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)
- Microsoft - [MAI Code](https://microsoft.ai/models/mai-code-2/)
- OpenAI - [GPT](https://developers.openai.com/api/docs/guides/code-generation), [GPT-Codex](https://openai.com/index/introducing-gpt-5-2-codex/)
- Anthropic - [Claude Fable, Opus, Sonnet and Haiku](https://platform.claude.com/docs/en/models/overview)
- DeepSeek - [DeepSeek V, R1 and Coder](https://api-docs.deepseek.com/updates/)
- Alibaba - [Qwen Coder](https://help.aliyun.com/en/model-studio/qwen-coder)
- Mistral - [Devstral](https://mistral.ai/news/devstral-2-vibe-cli/), [Codestral](https://mistral.ai/news/codestral-25-08/)
- Moonshot AI - [Kimi](https://platform.kimi.ai/docs/models)
- Z.ai - [GLM](https://z.ai/blog/glm-5.1)
- MiniMax - [MiniMax M](https://www.minimax.io/blog/minimax-m3)
- xAI - [Grok](https://x.ai/build)
- Meta - [Muse Spark](https://ai.meta.com/blog/introducing-muse-spark-meta-model-api/), [Code Llama](https://ai.meta.com/blog/code-llama-large-language-model-coding/)
- ByteDance - [Seed](https://seed.bytedance.com/en/models)
- Amazon - [Nova](https://aws.amazon.com/about-aws/whats-new/2025/04/amazon-nova-premier-complex-tasks-model-distillation/)

Use a coding agent with repo and terminal access, such as Codex, Claude Code or GitHub Copilot. Judge models on real tasks. Compare quality, time and cost.

## Build a project

A Git repository is mandatory from day one. Commit the spec as you refine it.

Use the [AI workflow](ai-workflow/README.md) from the first prompt. Apply [security](security/README.md) and [testing](testing/README.md) throughout.

```text
       IDEA -> Git repo
                |
                v
  +-> Research + Validation
  |             |
  |             v
  +-- Requirements + UX/UI <-------------------+
                |                              |
                v                              |
    Architecture + Infrastructure              |
                |                              |
                v                              |
         Data management                       |
                |                              |
                v                              |
         Implementation <-----------+          |
                |                   | fix      |
                v                   |          |
        Deploy to staging           |          |
                |                   |          |
                v                   |          |
       Production ready? --- no ----+          |
                | yes                          |
                v                              |
       Launch -> Operations --- feedback ------+
```

1. [Research](research/README.md) - Turn an idea into an initial spec.
2. [Product validation](validation/README.md) - Find out who needs it and why.
3. [Requirements](requirements/README.md) - Define the first release.
4. [UX/UI design](design/README.md) - Test the main flow with a prototype.
5. [Architecture](architecture/README.md) - Design how it works.
6. [Infrastructure](infrastructure/README.md) - Choose hosting, servers and databases.
7. [Data management](data/README.md) - Track data from creation to deletion.
8. [Implementation](implementation/README.md) - Build one working feature at a time.
9. [Delivery](delivery/README.md) - Build and deploy to staging.
10. [Production readiness](production-ready/README.md) - Audit the release before shipping.
11. [Launch](launch/README.md) - Roll out to real users.
12. [Operations](operations/README.md) - Keep it running. Feed issues back into requirements.

Give the agent context. Work in small steps. Verify every result.
