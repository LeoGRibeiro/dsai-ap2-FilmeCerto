# Notas de passagem: Filme Certo depois da AP2

> Para Alexsandro Costa e Jonathan Fagundes, autores da AP1 e clientes da AP2. Escrito por Leonardo Ribeiro e Lucas Reis em 30/11/2026, na entrega do fork [LeoGRibeiro/dsai-ap2-FilmeCerto](https://github.com/LeoGRibeiro/dsai-ap2-FilmeCerto), que volta para o repositório de vocês por PR.

O app continua com a mesma pilha (Next.js 16, Supabase, TMDB) e as mesmas três variáveis de ambiente. Nada da AP1 foi reescrito ou apagado. Cada parte tem issue, spec em `SPEC/`, PR aprovado e testes. As partes que ampliaram o [pedido do cliente](pedido-do-cliente.md) (funil, "Até que horas?", compartilhar, séries no início e na busca, aviso de episódio) levaram o rótulo `pergunta-cliente` na issue (#17, #22, #25, #33 e #45).

## 1. O que mudou

| Funcionalidade                                                                                                    | Pedido                  | Spec                                                                                                                                                                                                                                 | PRs                |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------ |
| Métricas de uso: eventos anônimos e a página `/metricas` com o funil do wizard                                    | 3.1                     | [metricas](../../SPEC/2026-11-18-metricas.md), [metricas-funil](../../SPEC/2026-11-18-metricas-funil.md)                                                                                                                             | #13, #18           |
| Wizard "O que ver hoje?": 3 perguntas, 4 cliques, motivo, onde ver, trailer e "termina às"                        | 3.2, 3.4                | [wizard-noite](../../SPEC/2026-11-18-wizard-noite.md)                                                                                                                                                                                | #14, #20           |
| "Até que horas?": só sugere o que termina a tempo                                                                 | 3.2                     | [noite-ate-que-horas](../../SPEC/2026-11-18-noite-ate-que-horas.md), [noite-tempo-disponivel](../../SPEC/2026-11-19-noite-tempo-disponivel.md)                                                                                       | #23, #32           |
| "Esse não" com "Muito longo" conferido na duração real                                                            | 3.2                     | [wizard-noite](../../SPEC/2026-11-18-wizard-noite.md)                                                                                                                                                                                | #50                |
| "Vou ver esse!" e "Como foi?"                                                                                     | 3.3                     | [como-foi](../../SPEC/2026-11-18-como-foi.md)                                                                                                                                                                                        | #15                |
| Compartilhar a noite, com página pública do título                                                                | 3.2                     | [noite-compartilhar](../../SPEC/2026-11-18-noite-compartilhar.md), [compartilhar-publico](../../SPEC/2026-11-25-compartilhar-publico.md)                                                                                             | #26, #55           |
| Séries: reações e listas com tipo, página da série e da temporada, wizard, início e busca                         | 3.5                     | [series-base](../../SPEC/2026-11-18-series-base.md), [series-pagina](../../SPEC/2026-11-18-series-pagina.md), [series-noite](../../SPEC/2026-11-18-series-noite.md), [series-descoberta](../../SPEC/2026-11-19-series-descoberta.md) | #21, #24, #28, #35 |
| Acompanhar série e aviso de episódio novo no início                                                               | 3.5                     | [aviso-episodio-novo](../../SPEC/2026-11-24-aviso-episodio-novo.md), [avisos-episodios](../../SPEC/2026-11-25-avisos-episodios.md)                                                                                                   | #46, #56           |
| "Noite a dois": sala com link, cada um responde no celular                                                        | 3.6                     | [noite-a-dois](../../SPEC/2026-11-18-noite-a-dois.md), [convite-cadastro](../../SPEC/2026-11-25-convite-cadastro.md)                                                                                                                 | #29, #54           |
| Filtro por idade e classificação indicativa                                                                       | pedido de 23/11         | [filtro-conteudo](../../SPEC/2026-11-23-filtro-conteudo.md), [filtro-idade](../../SPEC/2026-11-23-filtro-idade.md)                                                                                                                   | #39                |
| Navegação rápida (esqueleto em cada rota, sessão validada sem ir ao Auth)                                         | 1 (decidir mais rápido) | [navegacao-rapida](../../SPEC/2026-11-23-navegacao-rapida.md)                                                                                                                                                                        | #43                |
| Acessibilidade do wizard (teclado e foco)                                                                         | 1                       | [acessibilidade-wizard-noite](../../SPEC/2026-11-20-acessibilidade-wizard-noite.md)                                                                                                                                                  | #36                |
| Processo: CI com cobertura das linhas novas, `jscpd`, `gitleaks` e `pnpm audit`; hooks de trailers; `next` 16.4.6 | —                       | [visao-geral-ap2](../../SPEC/2026-11-17-visao-geral-ap2.md)                                                                                                                                                                          | #12, #19           |

Em números (30/11, contra `4ac8b98`): 17.466 linhas novas (7.185 da aplicação e 10.281 de testes), 21 specs novas, 10 migrations novas, 32 PRs, e 1.174 testes unitários contra os 305 da AP1.

## 2. Como operar

- **Variáveis de ambiente:** as mesmas da AP1 (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` e `TMDB_READ_TOKEN`). Nenhuma variável nova e nenhuma chave de serviço.
- **Banco:** 10 migrations novas em `supabase/migrations/` (de `20261118120000` a `20261125120000`), todas aditivas e com RLS em toda tabela nova. Depois de mesclar, aplique com `pnpm exec supabase db push` (confira antes com `--dry-run`).
- **Quem vê `/metricas`:** só as contas em `equipe_metricas`. Para liberar alguém, a pessoa cria conta no site e alguém roda no SQL Editor:
  `insert into public.equipe_metricas (usuario_id) select id from auth.users where email = '<e-mail>' on conflict do nothing;`
- **Auth:** em Authentication > URL Configuration, a Site URL e as Redirect URLs têm que apontar para o domínio da produção (`https://<domínio>/**`), senão o link de confirmação de e-mail volta para o lugar errado.
- **Previews da Vercel:** o ambiente Preview precisa das duas variáveis `NEXT_PUBLIC_*` copiadas de Production. Sem elas, o preview de um PR quebra com `EnvError`.
- **Conferir a produção:** `/api/health` devolve o SHA do commit servido.

## 3. Rollback

Do mais rápido ao mais profundo. Em todos os casos, confirme no fim com `curl -s https://<domínio>/api/health` que o `commit` é o esperado.

1. **Voltar a produção para um deploy anterior** (minutos, sem mexer no código): na Vercel, Deployments, escolher o deploy anterior da `main` e clicar em **Instant Rollback** (ou `vercel rollback <url-do-deploy>`). Depois do rollback, a Vercel para de promover sozinha os deploys novos da `main`; para voltar ao normal, use **Undo Rollback** ou `vercel promote <url>`.
2. **Desfazer uma funcionalidade no código:** numa branch `fix/`, `git revert --no-commit -m 1 <sha do merge do PR>`, depois `git commit` com a mensagem e os trailers, PR e merge. Não use `git revert --no-edit`: ele não passa pelo hook `commit-msg` e gera commit sem trailers. Nunca `push --force`.
3. **Banco:** as migrations só andam para frente e não se editam. As 10 da AP2 só criam tabelas, colunas com valor padrão, funções e políticas, então o código anterior continua funcionando com o banco novo, e um rollback do código não exige mexer no banco. O único ponto de atenção é a migration `20261118224000_tipo_midia_reacoes_listas`: a chave de `reacoes` e `lista_itens` passou a ser `(usuario_id, tipo, tmdb_id)`, com `tipo` padrão `filme`. O código da AP1 continua gravando filmes normalmente, mas mostraria como filme as reações e listas de séries, porque o mesmo `tmdb_id` pode ser um filme e uma série diferentes. Para voltar de vez ao código da AP1, faça antes um backup (`pnpm exec supabase db dump --linked --data-only -f backup.sql`) e crie uma migration nova que remova as linhas com `tipo = 'serie'`. Tabelas novas que o código revertido não usa podem ficar onde estão.

| Funcionalidade    | Migration                                                                         | O que o rollback do código deixa no banco                                             |
| ----------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Métricas          | `20261118120000_metricas`, `20261118181500_metricas_detalhes`                     | tabelas `eventos`, `contagem_climas`, `equipe_metricas` e funções de leitura, sem uso |
| "Como foi?"       | `20261118180000_escolhas_noite`                                                   | tabela `escolhas_noite`, sem uso                                                      |
| Séries            | `20261118224000_tipo_midia_reacoes_listas`                                        | coluna `tipo` (veja acima)                                                            |
| Noite a dois      | `20261118233000_salas_noite`, `20261123230000_limite_sala_noite`                  | tabela `salas_noite` (as salas expiram em 3 h) e funções                              |
| Filtro por idade  | `20261123190000_filtros_conteudo`, `20261123210000_filtro_idade`                  | tabela `filtros_conteudo`, sem uso                                                    |
| Aviso de episódio | `20261124145207_aviso_episodio_novo`, `20261125120000_avisos_episodios_politicas` | tabelas `acompanhamentos_series` e `avisos_episodios`, sem uso                        |

## 4. Custo em tokens

Todas as sessões de agente da AP2 estão em [`prompts/sessoes/`](../../prompts/sessoes/), com uma linha cada em [`prompts/custos.md`](../../prompts/custos.md) (somadas com `node scripts/custo-sessao.mjs`, que conta cada `message.id` uma vez e inclui os subagentes).

| Ferramenta                                              | Sessões | Entrada |     Saída | Cache (criação / leitura) | Custo                       |
| ------------------------------------------------------- | ------: | ------: | --------: | ------------------------: | --------------------------- |
| Claude Code (`claude-opus-5-5`, VS Code), de 17 a 25/11 |      16 |   5.202 | 2.291.991 |   8.944.295 / 421.868.106 | não informado pela extensão |
| Antigravity (`gemini-3-8-flash`), 28/10                 |       1 | 784.124 |    18.501 |             — / 3.577.710 | US$ 2,15                    |

A sessão de fechamento de 30/11 está na tabela do `custos.md`. Quase todo o volume é leitura de cache, porque as sessões longas releem o contexto a cada passo. Os commits gerados por outra ferramenta (`Agent: GPT-6`, PR #46) têm só um resumo reconstruído da sessão ([`2026-11-24-chatgpt-pr-46.md`](../../prompts/sessoes/2026-11-24-chatgpt-pr-46.md)), sem tokens nem custo.

## 5. O que fica pendente

Limitações conhecidas, achadas no teste completo da produção em 24/11 e na revisão de 30/11:

1. **Filtro por idade:** o `certification.lte` do TMDB aceita o filme se _alguma_ data no Brasil estiver no limite, e a página usa a mais alta. Com "Até 10 anos", 2 de 140 títulos do início eram 12. Corrigir exige conferir a classificação nos detalhes.
2. **Duração de série:** sem `episode_run_time`, vale o último episódio, o que distorce séries com final longo (Game of Thrones mostra "Episódios de 1h 20min").
3. **Detalhes da interface:** a noite a dois oferece "Sozinho" em "Com quem vai assistir?", e série sem votos mostra "★ 0.0".
4. **Contagem de climas:** `registrar_clima` aceita qualquer pessoa logada e só respostas válidas, mas não limita quantas vezes a mesma pessoa conta; quem chamar a RPC em laço infla `/metricas`.
5. **Fora do escopo das specs:** cada spec lista o que ficou de fora na seção "Fora do escopo". Os principais: notificação de episódio novo por e-mail ou push e verificação em segundo plano (o aviso é gerado e aparece só quando a pessoa abre o início), e sugerir o episódio novo no wizard.
