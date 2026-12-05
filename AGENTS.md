# AGENTS.md

Projeto full-stack de busca de voos (pt-BR). Dois pacotes independentes (`backend/` e `frontend/`), sem workspaces — cada um com `package.json`, `npm install` e `npm run` próprios. Sem testes e sem CI.

## Comandos

| Ação | Comando | Observações |
| --- | --- | --- |
| Banco p/ dev | `docker compose up -d db` (na raiz) | Sobe só o Postgres do Compose em `127.0.0.1:5433`. Necessário antes do backend dev |
| Backend dev | `cd backend && npm run dev` | `tsx --env-file=../.env --watch src/server.ts` → porta `PORT` (padrão **3000**). Lê o `.env` da raiz via `--env-file` |
| Frontend dev | `cd frontend && npm run dev` | Vite → porta **5173**; `server.proxy` repassa `/api/*` p/ `localhost:3000` |
| Backend build | `cd backend && npm run build` | `tsc` → `dist/` (gitignored) |
| Backend start | `cd backend && npm start` | `node dist/src/server.js` — **não** carrega o `.env` da raiz (ver gotcha abaixo) |
| Frontend build | `cd frontend && npm run build` | `tsc -b && vite build` |
| Frontend lint | `cd frontend && npm run lint` | **Já falha com erros pré-existentes** (ver abaixo) |
| Migrations | `cd backend && npx prisma migrate dev` | precisa `DATABASE_URL` acessível no cwd (ver gotcha) |
| Subir tudo | `docker compose up --build` | Só o frontend (nginx) é publicado, em **5173**; backend **sem porta publicada** (acesso via `/api`); db em `127.0.0.1:5433`. Usa `.env` da raiz |
| Testes | — | Não existem. `npm test` no backend é stub que retorna erro |

## Gotchas de ambiente (`.env`)

- O `.env` real fica só na **raiz** do repo (gitignored); `.env.example` documenta as variáveis: `DATABASE_URL`, `DUFFEL_API_KEY`, `JWT_SECRET`, `GOOGLE_CLIENT_ID`, `PORT`, `TRUST_PROXY`, `VITE_GOOGLE_CLIENT_ID`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`.
- **Valores por ambiente** (o `.env` é o do dev local; o Compose fixa os seus):
  - `DATABASE_URL`: no `.env`, `localhost:5433` (Postgres do Compose), com valores por extenso — o Node **não** expande `${...}`. No Compose, o backend monta a URL a partir dos `POSTGRES_*` com host `db`, ignorando a do `.env`.
  - `TRUST_PROXY`: `0` no dev (`.env`), fixo `1` no Compose (nginx na frente), `2` na Railway (borda + nginx). Valor errado = rate limit contando o IP errado ou aceitando `X-Forwarded-For` forjado.
- `backend/prisma.config.ts` e `backend/src/lib/prisma.ts` usam `dotenv/config`, que lê `.env` do **cwd**. `npm start` e comandos `prisma` rodam a partir de `backend/`, então NÃO enxergam o `.env` da raiz — exporte as variáveis no shell ou crie `backend/.env` se precisar rodá-los localmente.
- `npm run dev` (backend) é a exceção: o `--env-file=../.env` do tsx injeta as variáveis da raiz.
- **Front e API na mesma origem via proxy `/api`**: o axios usa `baseURL: "/api"`; quem repassa é o `server.proxy` do Vite (dev) ou o nginx do container do front (Compose/produção), ambos **removendo** o prefixo (`/api/reviews` → `/reviews`). As rotas do backend **não** têm `/api`. Não há CORS nem `withCredentials` — não reintroduza sem voltar à arquitetura de domínios separados.
- nginx: `frontend/nginx.conf.template` é copiado p/ `/etc/nginx/templates/`; a imagem oficial faz `envsubst` **no start do container** com `BACKEND_URL` (Compose: `http://backend:3000`; Railway: rede privada). Variáveis do próprio nginx (`$host` etc.) não são afetadas.
- Redirects no backend devem ser **relativos** (ex.: `/docs` → `"docs/"`): um redirect absoluto perde o prefixo `/api` atrás do proxy.

## Backend (Express 5 + Prisma 7 + PostgreSQL)

