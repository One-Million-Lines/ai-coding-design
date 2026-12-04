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

A Git repository is mandatory from day one.

```text
                IDEA
                  |
                  v
             [ Git repo ]
                  |
                  v
            [ Research ] <-----------------+
                  |                        |
                  v                        | refine
          [ Requirements ] ----------------+
                  |
                  v
          [ Architecture ]
                  |
                  v
         [ Infrastructure ]
                  |
                  v
         [ Implementation ] <--------------+
                  |                        |
                  v                        | fix
       [ Security + Testing ] --fail-------+
                  | pass + approve
                  v
            [ Delivery ] ---> RUNNING PROJECT
```

1. [Research](research/README.md) - Turn an idea into an initial spec.
2. [Requirements](requirements/README.md) - Define what to build.
3. [Architecture](architecture/README.md) - Design how it works.
4. [Infrastructure](infrastructure/README.md) - Choose the repo, hosting, servers and databases.
5. [Implementation](implementation/README.md) - Direct the coding agent.
6. [Security](security/README.md) - Protect the system from day one.
7. [Testing](testing/README.md) - Prove that it works.
8. [Delivery](delivery/README.md) - Ship it and keep it running.

Give the agent context. Work in small steps. Verify every result.
