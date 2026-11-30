# Relatório final da AP2: Filme Certo

> Leonardo Ribeiro e Lucas Reis, Desenvolvimento de Software Apoiado por IA (UFPA, 2026). Entrega de 30/11/2026, `main` em `8084264` antes deste PR.

## 1. Resumo

Assumimos o Filme Certo da dupla Alexsandro Costa e Jonathan Fagundes como forward deployed engineers. O app ganhou o wizard "O que ver hoje?" (4 cliques até um filme com motivo, onde ver, trailer e hora de término), séries de ponta a ponta, "Noite a dois", "Como foi?", filtro por idade e métricas de uso, sem reescrever nada da AP1. Produção: <https://dsai-ap2-filme-certo.vercel.app>. O detalhe de cada funcionalidade, o rollback e o custo estão nas [notas de passagem](notas-de-passagem.md); a revisão do código gerado, em [revisao-do-codigo.md](revisao-do-codigo.md).

## 2. Investigação do uso real (Portão 1)

Registrada na issue #2. O app da AP1 não gravava nenhum evento de uso, então não havia como saber se "Me surpreenda", reações ou listas eram usados por alguém além dos autores. As únicas evidências eram a produção no ar e os diários das aulas 6 e 7 (uso do MCP com conta de teste). **Não havia gamificação**, e os clientes pediram que continuasse sem. Por isso a primeira entrega foi medir o uso (pedido 3.1): tabela `eventos`, contagem anônima dos climas do wizard e a página `/metricas` com o funil iniciados → concluídos → escolheram.

## 3. O que foi entregue

Em ordem de prioridade do [pedido do cliente](pedido-do-cliente.md):

| Pedido                       | Entregue                                                                                                        | Fora                                                    |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| 3.1 Métricas de uso          | eventos, `/metricas` com funil, trocas por motivo, "Como foi?" e trailers por origem                            | gráficos, filtro por período, exportação                |
| 3.2 Wizard "O que ver hoje?" | 3 perguntas, "Voltar", motivo, "Esse não" com motivo, "Já vi", limite de trocas, "Até que horas?", compartilhar | guardar as respostas como preferência (o pedido proíbe) |
| 3.3 "Como foi?"              | "Vou ver esse!" e a pergunta no início, que vira reação e "Já assisti"                                          | —                                                       |
| 3.4 Trailer e "termina às"   | no resultado do wizard                                                                                          | —                                                       |
| 3.5 Séries                   | reações e listas com tipo, página da série e da temporada, wizard, início, busca e aviso de episódio novo       | notificação fora do app                                 |
| 3.6 "Noite a dois"           | sala com link, respostas em cada celular, sugestão que combina as duas, convite para quem não tem conta         | tempo real, mais de duas pessoas                        |
| Pedido de 23/11              | filtro por idade e classificação indicativa                                                                     | —                                                       |

## 4. Situação dos critérios (30/11)

Medido com os comandos das seções 0 e 10 do [AGENTS.md](../../AGENTS.md), na `main` em `8084264`:

| Critério                              | Mínimo               | Medido                                                                                                                                   |
| ------------------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Linhas novas (`cloc --diff 4ac8b98`)  | 100 mil              | 17.466 (7.185 da aplicação e 10.281 de testes): **abaixo**                                                                               |
| Duplicação (`jscpd`)                  | até 5%               | 1,12%                                                                                                                                    |
| Spec antes do código                  | 100%                 | 20 specs de funcionalidade, cada uma num commit só dela, antes do código que a cita                                                      |
| Commits com `Agent:` e `Spec:`        | 80%                  | 238 de 281 (84,7%)                                                                                                                       |
| Dias com commit / mediana             | 2 por semana / < 400 | 17, 18, 19, 20, 23, 24, 25 e 27/11 / mediana de 108 linhas. Entre o Portão 1 e 16/11 houve commit só em 28/10: **abaixo** nessas semanas |
| Sessões por dia com commit de agente  | 100%                 | todos os dias, com as sessões de 17, 23, 24 e 25/11 que faltavam registradas em 30/11                                                    |
| Parcela de commits de cada integrante | 30% cada             | Leonardo 257, Lucas 23 (8,2%): **abaixo**                                                                                                |
| Cobertura das linhas novas            | 70%                  | 91,4% (1.441 de 1.576)                                                                                                                   |
| CI                                    | verde / 80%          | `main` verde; 89 de 101 builds verdes (88%)                                                                                              |
| Merges por PR aprovado                | 100%                 | 32 de 32                                                                                                                                 |
| Segredos e alertas críticos           | zero                 | `gitleaks` sem vazamento; 0 críticos                                                                                                     |
| URL pública com o último commit       | no ar                | `/api/health` devolve `8084264`                                                                                                          |
| Tokens por sessão                     | 100%                 | todas as linhas de [`prompts/custos.md`](../../prompts/custos.md), exceto a sessão do GPT-6 do PR #46, registrada só como resumo         |

