# Custos das sessÃµes com agentes

Como os nÃºmeros foram obtidos:

- **Claude Code:** soma de `message.usage` das mensagens do assistente no `.jsonl` de cada sessÃ£o, contando cada `message.id` uma vez sÃ³ (incluindo subagentes, se houver). O `node scripts/custo-sessao.mjs prompts/sessoes/<sessÃ£o>.jsonl` faz essa soma, inclui sozinho os `.jsonl` da pasta `<sessÃ£o>/subagents/` e imprime a linha da tabela (`--ferramenta` e `--custo` mudam as duas colunas de texto). A extensÃ£o do VS Code nÃ£o tem `/cost`, entÃ£o o custo fica como nÃ£o disponÃ­vel e os tokens cumprem o critÃ©rio.
- **Antigravity:** os valores da linha `"type":"cost-state"` da prÃ³pria exportaÃ§Ã£o (`usage` e `modelUsage[...].costUSD`).

## AP2

| sessÃ£o | ferramenta | modelo | tokens entrada | tokens saÃ­da | cache (criaÃ§Ã£o/leitura) | custo estimado |
|---|---|---|---:|---:|---:|---|
| [2026-10-28-2235-antigravity.jsonl](sessoes/2026-10-28-2235-antigravity.jsonl) | antigravity | gemini-3-8-flash | 784.124 | 18.501 | â€” / 3.577.710 | US$ 2,15 (informado pela ferramenta) |
| [2026-11-17-1407-claude-code.jsonl](sessoes/2026-11-17-1407-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 280 | 138.107 | 1.105.885 / 17.094.031 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-17-1455-claude-code.jsonl](sessoes/2026-11-17-1455-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 138 | 27.069 | 92.245 / 4.345.431 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-18-1006-claude-code.jsonl](sessoes/2026-11-18-1006-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 108 | 49.573 | 127.407 / 6.290.156 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-18-1037-claude-code.jsonl](sessoes/2026-11-18-1037-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 98 | 69.971 | 162.902 / 6.719.199 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-18-1117-claude-code.jsonl](sessoes/2026-11-18-1117-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 122 | 65.266 | 162.175 / 8.654.754 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-18-1920-claude-code.jsonl](sessoes/2026-11-18-1920-claude-code.jsonl) (+ 9 subagentes em [`2026-11-18-1920-claude-code/subagents/`](sessoes/2026-11-18-1920-claude-code/subagents/)) | claude-code (VS Code), orquestraÃ§Ã£o | claude-opus-5-5 | 1.942 | 988.217 | 4.082.325 / 171.670.376 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-19-1611-claude-code.jsonl](sessoes/2026-11-19-1611-claude-code.jsonl) (+ 3 subagentes em [`2026-11-19-1611-claude-code/subagents/`](sessoes/2026-11-19-1611-claude-code/subagents/)) | claude-code (VS Code), orquestraÃ§Ã£o | claude-opus-5-5 | 388 | 157.549 | 508.813 / 19.161.744 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-23-1512-claude-code.jsonl](sessoes/2026-11-23-1512-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 88 | 33.249 | 107.784 / 4.591.216 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-23-1559-claude-code.jsonl](sessoes/2026-11-23-1559-claude-code.jsonl) (+ 1 subagente em [`2026-11-23-1559-claude-code/subagents/`](sessoes/2026-11-23-1559-claude-code/subagents/)) | claude-code (VS Code) | claude-opus-5-5, claude-haiku-5-5 | 572 | 287.804 | 567.719 / 65.792.995 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-23-1804-claude-code.jsonl](sessoes/2026-11-23-1804-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 478 | 140.771 | 336.126 / 47.337.887 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-23-2037-claude-code.jsonl](sessoes/2026-11-23-2037-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 22 | 1.623 | 25.790 / 477.272 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-24-0927-claude-code.jsonl](sessoes/2026-11-24-0927-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 98 | 28.061 | 151.101 / 4.386.300 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-24-chatgpt-pr-46.md](sessoes/2026-11-24-chatgpt-pr-46.md) (resumo retrospectivo, PR #46) | ChatGPT | não confirmado | não disponível | não disponível | não disponível | não disponível |
| [2026-11-24-0943-claude-code.jsonl](sessoes/2026-11-24-0943-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 12 | 5.971 | 45.004 / 271.845 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-24-1810-claude-code.jsonl](sessoes/2026-11-24-1810-claude-code.jsonl) | claude-code (VS Code) | claude-opus-5-5 | 316 | 80.562 | 329.421 / 28.026.545 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-24-1904-claude-code-continuacao.jsonl](sessoes/2026-11-24-1904-claude-code-continuacao.jsonl) (continuaÃ§Ã£o da sessÃ£o de 24/11 18:10 atÃ© 25/11 18:09) | claude-code (VS Code) | claude-opus-5-5 | 66 | 18.922 | 283.259 / 8.614.140 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-25-1815-claude-code.jsonl](sessoes/2026-11-25-1815-claude-code.jsonl) (+ 3 subagentes em [`2026-11-25-1815-claude-code/subagents/`](sessoes/2026-11-25-1815-claude-code/subagents/)) | claude-code (VS Code) | claude-opus-5-5 | 474 | 199.276 | 856.339 / 28.434.215 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |
| [2026-11-30-1517-claude-code.jsonl](sessoes/2026-11-30-1517-claude-code.jsonl) (+ 1 subagente em [`2026-11-30-1517-claude-code/subagents/`](sessoes/2026-11-30-1517-claude-code/subagents/)) | claude-code (VS Code) | claude-opus-5-5, claude-haiku-5-5 | 146 | 79.790 | 178.259 / 9.377.477 | nÃ£o disponÃ­vel (extensÃ£o VS Code) |