- ESM puro (`"type": "module"`) com `NodeNext` → imports relativos **exigem extensão `.js`** (ex.: `../routes/routes.js`).
- Camadas: `routes/` → `controllers/` → `services/` → `providers/` (chamadas a APIs externas). Esquemas Zod em `schemas/`; validação via `middlewares/validate.middleware.ts`.
- Auth: JWT em cookie chamado `user` (5h), bcrypt p/ senha. As opções do cookie ficam em `sessionCookieOptions` (`controllers/auth.controller.ts`: `httpOnly`, `sameSite: "lax"`, `secure` só com `NODE_ENV=production`) e são reutilizadas nos dois logins e no `clearCookie` do logout — mantenha as três iguais. Login com Google via `POST /auth/google`: o frontend envia o ID token do botão GIS (`@react-oauth/google`) e o backend valida com `google-auth-library` (`providers/google.provider.ts`); usuários Google têm `password` nulo e `googleId`. O Vite lê `VITE_*` do `.env` da raiz (`envDir: ".."`). `middlewares/auth.middleware.ts` anexa `req.user`.
- Prisma: generator `prisma-client` com output em `backend/generated/prisma` (**gitignored**) + adapter `@prisma/adapter-pg`. O schema **não tem `url`** — a connection string vem do runtime/`prisma.config.ts`. Após mexer no schema: `npx prisma generate` + migration. Deploy usa `npx prisma migrate deploy`.
- APIs externas: **Duffel** (`@duffel/api`, token `DUFFEL_API_KEY`, modo teste gera dados sandbox) para voos e autocomplete de localidades; **Frankfurter.dev** (`GET /v2/rate/USD/BRL`) para câmbio — preço final = `total_amount` × taxa, em BRL (`services/flight.service.ts`).
- Histórico de pesquisas: `GET/POST /history` (autenticado). `pages/Flights.tsx` envia cada busca do usuário logado; o backend guarda no máximo **10** por usuário (`HISTORY_LIMIT` em `services/history.service.ts`), descartando as mais antigas, e repetir uma busca idêntica só a move para o topo. A aba Histórico do perfil lista da mais recente para a mais antiga e linka de volta para `/flights` com os mesmos parâmetros.
- Rate limit: `express-rate-limit` em `middlewares/rate-limit.middleware.ts` — limite global por IP em `server.ts` + limites próprios em login/Google (só falhas), cadastro, busca de voos/localidades e escrita de reviews/histórico (estes por usuário). Store em memória: zera ao reiniciar e não é compartilhado entre instâncias. Atrás de proxy reverso, defina `TRUST_PROXY` (nº de proxies), senão todos os clientes contam como o IP do proxy. Rota nova que chama API externa ou grava no banco deve ganhar um limitador.
- Swagger: spec OpenAPI 3.1 em `src/docs/openapi.ts`, servida via `swagger-ui-express` em `GET /docs/` (UI) e `GET /docs/openapi.json` — pelo front, `/api/docs/`. `servers` lista `/api` (padrão) e `http://localhost:3000` (backend direto no dev). Corpos de requisição vêm dos schemas Zod (`z.toJSONSchema`); respostas e query params são escritos à mão — **ao criar/alterar rota, atualize a spec**.

## Frontend (React 19 + Vite 8 + Tailwind v4)

- Tailwind v4 configurado via plugin `@tailwindcss/vite` — **não há `tailwind.config.js`**; estilos via CSS/`@theme`.
- Alias `@` → `./src` (vite + tsconfig). Kit shadcn/ui em `src/components/ui/`.
- Rotas definidas em `src/main.tsx` (`createBrowserRouter`): `/`, `/flights`, `/profile` (protegido via `ProtectedRoute`), `/login`, `/register`.
- Estado de sessão em `contexts/User.context.tsx` (carrega `/auth/me` no boot). UI 100% em pt-BR; preços formatados com `Intl.NumberFormat("pt-BR", BRL)`.

## Convenções e estado atual

- **Commits: conventional commits em inglês** (`feat:`, `chore:`, `docs:`...), histórico já segue esse padrão.
- `npm run lint` no frontend **falha hoje** com erros pré-existentes: `react-hooks/set-state-in-effect`, `react-refresh/only-export-components` e variáveis não usadas (ex.: `Header.tsx`, `LocationAutocomplete.tsx`, `Flights.tsx`, `MyReviewsTab.tsx`, `User.context.tsx`). Não adicione erros novos; corrigir os antigos é fora de escopo, a menos que pedido. Backend não tem script de lint.
- Arquivos gerados gitignored: `backend/generated/prisma`, `backend/dist`, `frontend/dist`. O `.env` nunca deve ser commitado.