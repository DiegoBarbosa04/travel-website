# Travel Website

Plataforma de busca de voos em português (pt-BR) com precificação convertida para Real (BRL), autenticação de usuários e sistema de avaliações. Projeto full-stack construído com React, Express e PostgreSQL.

## Funcionalidades

- **Busca de voos** — pesquisa de trechos de ida com autocomplete de aeroportos/cidades, seleção de data e quantidade de passageiros
- **Conversão de moeda** — preços retornados em USD pela API de voos são convertidos para BRL em tempo real
- **Filtros e ordenação** — filtro por faixa de preço, companhias aéreas e horário, além de ordenação por preço e duração
- **Autenticação** — cadastro e login com senha criptografada (bcrypt) ou com conta Google, e sessão via JWT em cookie
- **Avaliações** — usuários autenticados podem criar, editar e excluir avaliações
- **Histórico de pesquisas** — buscas de usuários autenticados são salvas e exibidas no perfil
- **Perfil do usuário** — área protegida com dados da conta, avaliações e histórico de pesquisas
- **Detalhes do voo** — itinerário completo com escalas, bagagem e composição da tarifa
- **Layout responsivo** — navegação com menu mobile, dark mode, animações de transição e interface em português
- **Documentação da API** — especificação OpenAPI 3.1 com interface Swagger UI

## Screenshots

| Home | Resultados da busca |
| --- | --- |
| ![Home](docs/screenshots/home.png) | ![Resultados da busca](docs/screenshots/flights.png) |

| Detalhes do voo | Perfil |
| --- | --- |
| ![Detalhes do voo](docs/screenshots/flight-details.png) | ![Perfil](docs/screenshots/profile.png) |

| Login | Swagger UI |
| --- | --- |
| ![Login](docs/screenshots/login.png) | ![Swagger UI](docs/screenshots/swagger.png) |

## Stack

| Camada | Tecnologias |
| --- | --- |
| Frontend | React 19, Vite 8, TypeScript, Tailwind CSS 4, shadcn/ui, React Router 7, React Hook Form + Zod |
| Backend | Node.js, Express 5, TypeScript, Prisma 7, Zod, JSON Web Token, bcrypt, Swagger UI (OpenAPI 3.1) |
| Banco de dados | PostgreSQL |
| APIs externas | Duffel API (voos e localidades), Frankfurter.dev (taxa de câmbio USD → BRL), Google Identity Services (login) |
| Infraestrutura | Docker, Docker Compose, Nginx |

## Arquitetura

```
┌────────────┐      ┌──────────────────┐  /api/* (proxy)  ┌──────────────┐   API calls   ┌──────────────────┐
│ Navegador  │ ───► │  Frontend        │ ───────────────► │  Express API │ ────────────► │   Duffel API     │
│            │ ◄─── │  nginx (Docker)  │                  │  (port 3000) │                └──────────────────┘
└────────────┘      │  ou Vite (dev)   │                  │      │       │ ────────────► ┌──────────────────┐
  JWT em cookie     └──────────────────┘                  │      ▼       │                │ Frankfurter.dev  │
  (mesma origem)                                          │  Prisma ORM  │                └──────────────────┘
                                                          │      │       │
                                                          │      ▼       │
                                                          │  PostgreSQL  │
                                                          └──────────────┘
```

O navegador só conversa com o frontend. Requisições para `/api/*` são repassadas ao backend com o prefixo removido (`/api/reviews` → `/reviews`): pelo **nginx** no Docker Compose e em produção, e pelo **proxy do Vite** no modo de desenvolvimento. Como site e API ficam na mesma origem, o cookie de sessão é de primeira parte (`HttpOnly`, `SameSite=Lax` e `Secure` em produção), não há necessidade de CORS e o backend não precisa ficar exposto publicamente.

A API também aplica **rate limit** por IP e por usuário (login, cadastro, buscas e escrita de dados), respondendo `429` quando o limite é excedido.

## Documentação da API

A API é documentada com **OpenAPI 3.1** e servida pelo próprio backend via Swagger UI, acessível pelo frontend (Docker Compose e modo de desenvolvimento):

- Swagger UI: http://localhost:5173/api/docs/
- Especificação JSON: http://localhost:5173/api/docs/openapi.json