**Por que as linhas ficaram longe de 100 mil:** seguimos o filtro do cliente ("ajuda a decidir mais rápido?") e a regra de não inflar linhas. Mais da metade do que escrevemos é teste. Preferimos entregar menos código, com spec e teste para cada parte, a gerar volume.

**Por que a parcela do Lucas ficou baixa:** a divisão do [TASKS.md](../../TASKS.md) deixou a implementação com o Leonardo e os agentes, e a revisão e os merges com o Lucas. Os merges contam como commits dele, mas são poucos perto dos commits de implementação. A divisão deveria ter sido por issue desde o início.

## 5. Processo com agentes

- **Fluxo:** issue → branch → commit só da spec → commits pequenos com teste → PR com `--base main` → aprovação do outro integrante → merge. Os hooks em `.githooks/` bloqueiam commit na `main` e commit sem os trailers.
- **Orquestração (18 e 19/11):** uma sessão principal distribuiu 10 branches para até 4 subagentes, cada um num worktree próprio (`../ap2-wt/<letra>`). O isolamento automático do Claude Code recusou o caminho no Windows, então os worktrees foram criados à mão. O limite de uso de 5 horas da conta parou os agentes duas vezes, e eles foram retomados do ponto em que pararam.
- **Onde o agente errou e a gente corrigiu:** tabela da seção 2 de [revisao-do-codigo.md](revisao-do-codigo.md).

## 6. Dependências novas

Nenhuma dependência nova de produção. Mudaram:

| Pacote                               | Tipo                   | Por quê                                                                                                           | Commit    |
| ------------------------------------ | ---------------------- | ----------------------------------------------------------------------------------------------------------------- | --------- |
| `next` 16.3.8 → 16.4.6               | produção (atualização) | a 16.3.8 tinha dois alertas críticos de segurança, e o critério exige zero                                        | `508f1b7` |
| `eslint-config-next` 16.3.8 → 16.4.6 | desenvolvimento        | acompanha a versão do `next`                                                                                      | `508f1b7` |
| `@vitest/coverage-v8`                | desenvolvimento        | mede a cobertura das linhas novas no CI (critério de 70%); é o provedor oficial do Vitest, que o projeto já usava | `a181167` |
| `jscpd`                              | desenvolvimento        | mede a duplicação e reprova o CI acima de 5% (critério da disciplina)                                             | `1db34b5` |

## 7. Custo e orçamento de tokens

Gasto medido (detalhe por sessão em [`prompts/custos.md`](../../prompts/custos.md)):

| Ferramenta                                  | Sessões |     Saída | Cache (criação / leitura) | Custo                                  |
| ------------------------------------------- | ------: | --------: | ------------------------: | -------------------------------------- |
| Claude Code (`claude-opus-5-5`), 17 a 25/11 |      16 | 2.291.991 |   8.944.295 / 421.868.106 | não informado pela extensão do VS Code |
| Antigravity (`gemini-3-8-flash`), 28/10     |       1 |    18.501 |             — / 3.577.710 | US$ 2,15                               |

A leitura de cache é 97% do volume: sessões longas releem o contexto a cada passo. A sessão de orquestração de 18/11, sozinha, leu 171,7 milhões de tokens de cache.

**Orçamento para quem continuar**, tirado desses números (32 PRs, cerca de 72 mil tokens de saída por PR):

- Uma sessão por funcionalidade, de até 100 mil tokens de saída e 30 milhões de leitura de cache. Acima disso, encerrar a sessão, registrar e recomeçar a partir do TASKS.md, em vez de deixar o contexto crescer.
- Orquestração com subagentes só para trabalho paralelo de verdade, com no máximo 4 agentes. Cada subagente relê o projeto do zero.
- Somar os tokens no fim de cada sessão com `node scripts/custo-sessao.mjs` e conferir contra o orçamento antes de abrir a próxima.

## 8. Rollback

Plano completo na seção 3 das [notas de passagem](notas-de-passagem.md): Instant Rollback na Vercel, `git revert --no-commit -m 1` por PR, e migrations só para frente, todas aditivas.

## 9. Lições

1. **Spec antes do código funciona com agentes.** A tabela de critérios numerados virou a lista de testes, e os erros de produto (o "Muito longo", o convite sem conta) apareceram como critérios não cumpridos, não como surpresa.
2. **Teste na produção acha o que o CI não acha.** O bug #49 e as limitações de filtro e duração só apareceram usando o site com uma conta real.
3. **Regra que depende de memória falha.** Os merges pelo botão do GitHub saíram sem trailers 18 vezes, mesmo com a regra escrita. O que funcionou foram os hooks, que barram o commit.
4. **Código de agente sem revisão chega quebrado.** O PR #46 entrou sem testes, com acentos quebrados e sem gerar avisos; precisou de três correções.
5. **Migration mesclada não é migration aplicada.** A `20261125120000` ficou fora da produção de 27 a 30/11. O passo `supabase db push` depois do merge tem que estar no checklist do merge, não só no TASKS.md.
