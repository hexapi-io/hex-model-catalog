# HEX usage rates

Snapshot from the [public catalog](https://hexapi.io/api/models) on 22 December 2026. The table shows USD per million tokens, rounded to two decimal places for display. Check [live prices](https://hexapi.io/pricing) before sending a request.

| Model | Input | Output | Cache read | Cache write |
| --- | ---: | ---: | ---: | ---: |
| [DeepSeek V4.1 Flash 1214 Abliterated](models/deepseek-v4.1-flash-abliterated.md) | $0.19 | $0.57 | $0.07 | $0.53 |
| [GLM 5.3 Abliterated](models/glm-5.3-abliterated.md) | $0.24 | $0.89 | $0.23 | $0.57 |
| [GLM 5.3 Flash Abliterated](models/glm-5.3-flash-abliterated.md) | $0.18 | $0.66 | $0.07 | $0.29 |
| [Kimi K3.1 Pro Abliterated](models/kimi-k3.1-pro-abliterated.md) | $1.96 | $3.85 | $0.39 | $3.56 |
| [Qwen 4 35B Abliterated](models/qwen4-35b-abliterated.md) | $0.06 | $0.22 | &lt;$0.01 | $0.09 |
| [Amazon Ergo 1.0](models/ergo-1.0.md) | $0.34 | $1.01 | $0.02 | $0.34 |
| [Claude Haiku 5.5](models/claude-haiku-5-5.md) | $0.16 | $0.81 | $0.04 | $0.37 |
| [Claude Opus 5.5](models/claude-opus-5-5.md) | $1.34 | $4.36 | $0.52 | $3.00 |
| [Claude Sonnet 5.5](models/claude-sonnet-5-5.md) | $0.66 | $3.30 | $0.22 | $1.47 |
| [DeepSeek V4.1 Flash 1017](models/deepseek-v4.1-flash.md) | $0.04 | $0.15 | $0.02 | $0.24 |
| [DeepSeek V4.1 Flash 1017 Fast](models/deepseek-v4.1-flash-fast.md) | $0.05 | $0.17 | $0.01 | $0.05 |
| [DeepSeek V4.1 Flash 1214](models/deepseek-v4.1-flash-1214.md) | $0.13 | $0.23 | $0.02 | $0.13 |
| [DeepSeek V4.1 Flash 1214 Eco](models/deepseek-v4.1-flash-eco.md) | $0.05 | $0.17 | $0.01 | $0.04 |
| [DeepSeek V4.1 Flash 1214 Fast](models/deepseek-v4.1-flash-1214-fast.md) | $0.18 | $0.39 | $0.02 | $0.18 |
| [GLM 5.3](models/glm-5.3.md) | $0.45 | $1.42 | $0.19 | $1.01 |
| [GLM 5.3 Flash](models/glm-5.3-flash.md) | $0.03 | $0.11 | $0.03 | $0.08 |
| [GLM 5.3 Flash Free (PAYG)](models/glm-5.3-flash-free.md) | $0.01 | $0.04 | &lt;$0.01 | $0.01 |
| [GLM 5.4](models/glm-5.4.md) | $0.20 | $0.74 | $0.07 | $0.40 |
| [GPT 6 Luna](models/gpt-6-luna.md) | $0.05 | $0.12 | $0.03 | $0.15 |
| [GPT 6 Luna Free (PAYG)](models/gpt-6-luna-free.md) | $0.06 | $0.18 | $0.00 | $0.06 |
| [GPT 6.1 Terra](models/gpt-6.1-terra.md) | $0.14 | $0.52 | $0.09 | $0.50 |
| [GPT 6.2 SOL](models/gpt-6.2-sol.md) | $0.28 | $1.04 | $0.07 | $1.00 |
| [GPT 6.3 Astra](models/gpt-6.3-astra.md) | $0.92 | $3.36 | $0.20 | $2.18 |
| [Grok 4.7](models/grok-4.7.md) | $0.19 | $0.40 | $0.17 | $0.42 |
| [Kimi K3.1 Pro](models/kimi-k3.1-pro.md) | $0.62 | $3.47 | $0.44 | $2.48 |
| [Liquid LFM 3-1.7B](models/lfm3-1.7b.md) | $0.03 | $0.07 | $0.01 | $0.03 |
| [MiniMax M3](models/minimax-m3.md) | $0.07 | $0.15 | $0.03 | $0.07 |
| [MiniMax M3.1 Flash Fast](models/minimax-m3.1-flash-fast.md) | $0.04 | $0.18 | &lt;$0.01 | $0.04 |
| [Mistral 5 Nano](models/mistral-5-0-nano.md) | $0.01 | $0.04 | &lt;$0.01 | $0.01 |
| [Mistral Medium Free (PAYG)](models/mistral-medium-free.md) | $0.17 | $0.84 | $0.03 | $0.17 |
| [Qwen 3.8 Flash](models/qwen3.8-flash.md) | $0.04 | $0.13 | $0.01 | $0.04 |
| [Qwen 4 35B](models/qwen4-35b.md) | $0.06 | $0.19 | $0.02 | $0.06 |
| [SubQ Savant 1.4](models/subq-savant-1.4.md) | $0.09 | $0.22 | $0.01 | $0.09 |

“Free” is part of some model names. HEX charges the listed pay-as-you-go rates for those models.

## Image, video, and Studio rates

Media prices depend on the operation, output size, duration, and other billable inputs. Retrieve the media catalog with an authenticated GET request to `/v1/media/catalog` and confirm the total using `/v1/media/quote` before generation.
