# Datadog Demos · Catálogo por Indústria

Repositório central de demonstrações da **Datadog** organizadas por indústria, baseado nos repositórios da conta [`esterandradem9-stack`](https://github.com/esterandradem9-stack).

Inclui uma interface web navegável (`index.html`) com a identidade visual da Datadog (`#632CA6`), filtros por indústria, busca por cenário/produto e links diretos para cada repositório.

## Catálogo por Indústria

### Saúde

#### [Dogtor Hospital](https://github.com/esterandradem9-stack/dogtor-hospital)
- **Setor:** Hospital Veterinário & Portal do Paciente
- **Produtos Datadog:** RUM, Core Web Vitals, Error Tracking, Session Replay
- **Stack:** React 19, TypeScript, Vite, Tailwind CSS
- **O que é simulado na aplicação:**
  - **LCP:** imagem hero lenta via `/__sim/slow-image` com atraso e tamanho configuráveis.
  - **INP:** bloqueio síncrono da main thread em cliques de CTAs e botões de agendamento.
  - **CLS:** injeção tardia de banners no topo e na seção de agendamento.
  - **Erro de JS (`throw`):** `TypeError` não tratado ao confirmar consulta.
  - **HTTP 500 (`http500`):** falha controlada em `POST /__sim/booking` com banner de erro.

---

### Serviços Financeiros

#### [Pedigree Bank](https://github.com/esterandradem9-stack/bank-pedigree)
- **Setor:** Banco Digital & Microsserviços (Pix, Cartão e Cashback)
- **Produtos Datadog:** APM, Database Monitoring, Logs, Continuous Profiler, RUM, AppSec / In-App WAF, Code Security
- **Stack:** React, Node.js/Express, Python/FastAPI, PostgreSQL, Redis, Docker Compose
- **O que é simulado na aplicação (8 cenários via painel `/chaos`):**
  - `query_lenta_antifraude`: consulta sem índice em 2 milhões de linhas elevando o Pix de ~0,1 s para ~3,5 s.
  - `n_mais_um_extrato`: extrato fazendo 1 query por transação (2 → 32 consultas no Postgres).
  - `rate_limit_racaomax`: parceiro devolve 429 e serviço de cashback responde 502.
  - `vazamento_memoria`: serviço de notificação retém objetos em memória para análise no Profiler.
  - `regressao_deploy`: tráfego parcial para `pix-au-au` 1.3.0 gerando ~15% de erro (`PixAuAuInternalError`).
  - `timeout_cascata`: leitura lenta na conta estoura o timeout do Pix e o BFF devolve 504.
  - `erro_frontend`: resposta fora do contrato ao bloquear o cartão gerando erro real de JS.
  - `pix_suspeito`: teste de In-App WAF com bloqueio HTTP 403 no Pix suspeito.

---

## Como visualizar a interface navegável

- **Localmente:** abra o arquivo `index.html` diretamente no navegador.
- **GitHub Pages:** em **Settings → Pages**, selecione a branch `main` (pasta `/root`). *(Obs.: em contas GitHub Free, o GitHub Pages exige que o repositório esteja público.)*

## Como adicionar uma nova demo

Edite o array `DEMOS` em `index.html` e adicione o novo item com `industry`, `name`, `repoUrl`, `products` e `simulations`. As abas de indústria e os contadores do topo são atualizados automaticamente.
