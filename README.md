<div align="center">

# ✂️ SmartBarber API

**Backend da plataforma SmartBarber: gestão e agendamento para barbearias.**

[![CI/CD](https://github.com/Proj-Smart-Barber/api/actions/workflows/ci-cd.yml/badge.svg?branch=main)](https://github.com/Proj-Smart-Barber/api/actions/workflows/ci-cd.yml)
![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?logo=drizzle&logoColor=black)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

[Funcionalidades](#-funcionalidades) •
[Arquitetura](#-arquitetura) •
[Como executar](#-como-executar) •
[API](#-endpoints) •
[Testes](#-testes) •
[Deploy](#-deploy) •
[Contribuindo](#-contribuindo)

</div>

---

## 📖 Sobre

A SmartBarber API cobre todo o ciclo de uma barbearia: cadastro e autenticação de usuários (donos, barbeiros e clientes), barbearias, equipe e convites, serviços, horários de funcionamento, agendamentos, avaliações, notificações, financeiro e mídia (fotos e vídeos).

O projeto segue **Clean Architecture** com camadas no estilo DDD. As regras de negócio não dependem de framework e são testadas isoladamente, com repositórios em memória.

## ✨ Funcionalidades

| Área | O que faz |
| --- | --- |
| 🔐 **Autenticação** | JWT de acesso + refresh tokens opacos com rotação por família e revogação, verificação de e-mail e recuperação de senha |
| 🏪 **Barbearias** | Cadastro, slug, geolocalização, página pública e descoberta (Explorar) |
| 👥 **Equipe** | Papéis `OWNER` / `BARBERMAN`, convites por e-mail com expiração |
| 💈 **Serviços** | Catálogo com preço, duração e até 6 fotos por serviço (com capa) |
| 📅 **Agenda** | Horários de funcionamento, exceções (folgas, feriados) e detecção de conflitos |
| 🧾 **Agendamentos** | Reservas com snapshot dos serviços e regras de conflito |
| ⭐ **Avaliações** | Avaliações de clientes com mídia anexada |
| 🔔 **Notificações** | Notificações in-app para usuários |
| 💰 **Financeiro** | Painel financeiro do proprietário por barbearia |
| 🖼️ **Mídia** | Upload direto para storage S3/R2 com URL pré-assinada, processamento de imagens (`sharp`) e vídeos (worker com `ffmpeg`), cotas de armazenamento |
| ✉️ **E-mail** | Templates em React Email enviados pelo Resend |

## 🧱 Arquitetura

```mermaid
flowchart LR
    Client([Cliente HTTP]) --> Routes[Rotas Express]
    Routes --> Adapter[adaptRoute]
    Adapter --> Controller[Controllers<br/>validação Zod]
    Controller --> UseCase[Use-cases<br/>Either&lt;Erro, Resposta&gt;]
    UseCase --> Ports{{Repositórios e<br/>serviços: interfaces}}
    Ports --> Drizzle[(Drizzle + PostgreSQL)]
    Ports --> Resend[Resend]
    Ports --> R2[(Storage R2/S3)]
    Ports -.testes.-> InMemory[Repositórios<br/>em memória]
```

```
src/
├── core/                  # Base genérica: Entity, Either, erros, adapter HTTP
├── domain/
│   ├── enterprise/        # Entidades, value objects (Password, Slug, Cpf), mappers
│   └── application/       # Use-cases, interfaces de repositórios e serviços
├── infra/
│   ├── drizzle/           # Schema, migrações, repositórios, seed de demonstração
│   ├── email/             # Templates React Email + ResendEmailService
│   ├── storage/           # R2StorageService
│   ├── env/               # Variáveis de ambiente validadas com Zod
│   └── http/              # Controllers, factories, middlewares, rotas, Swagger
├── app.ts                 # Monta o app Express (também usado na Vercel)
└── server.ts              # Sobe o servidor (app.listen)
test/                      # Repositórios em memória e fakes
scripts/                   # Worker de vídeo, importação de mídia, verificações
```

## 🛠️ Tecnologias

| Categoria | Ferramentas |
| --- | --- |
| Runtime | Node.js 24, TypeScript, Express 5 |
| Banco de dados | PostgreSQL, Drizzle ORM, drizzle-kit, Neon (produção) |
| Validação | Zod |
| Segurança | bcryptjs, jsonwebtoken, SHA-256 para tokens opacos |
| E-mail | React Email, Resend |
| Mídia | AWS SDK (S3/R2), sharp, ffmpeg / ffprobe |
| Documentação | Swagger UI (`/docs`) |
| Qualidade | Vitest, Biome, Husky, lint-staged, commitlint |
| Entrega | tsup, Docker, GitHub Actions, GHCR, Vercel |

## 🚀 Como executar

### Pré-requisitos

- Node.js **24+** e npm
- Docker (para o PostgreSQL local ou para rodar a imagem da API)

### Passo a passo

```bash
# 1. Clonar e instalar dependências
git clone git@github.com:Proj-Smart-Barber/api.git
cd api
npm ci

# 2. Subir o PostgreSQL (usuário/senha: docker, banco: smartbarber)
docker compose up -d

# 3. Criar o .env na raiz (veja abaixo)

# 4. Aplicar o schema no banco
npm run db:push

# 5. Rodar em modo desenvolvimento
npm run dev
```

A API sobe em **http://localhost:3333** e a documentação Swagger fica em **http://localhost:3333/docs** (spec OpenAPI em `/docs-json`).

### Variáveis de ambiente

As variáveis são validadas com Zod na inicialização (`src/infra/env/index.ts`). Se faltar alguma obrigatória, o app não sobe.

| Variável | Obrigatória | Descrição |
| --- | :---: | --- |
| `DATABASE_URL` | ✅ | String de conexão do PostgreSQL |
| `JWT_SECRET` | ✅ | Segredo de assinatura dos access tokens |
| `NODE_ENV` | ✅ | Ambiente; `production` usa o driver Neon |
| `APP_URL` | ✅ | URL pública da API |
| `RESEND_API_KEY` | ✅ | Chave da API do Resend |
| `EMAIL_FROM` | ✅ | Remetente dos e-mails transacionais |
| `PORT` | | Porta HTTP (padrão `3333`) |
| `FRONTEND_URL` | | URL do front-end (links em e-mails) |
| `ACCESS_TOKEN_EXPIRES_IN` | | Validade do access token (padrão `15m`) |
| `REFRESH_TOKEN_EXPIRES_IN` | | Validade do refresh token (padrão `30d`) |
| `VERIFICATION_TOKEN_EXPIRES_IN` | | Validade da verificação de e-mail (padrão `1d`) |
| `PASSWORD_RECOVERY_TOKEN_EXPIRES_IN` | | Validade da recuperação de senha (padrão `1h`) |
| `INVITATION_EXPIRES_IN` | | Validade dos convites (padrão `7d`) |
| `STORAGE_*` | | Storage S3/R2; sem elas a mídia fica desativada |
| `MEDIA_VIDEO_ENABLED` | | Habilita vídeos (padrão `false`) |
| `CRON_SECRET` | | Protege as rotas `/api/internal/*` |
| `SYSTEM_MAINTENANCE_SECRET` | | Habilita `/api/system/*` (mínimo 32 caracteres) |

Exemplo mínimo de `.env`:

```env
DATABASE_URL=postgresql://docker:docker@localhost:5432/smartbarber
JWT_SECRET=troque-por-um-segredo
NODE_ENV=development
APP_URL=http://localhost:3333
RESEND_API_KEY=re_sua_chave
EMAIL_FROM="SmartBarber <noreply@seudominio.com>"
```

> [!CAUTION]
> Nunca versione o `.env` nem valores reais de segredos.

## 📜 Scripts

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Servidor em modo watch (tsx) |
| `npm run build` | Gera `dist/server.js` com tsup |
| `npm start` | Executa o build de produção |
| `npm test` | Suíte completa do Vitest |
| `npm run test:ci` | Suíte unitária offline usada no CI |
| `npm run test:watch` | Vitest em modo watch |
| `npm run lint` / `lint:fix` | Lint com Biome |
| `npm run format` | Formata o código com Biome |
| `npm run db:push` | Aplica o schema no banco |
| `npm run db:generate` / `db:migrate` | Gera e aplica migrações |
| `npm run db:studio` | Abre o Drizzle Studio |
| `npm run db:seed:demo:dry-run` | Simula o seed de demonstração (sem gravar) |
| `npm run db:seed:demo:apply` | Grava os dados de demonstração |
| `npm run db:seed:demo:rollback` | Remove os dados de demonstração |
| `npm run media:video:worker` | Worker de processamento de vídeos |

## 🌐 Endpoints

Todas as rotas ficam sob o prefixo `/api`. A referência completa, com payloads e respostas, está no Swagger em `/docs`.

| Recurso | Rota base |
| --- | --- |
| Usuários (alias `/staffs`) | `/api/users` |
| Barbearias | `/api/barbershops` |
| Agenda e convites da barbearia | `/api/barbershops/:shopId` |
| Financeiro | `/api/barbershops/:shopId/finance` |
| Barbeiros | `/api/barbers` |
| Agendamentos | `/api/bookings` |
| Convites | `/api/invitations` |
| Avaliações | `/api/reviews` |
| Notificações | `/api/notifications` |
| Mídia | `/api/media` |
| Geocodificação | `/api/geocoding` |
| Tentativas de operação | `/api/operation-attempts` |
| Rotinas internas (cron) | `/api/internal` |

Fluxo de autenticação:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as API
    C->>A: POST login (e-mail + senha)
    A-->>C: access token (JWT, 15m) + refresh token (30d)
    C->>A: Requisição com Authorization: Bearer <JWT>
    A-->>C: 200 OK
    Note over C,A: Quando o access token expira
    C->>A: Renovar sessão com o refresh token
    A-->>C: Novo par de tokens (o refresh anterior é rotacionado)
```

## 🧪 Testes

```bash
npm run test:ci                          # suíte unitária (sem banco), a mesma do CI
npm test                                 # suíte completa
npx vitest run caminho/do/arquivo.spec.ts  # um arquivo específico
npx vitest run -t "nome do teste"        # filtrar pelo nome
```

- Os use-cases têm specs ao lado do código e usam repositórios em memória (`test/repositories/`) e fakes (`test/fakes/`).
- Os testes de integração (`*.integration.spec.ts`, `*.e2e.spec.ts`) precisam de um PostgreSQL isolado na porta `55432`.

## 📦 Deploy

### Docker

```bash
# Construir localmente
docker build -t smartbarber-api .

# Ou baixar a imagem publicada pelo pipeline
docker pull ghcr.io/proj-smart-barber/api:latest

# Executar
docker run -p 3333:3333 --env-file .env ghcr.io/proj-smart-barber/api:latest
```

### Vercel

O `vercel.json` publica `src/app.ts` como função serverless e agenda as rotinas diárias de atualização de localizações e envio de convites. Em produção, o banco é acessado pelo driver serverless do Neon.

### CI/CD

O pipeline fica em [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml).

```mermaid
flowchart LR
    PR[Pull Request / push na main] --> CI
    subgraph CI [CI]
        A[npm ci] --> B[npm run test:ci] --> C[npm run build] --> D[Artefato dist/]
    end
    CI -->|somente push na main| CD
    subgraph CD [Entrega]
        E[Build da imagem Docker] --> F[Publica no GHCR<br/>latest · v1.0.N · sha-xxxx]
    end
```

- **CI:** roda em Pull Requests para a `main` e em pushes na `main` (também pode ser disparado manualmente).
- **CD:** após o CI passar em um push na `main`, a imagem é publicada no GitHub Container Registry. A implantação é feita com `docker pull` / `docker run`.

## 🤝 Contribuindo

1. Crie uma branch a partir da `main` com nome convencional: `feat/...`, `fix/...`, `chore/...`, `refactor/...`, `ci/...`.
2. Siga os padrões do projeto: entidades com `static create`, use-cases com `execute()` retornando `Either`, repositórios com interface + implementação Drizzle + versão em memória.
3. Escreva commits no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/), validados pelo commitlint. O Husky roda o Biome nos arquivos alterados antes de cada commit.
4. Abra um Pull Request para a `main`. Ele só entra depois que o pipeline passar.

O guia técnico completo de arquitetura e convenções está em [`AGENTS.md`](AGENTS.md).

## 📚 Documentação adicional

| Documento | Assunto |
| --- | --- |
| [`docs/EXPLORAR_UPLOADS_VIDEOS.md`](docs/EXPLORAR_UPLOADS_VIDEOS.md) | Explorar, uploads e vídeos |
| [`docs/RESERVAS_CONTRATO_E_PUBLICACAO.md`](docs/RESERVAS_CONTRATO_E_PUBLICACAO.md) | Contrato de reservas |
| [`docs/GOOGLE_MAPS_PRODUCAO.md`](docs/GOOGLE_MAPS_PRODUCAO.md) | Geocodificação em produção |
| [`docs/CONFIGURACAO_LINKS_EMAIL.md`](docs/CONFIGURACAO_LINKS_EMAIL.md) | Links nos e-mails |
| [`docs/financeiro-proprietario.md`](docs/financeiro-proprietario.md) | Financeiro do proprietário |
| [`docs/RECONSTRUCAO_BANCOS_DEMO.md`](docs/RECONSTRUCAO_BANCOS_DEMO.md) | Bancos de demonstração |

---

<div align="center">

Feito com 💈 pela equipe **Proj-Smart-Barber**

</div>