## AP1 (sessÃµes dos autores originais, herdadas com o fork)

| sessÃ£o | ferramenta | modelo | tokens entrada | tokens saÃ­da | cache (criaÃ§Ã£o/leitura) | custo estimado |
|---|---|---|---:|---:|---:|---|
| [2026-10-02-1418-claude-code.jsonl](sessoes/2026-10-02-1418-claude-code.jsonl) | claude-code | claude-opus-5-5 | 172 | 57.388 | 136.730 / 9.485.604 | nÃ£o registrado na exportaÃ§Ã£o |
| [2026-10-02-1604-claude-code.jsonl](sessoes/2026-10-02-1604-claude-code.jsonl) | claude-code | claude-opus-5-5 | 720 | 444.411 | 1.464.481 / 134.394.158 | nÃ£o registrado na exportaÃ§Ã£o |
| [2026-10-05-2154-claude-code.jsonl](sessoes/2026-10-05-2154-claude-code.jsonl) | claude-code | claude-opus-5-5 | 320 | 127.719 | 306.873 / 29.741.029 | nÃ£o registrado na exportaÃ§Ã£o |
| [2026-10-06-1639-claude-code.jsonl](sessoes/2026-10-06-1639-claude-code.jsonl) | claude-code | claude-opus-5-5 | 182 | 74.129 | 218.753 / 15.114.369 | nÃ£o registrado na exportaÃ§Ã£o |
| [2026-10-13-1502-claude-code.jsonl](sessoes/2026-10-13-1502-claude-code.jsonl) | claude-code | claude-opus-5-5 | 216 | 151.119 | 650.112 / 27.482.369 | nÃ£o registrado na exportaÃ§Ã£o |
| [2026-10-23-2120-claude-code.jsonl](sessoes/2026-10-23-2120-claude-code.jsonl) | claude-code | claude-opus-5-5 | 52 | 20.173 | 138.383 / 1.902.185 | nÃ£o registrado na exportaÃ§Ã£o |
| [2026-10-23-2130-claude-code-loop-rodada1.jsonl](sessoes/2026-10-23-2130-claude-code-loop-rodada1.jsonl) | claude-code (`-p`, loop) | claude-sonnet-5-5 | 24 | 4.315 | 35.436 / 666.895 | nÃ£o registrado na exportaÃ§Ã£o |

