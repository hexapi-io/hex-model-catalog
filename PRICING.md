# HEX published usage rates

The 29 November 2026 pricing update applies to chat, image, and video usage. Some rates decreased and some increased. Confirm the rate before sending a new request. [Live HEX pricing](https://hexapi.io/pricing)

## Abliterated rate reductions

These standard rates decreased on 29 November 2026. Prices are in USD per 1 million tokens. The full current tariff is below. [HEX Telegram announcement](https://t.me/hex_api/28)

| Model | Token category | Previous | Current | Reduction |
| --- | --- | ---: | ---: | ---: |
| GLM 5.3 Abliterated | Input | $1.00 | $0.5750 | 42.5% |
| GLM 5.3 Abliterated | Cache read | $0.40 | $0.2346 | 41.4% |
| GLM 5.3 Flash Abliterated | Input | $0.75 | $0.2899 | 61.3% |
| GLM 5.3 Flash Abliterated | Output | $2.50 | $1.0320 | 58.7% |
| GLM 5.3 Flash Abliterated | Cache read | $0.30 | $0.0744 | 75.2% |
| DeepSeek V4 Pro Abliterated | Input | $1.00 | $0.5319 | 46.8% |
| DeepSeek V4 Pro Abliterated | Output | $4.00 | $1.9052 | 52.4% |
| DeepSeek V4 Pro Abliterated | Cache read | $0.10 | $0.0669 | 33.1% |
| DeepSeek V4.1 Flash Abliterated | Input | $0.75 | $0.5319 | 29.1% |
| DeepSeek V4.1 Flash Abliterated | Output | $3.1250 | $1.9052 | 39.0% |
| DeepSeek V4.1 Flash Abliterated | Cache read | $0.1375 | $0.0669 | 51.4% |

## Standard text-model rates

USD per 1 million tokens. The rates below are the standard public prices as of this update. Your HEX account shows the price that applies to you.

| Model | Input | Output | Cache read | Cache write |
| --- | ---: | ---: | ---: | ---: |
| Claude Fable 5.1 | $7.2453 | $36.2266 | $0.3176 | $7.2453 |
| Claude Fable 5.2 | $5.9238 | $29.6192 | $0.2468 | $5.9238 |
| Claude Haiku 5.5 | $0.3658 | $1.8074 | $0.0381 | $0.3658 |
| Claude Opus 5.5 | $2.9998 | $9.7346 | $0.5183 | $2.9998 |
| Claude Sonnet 5 | $1.4656 | $7.328 | $0.283 | $1.4656 |
| Claude Sonnet 5.5 | $1.4724 | $7.3619 | $0.2155 | $1.4724 |
| DeepSeek V4 Pro | $0.8061 | $2.4183 | $0.1633 | $0.8061 |
| DeepSeek V4 Pro Abliterated | $0.5319 | $1.9052 | $0.0669 | $0.5319 |
| DeepSeek V4.1 Flash | $0.2429 | $0.6167 | $0.0199 | $0.2429 |
| DeepSeek V4.1 Flash Abliterated | $0.5319 | $1.9052 | $0.0669 | $0.5319 |
| GLM 5.3 | $1.009 | $3.1711 | $0.1874 | $1.009 |
| GLM 5.3 Abliterated | $0.575 | $2.1003 | $0.2346 | $0.575 |
| GLM 5.3 Flash | $0.076 | $0.2483 | $0.0256 | $0.076 |
| GLM 5.3 Flash Abliterated | $0.2899 | $1.032 | $0.0744 | $0.2899 |
| GPT-5.6 Sol | $1.3981 | $9.6168 | $0.3991 | $1.3981 |
| GPT-5.6 Terra | $0.7241 | $4.3443 | $0.2089 | $0.7241 |
| GPT-6 Astra | $3.4657 | $14.5997 | $0.483 | $3.4657 |
| GPT-6.1 Sol | $0.4844 | $2.2172 | $0.0358 | $0.4844 |
| GPT-6.1 Terra | $0.4953 | $2.4764 | $0.0917 | $0.4953 |
| GPT-6.2 Astra | $3.9893 | $19.9467 | $0.4356 | $3.9893 |
| GPT-6.2 Sol | $0.9973 | $4.9867 | $0.0748 | $0.9973 |
| Grok 4.7 | $0.4223 | $0.8985 | $0.1704 | $0.4223 |
| Kimi K3.1 Pro | $2.4828 | $11.841 | $0.4404 | $2.4828 |
| Qwen 3.8 Max | $1.4491 | $4.3472 | $0.1811 | $1.4491 |

## Image, video, and Studio rates

Media prices depend on the operation, output size, duration, and other billable inputs. Retrieve the media catalog with an authenticated GET request to `/v1/media/catalog` and confirm the total using `/v1/media/quote` before generation.