No modo de desenvolvimento também dá para abrir direto no backend (http://localhost:3000/docs/); nesse caso, selecione o servidor `http://localhost:3000` no seletor da Swagger UI.

Os corpos de requisição são gerados a partir dos schemas Zod, então a documentação acompanha a validação real da API. Rotas autenticadas usam o cookie `user`: faça login por `POST /auth/login` na própria Swagger UI para testá-las.

## Endpoints da API

Resumo das rotas disponíveis. Parâmetros, corpos e respostas detalhados estão no [Swagger](#documentação-da-api). Pelo frontend, todas as rotas ficam sob o prefixo `/api` (ex.: `/api/auth/login`).

### Autenticação
| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/auth/register` | Cria um novo usuário |
| `POST` | `/auth/login` | Autentica e cria sessão (cookie JWT) |
| `POST` | `/auth/google` | Autentica com o ID token do Google |
| `GET` | `/auth/me` | Retorna o usuário autenticado |
| `POST` | `/auth/logout` | Encerra a sessão |

### Localidades
| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/locations/search?keyword=` | Autocomplete de aeroportos e cidades |

### Voos
| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/flights/search?origin=&destination=&departureDate=&adults=` | Busca ofertas de voos com preço em BRL |

### Avaliações
| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/reviews/` | Lista avaliações públicas |
| `GET` | `/reviews/me` | Lista avaliações do usuário autenticado |
| `POST` | `/reviews/` | Cria uma avaliação (autenticado) |
| `PUT` | `/reviews/:id` | Atualiza avaliação própria |
| `DELETE` | `/reviews/:id` | Exclui avaliação própria |

### Histórico de pesquisas
| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/history/` | Lista as pesquisas recentes do usuário autenticado |
| `POST` | `/history/` | Salva uma pesquisa de voo (autenticado) |

## Como rodar

### Pré-requisitos

- Node.js 22+
- Docker e Docker Compose (para o modo com containers)
- Chave de API da [Duffel](https://duffel.com) (ambiente de teste)
- Client ID OAuth do [Google Cloud](https://console.cloud.google.com/apis/credentials) (opcional, para o login com Google)

### Variáveis de ambiente

Copie `.env.example` para `.env` (na raiz do projeto) e preencha os valores:

```
DATABASE_URL=postgresql://user:password@localhost:5433/travel_website
DUFFEL_API_KEY=sua_chave_duffel
JWT_SECRET=seu_segredo_jwt
GOOGLE_CLIENT_ID=seu_client_id.apps.googleusercontent.com
PORT=3000
TRUST_PROXY=0
VITE_GOOGLE_CLIENT_ID=seu_client_id.apps.googleusercontent.com
POSTGRES_USER=user
POSTGRES_PASSWORD=password
POSTGRES_DB=travel_website
```

- `DATABASE_URL` é usada só no modo de desenvolvimento e aponta para o PostgreSQL do Docker Compose, exposto em `localhost:5433`. Use os mesmos valores de `POSTGRES_*`, escritos por extenso. No Docker Compose, o backend monta a própria URL com o host `db`.
- `TRUST_PROXY` é o número de proxies na frente da API, usado pelo rate limit para identificar o IP real: `0` no desenvolvimento. O Docker Compose já define `1` (nginx).

### Com Docker Compose

```bash
docker compose up --build
```

- Aplicação: http://localhost:5173
- Swagger UI: http://localhost:5173/api/docs/

Só o frontend (nginx) fica exposto. O backend é acessado pelo proxy `/api`, sem porta publicada, e o PostgreSQL fica disponível apenas localmente em `127.0.0.1:5433`.

### Modo de desenvolvimento

**Banco de dados** (PostgreSQL do Docker Compose, na raiz do projeto)

```bash
docker compose up -d db
```

**Backend**

```bash
cd backend
npm install
npx prisma migrate dev
npm run dev
```

> O `npm run dev` lê o `.env` da raiz, mas os comandos do `prisma` leem o `.env` da pasta atual (`backend/`). Para rodar as migrations, exporte `DATABASE_URL` no terminal ou crie um `backend/.env` com ela.

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

Acesse http://localhost:5173. O Vite repassa as chamadas `/api/*` para o backend em `localhost:3000`.

## Estrutura do projeto

```
├── backend/              # API Express + Prisma
│   ├── prisma/           # Schema e migrations
│   └── src/
│       ├── controllers/  # Handlers das rotas
│       ├── docs/         # Especificação OpenAPI (Swagger)
│       ├── middlewares/  # Auth, validação e rate limit
│       ├── providers/    # Integrações com APIs externas
│       ├── routes/       # Definição de rotas
│       ├── schemas/      # Validação com Zod
│       └── services/     # Lógica de negócio
├── frontend/             # SPA React + Vite
│   └── src/
│       ├── components/   # Componentes de UI
│       ├── contexts/     # Estado global
│       ├── pages/        # Páginas da aplicação
│       ├── schemas/      # Validação com Zod
│       └── services/     # Cliente HTTP
├── docs/screenshots/     # Prints usados no README
├── docker-compose.yml
└── .env.example
```

## Observações

O projeto começou integrando a **API do Amadeus**, mas ela deixou de oferecer suporte durante o desenvolvimento. A integração foi migrada para a **Duffel API**, mantendo a camada de serviços do backend com o mesmo contrato de dados.

## Roadmap

- [ ] Adicionar testes automatizados (backend e frontend)
- [ ] Configurar CI/CD com GitHub Actions
- [ ] Deploy do projeto em ambiente público
- [ ] Suporte a voos de ida e volta

## Licença

Distribuído sob a licença [MIT](LICENSE).