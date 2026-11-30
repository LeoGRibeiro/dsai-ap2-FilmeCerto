# Revisão do código gerado na AP2

> Relatório de revisão do Portão 2. Data: 30/11/2026, na `main` em `8084264`. Autores: Leonardo Ribeiro e Lucas Reis.

Quase todo o código da AP2 foi gerado por agentes: Claude Code (`claude-opus-5-5`) em quase todos os commits, Antigravity (`gemini-3-8-flash`) em 28/10 e GPT-6 no PR #46. Este relatório diz como o código foi revisado, o que a revisão achou e o que ainda não foi resolvido.

## 1. Como o código foi revisado

| Camada                        | O que faz                                                                                                                                                                                                                      | Evidência                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| Spec antes do código          | Cada funcionalidade começa por uma spec com critérios de aceitação numerados, commitada sozinha antes do código                                                                                                                | 21 specs em `SPEC/2026-11-*`                          |
| Portões locais                | `pnpm lint && pnpm typecheck && pnpm test && pnpm check:secrets` antes de cada push                                                                                                                                            | seção 0 do [AGENTS.md](../../AGENTS.md)               |
| CI (`verificar`)              | lint, typecheck, unitários, integração contra o Supabase local (migrations e RLS), E2E com Playwright e TMDB falso, cobertura das linhas novas, `jscpd`, `gitleaks` no histórico inteiro e `pnpm audit --audit-level critical` | `.github/workflows/ci.yml`; 89 de 101 builds verdes   |
| Leitura do autor              | Quem conduziu o agente lê o diff antes de abrir o PR e testa o fluxo no navegador                                                                                                                                              | sessões em `prompts/sessoes/`                         |
| Aprovação do outro integrante | A `main` só aceita PR com 1 aprovação e o check `verificar` verde                                                                                                                                                              | 32 de 32 PRs aprovados                                |
| Teste na produção             | Uso real do site logado e sem login, inclusive em 390 px                                                                                                                                                                       | teste completo de 24/11 no [TASKS.md](../../TASKS.md) |

**Limite honesto:** as 32 aprovações foram dadas sem nenhum comentário escrito no GitHub. A revisão que deixou rastro está nas sessões, nos testes e nas correções. A seção 3 registra a leitura linha a linha que a disciplina pede para autenticação, migrações e segredos, feita em 30/11.

## 2. O que a revisão achou no código gerado

| #   | Problema                                                                                                                                                                                | Como foi achado                       | Correção                                                                                                                                                                                                |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | "Muito longo" não encurtava a sugestão: o limite só ia ao `with_runtime.lte` do TMDB, e vieram filmes de 82, 86 e 90 min com máximo de 80                                               | teste na produção (24/11), issue #49  | PR #50: a duração é conferida nos detalhes, com teste que falha sem a mudança                                                                                                                           |
| 2   | Com `loading.tsx`, o layout pré-carregado ficava no cache do cliente e o onboarding entrava num laço `/dashboard` ↔ `/onboarding`                                                       | E2E no CI (23/11)                     | PR #43: toda action que muda sessão ou preferências chama `revalidatePath("/", "layout")` antes do `redirect`                                                                                           |
| 3   | Cada clique levava de 0,5 a 1,8 s sem retorno visual (nenhuma rota tinha `loading.tsx`, e proxy e header iam ao Auth a cada requisição)                                                 | medição na produção, issue #42        | PR #43: de 2 a 36 ms nos links; as respostas do wizard ainda levam de 317 a 375 ms                                                                                                                      |
| 4   | PR #46 (GPT-6): só o botão e as tabelas, sem gerar nem mostrar avisos; nenhum teste; acentos quebrados e BOM nos arquivos; migration sem comentários e sem políticas de insert e delete | leitura do PR depois do merge (24/11) | #47 (acentos e BOM), PR #56 (geração, cartão, testes) e a migration `20261125120000` com as políticas e os comentários. A migration original ficou como estava, porque migration publicada não se edita |
| 5   | Convidado sem conta da "Noite a dois" terminava no `/dashboard` depois do cadastro, longe da sala                                                                                       | teste do fluxo (25/11)                | PR #54: `?next=` sobrevive a login, cadastro e onboarding, sempre por `sanitizarNext`                                                                                                                   |
| 6   | O link do "Compartilhar" abria uma página que exige login                                                                                                                               | teste do fluxo (25/11)                | PR #55: página pública `/compartilhado/{tipo}/{id}`, só leitura                                                                                                                                         |
| 7   | 18 merges de PR saíram sem trailers (#1, #10, #11, #13, #14, #15, #32, #35, #36, #37, #39, #43, #46, #48, #50, #54, #55, #56), feitos pelo botão do GitHub                              | autoverificação da seção 0            | Regra de merge pelo terminal no AGENTS.md. A parcela de commits com trailers ficou acima de 80% mesmo assim                                                                                             |
| 8   | `git revert --no-edit` não passa pelo hook `commit-msg` e gera commit sem trailers                                                                                                      | autoverificação (23/11)               | Lição no TASKS.md e no plano de rollback: `git revert --no-commit` e depois `git commit`                                                                                                                |

## 3. Leitura linha a linha de autenticação, migrações e segredos (30/11)

**Autenticação** (`src/proxy.ts`, `src/lib/supabase/middleware.ts`, `src/features/auth/`, `src/app/api/eventos/route.ts`):

- `sanitizarNext` só aceita caminho interno: recusa o que não começa com `/`, `//`, `\` e espaços (open redirect). Todo `next` passa por ela, inclusive o que o PR #54 leva até o onboarding.
- Proxy e `obterUsuarioAtual` usam `getClaims()`, que valida o JWT com a chave assimétrica do projeto. As server actions e o `POST /api/eventos` continuam com `getUser()`, que confere a sessão no servidor de Auth antes de gravar.
- As rotas novas da área logada (`/serie`, `/noite`, `/metricas`) estão em `ROTAS_PROTEGIDAS`. A página pública `/compartilhado/...` só lê o TMDB, e para título +18 não mostra nada.
- `POST /api/eventos`: exige sessão, recusa corpo acima de 2 KB e valida com zod antes de gravar.

**Migrações** (as 10 de `supabase/migrations/20261118120000_*` a `20261125120000_*`):

- RLS ligada nas 8 tabelas novas, com políticas que comparam `usuario_id` com `(select auth.uid())`. `eventos` só aceita insert; `equipe_metricas` não tem política (só o SQL Editor altera).
- Toda função `security definer` tem `set search_path = ''`, tem o `execute` revogado de `public` e `anon`, e confere `auth.uid()` ou a equipe antes de agir. As funções da sala usam `for update` para que duas pessoas não ocupem a mesma vaga.
- Nenhum `drop table`. A troca de chave de `reacoes` e `lista_itens` usa `drop constraint` e `add primary key` e preserva as linhas.
- Cada tabela nova tem teste de integração em `tests/integration/` (métricas, como-foi, noite-a-dois, filtro-conteudo, series).

**Segredos:**

- Nenhuma chave de serviço do Supabase no código. Os módulos do TMDB e o leitor do título público importam `server-only`; só as duas variáveis `NEXT_PUBLIC_*` vão ao navegador, e o `pnpm check:secrets` confere o bundle.
- `gitleaks` varre o histórico inteiro no CI, com os falsos positivos justificados um a um em `.gitleaks.toml`. Antes de commitar cada sessão, procuramos `sb_secret_`, JWT, `TMDB_READ_TOKEN=`, `ghp_`, `gho_` e `sk-`: até 30/11, só apareceram expressões regulares e marcadores.

**Achados da leitura de 30/11:**

| Gravidade       | Achado                                                                                                                                                                                               | Situação                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Alta (operação) | A migration `20261125120000_avisos_episodios_politicas` não estava aplicada na produção: sem a política de insert, o início não grava avisos de episódio, e o cartão do PR #56 nunca aparece no site | aplicada em 30/11 com `pnpm exec supabase db push` (15 de 15 em `migration list --linked`)         |
| Baixa           | `registrar_clima` aceita só respostas válidas, mas não limita quantas vezes a mesma conta conta um clima; quem chamar a RPC em laço infla o `/metricas`                                              | registrado nas [notas de passagem](notas-de-passagem.md)                                           |
| Baixa           | A migration `20261124145207` (PR #46) tem BOM no início e foi publicada sem comentários                                                                                                              | comentários adicionados pela `20261125120000`; o BOM fica, porque migration publicada não se edita |

## 4. O que ainda não está resolvido

- Limitações de produto do teste de 24/11: filtro por idade aceito pelo TMDB com a classificação mais baixa, duração de série distorcida pelo último episódio, "Sozinho" na noite a dois e "★ 0.0" em série sem votos. Estão na seção 5 das [notas de passagem](notas-de-passagem.md).
- A troca de resposta do wizard ainda leva cerca de 0,3 s, acima dos 100 ms da spec `navegacao-rapida`.
- A sessão do GPT-6 que gerou o PR #46 foi registrada em 30/11 (PR #58) como um resumo reconstruído depois ([`2026-11-24-chatgpt-pr-46.md`](../../prompts/sessoes/2026-11-24-chatgpt-pr-46.md)), não como a exportação da conversa, e sem tokens nem custo, que a ferramenta não mostrou.
