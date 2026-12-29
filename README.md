# DevRadar — Frontend

Interface web do **DevRadar**, uma aplicação para descobrir desenvolvedores por tecnologias e proximidade geográfica. O projeto oferece autenticação com GitHub, cadastro e edição de perfis técnicos e visualização de desenvolvedores em um mapa interativo.

> Este repositório contém a aplicação web. A API principal é mantida separadamente e pode ser configurada pela variável `NEXT_PUBLIC_BACKEND_URL`.

## Índice

- [Português](#português)
  - [Visão geral](#visão-geral)
  - [Funcionalidades](#funcionalidades)
  - [Tecnologias](#tecnologias)
  - [Arquitetura e estrutura](#arquitetura-e-estrutura)
  - [Rotas da aplicação](#rotas-da-aplicação)
  - [Configuração do ambiente](#configuração-do-ambiente)
  - [Instalação e execução](#instalação-e-execução)
  - [Integração com o backend](#integração-com-o-backend)
  - [Localização e mapa](#localização-e-mapa)
  - [Rotas de API internas](#rotas-de-api-internas)
  - [Limitações conhecidas](#limitações-conhecidas)
- [English](#english)
  - [Overview](#overview)
  - [Features](#features)
  - [Technology stack](#technology-stack)
  - [Setup](#setup)
  - [Backend integration](#backend-integration)
  - [Location and map](#location-and-map)
  - [Known limitations](#known-limitations)

---

# Português

## Visão geral

O **DevRadar** tem como objetivo aproximar desenvolvedores que trabalham com tecnologias em comum. O usuário informa as tecnologias de interesse e sua localização; a aplicação apresenta desenvolvedores próximos e permite visualizar sua posição em um mapa e acessar seus perfis no GitHub.

A interface atual é construída com **Next.js 15, React 19 e TypeScript**, utilizando o App Router. O login é realizado por OAuth com GitHub por meio do NextAuth.

## Funcionalidades

- Autenticação com conta GitHub.
- Proteção das páginas de cadastro e perfil para usuários autenticados.
- Cadastro de perfil de desenvolvedor com tecnologias e coordenadas geográficas.
- Edição das tecnologias e localização do perfil.
- Busca de desenvolvedores próximos com configuração de raio.
- Filtro por tecnologias na interface.
- Mapa interativo com marcador do usuário, marcadores dos desenvolvedores e círculo de raio de busca.
- Exibição de nome, biografia, distância e link para o GitHub nos marcadores.
- Detecção de localização por GPS ou por IP como alternativa.
- Indicador de disponibilidade da API e mensagens de erro na interface.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Next.js 15 | Framework web e App Router |
| React 19 | Biblioteca de interface |
| TypeScript 5 | Tipagem estática |
| NextAuth | Autenticação OAuth com GitHub |
| Axios | Comunicação com a API backend |
| Leaflet | Biblioteca de mapas |
| Tailwind CSS | Estilização |
| shadcn/ui e Radix UI | Componentes de interface |
| Lucide React | Ícones |
| React Hook Form / Zod | Dependências para formulários e validação |
| next-themes | Suporte a tema |
| Sonner | Infraestrutura de notificações |

## Arquitetura e estrutura

O projeto utiliza Next.js App Router. As páginas ficam no diretório `app/`, componentes reutilizáveis em `components/` e integração com serviços em `lib/`.

Estrutura principal:

```text
app/
├── api/
│   ├── auth/[...nextauth]/
│   ├── developers/
│   │   ├── route.ts
│   │   └── [id]/route.ts
│   └── location/
├── debug/
├── login/
├── profile/
├── register/
├── search/
├── layout.tsx
├── page.tsx
└── providers.tsx

components/
├── ui/
├── developer-map.tsx
├── nav-links.tsx
├── auth-status.tsx
└── user-menu.tsx

lib/
├── api.ts
└── utils.ts

auth.ts
middleware.ts
types/
└── next-auth.d.ts
```

### Responsabilidades principais

- `app/`: páginas, layouts e Route Handlers do Next.js.
- `app/api/auth/`: integração das rotas do NextAuth.
- `app/api/developers/`: endpoints auxiliares de desenvolvedores implementados no próprio Next.js.
- `app/api/location/`: endpoint de localização aproximada por IP.
- `components/developer-map.tsx`: renderização do mapa Leaflet e dos marcadores.
- `lib/api.ts`: cliente Axios, tipos compartilhados, chamadas para o backend e cálculo de distância.
- `auth.ts`: configuração do provedor GitHub e callbacks de sessão.
- `middleware.ts`: proteção de rotas que exigem autenticação.

## Rotas da aplicação

| Rota | Acesso | Descrição |
| --- | --- | --- |
| `/` | Público | Página inicial |
| `/login` | Público | Entrada com GitHub |
| `/search` | Público | Busca e mapa de desenvolvedores |
| `/register` | Autenticado | Cadastro do perfil técnico |
| `/profile` | Autenticado | Visualização e atualização do perfil |
| `/debug` | Desenvolvimento | Página de diagnóstico |

O middleware protege `/register` e `/profile`. Usuários sem sessão são redirecionados para `/login`.

## Configuração do ambiente

Crie um arquivo `.env.local` na raiz do projeto:

```dotenv
# URL base da API DevRadar
NEXT_PUBLIC_BACKEND_URL=http://localhost:8080

# OAuth App do GitHub
GITHUB_CLIENT_ID=seu_github_client_id
GITHUB_CLIENT_SECRET=seu_github_client_secret

# Segredo utilizado pelo NextAuth
NEXTAUTH_SECRET=gere_um_segredo_forte
NEXTAUTH_URL=http://localhost:3000
```

### Configurar OAuth no GitHub

1. Acesse as configurações de desenvolvedor do GitHub e crie um OAuth App.
2. Configure a URL inicial da aplicação para `http://localhost:3000`.
3. Configure a callback URL para `http://localhost:3000/api/auth/callback/github`.
4. Copie o Client ID e o Client Secret para `.env.local`.

Gere um segredo seguro para a sessão, por exemplo:

```bash
openssl rand -base64 32
```

Não versione `.env.local`, Client Secrets ou outros valores sensíveis.

## Instalação e execução

### Pré-requisitos

- Node.js compatível com Next.js 15.
- pnpm (o repositório inclui `pnpm-lock.yaml`).
- A API DevRadar em execução para utilizar busca, cadastro e atualização persistentes.

Instale as dependências:

```bash
pnpm install
```

Inicie o ambiente de desenvolvimento:

```bash
pnpm dev
```

A aplicação ficará disponível em:

```text
http://localhost:3000
```

### Build de produção

```bash
pnpm build
pnpm start
```

O script de lint também está declarado:

```bash
pnpm lint
```

## Integração com o backend

O cliente HTTP está implementado em `lib/api.ts`. A URL base é definida por `NEXT_PUBLIC_BACKEND_URL`, com fallback para `http://localhost:8080`.

A interface utiliza estes endpoints do backend:

| Método | Endpoint | Operação |
| --- | --- | --- |
| `GET` | `/devs/search/location` | Busca desenvolvedores por coordenadas e distância |
| `POST` | `/devs` | Cadastro de desenvolvedor |
| `PUT` | `/devs/{id}` | Atualização do perfil |
| `GET` | `/devs/username/{username}` | Consulta por usuário GitHub |
| `GET` | `/devs/id/{id}` | Consulta por ID |
| `GET` | `/actuator/health` | Verificação de saúde da API |

### Busca por localização

A busca utiliza os parâmetros:

| Parâmetro | Descrição |
| --- | --- |
| `lat` | Latitude de referência |
| `lon` | Longitude de referência |
| `distance` | Raio de busca, em quilômetros |
| `techs` | Parâmetro opcional previsto pelo cliente HTTP |

Exemplo:

```http
GET /devs/search/location?lat=-23.55&lon=-46.63&distance=10
```

A tela também calcula a distância entre o usuário e os resultados e ordena os desenvolvedores por proximidade.

### Cadastro e atualização

O cadastro envia um objeto JSON com:

```json
{
  "githubUsername": "octocat",
  "techs": ["TypeScript", "React", "Node.js"],
  "latitude": -23.55,
  "longitude": -46.63
}
```

O perfil é associado à conta autenticada do GitHub e inclui tecnologias e coordenadas. A atualização envia a mesma estrutura para `PUT /devs/{id}`.

## Localização e mapa

A aplicação tenta obter as coordenadas por meio da Geolocation API do navegador. Quando o GPS não está disponível ou a permissão não é concedida, algumas telas recorrem à localização aproximada por IP.

A interface de busca utiliza:

- Leaflet para o mapa.
- OpenStreetMap para as imagens de mapa.
- Um marcador para a localização do usuário.
- Marcadores para os desenvolvedores encontrados.
- Um círculo para representar o raio de busca configurado.

A localização por IP é aproximada e não deve ser considerada equivalente à localização GPS.

## Rotas de API internas

Além de consumir o backend, a aplicação possui Route Handlers Next.js:

| Método | Rota | Comportamento |
| --- | --- | --- |
| `GET` / `POST` | `/api/auth/[...nextauth]` | Fluxo de autenticação NextAuth |
| `GET` / `POST` | `/api/developers` | Consulta e criação usando dados mockados em memória |
| `GET` / `PUT` / `DELETE` | `/api/developers/{id}` | Consulta, atualização e exclusão simuladas em memória |
| `GET` | `/api/location` | Consulta aproximada de localização usando IP |

**Atenção:** as rotas internas `/api/developers` utilizam uma lista fixa de desenvolvedores mockados e não representam persistência real. O fluxo principal de integração com a API externa utiliza os métodos de `lib/api.ts`.

## Limitações conhecidas

- Os Route Handlers internos de `/api/developers` utilizam dados mockados; as operações de atualização e exclusão não persistem alterações.
- A tela de busca chama o backend por localização, mas a chamada atual envia `techs: ""`; o filtro por tecnologia exibido na interface não é aplicado na chamada remota nesse fluxo.
- O cadastro e a atualização dependem do backend e de uma sessão GitHub válida.
- A configuração de OAuth exige credenciais e callback URL corretamente cadastradas.
- A localização por IP depende de um serviço externo e é menos precisa que GPS.
- O mapa depende do carregamento de Leaflet e dos tiles do OpenStreetMap.
- O arquivo `next.config.mjs` desativa a verificação de erros TypeScript e ESLint durante o build. Recomenda-se reativar essas verificações em uma etapa de qualidade contínua.
- Algumas dependências estão declaradas com a tag `latest`; para builds mais previsíveis, recomenda-se fixar versões.

---

# English

## Overview

**DevRadar Frontend** is the web interface for discovering developers by technology stack and geographic proximity. Users can authenticate with GitHub, register or update their technical profiles, search for nearby developers, and view results on an interactive map.

The current application uses **Next.js 15, React 19, and TypeScript**, with the App Router. GitHub OAuth is implemented through NextAuth.

## Features

- GitHub OAuth authentication.
- Protected registration and profile pages.
- Developer profile registration with technologies and geographic coordinates.
- Profile updates.
- Nearby developer search with a configurable radius.
- Technology filtering in the interface.
- Interactive Leaflet map with user and developer markers.
- Distance display and links to GitHub profiles.
- Browser geolocation with IP-based location fallback.
- API availability checks and error notifications.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Next.js 15 | Web framework and App Router |
| React 19 | UI library |
| TypeScript 5 | Static typing |
| NextAuth | GitHub OAuth |
| Axios | Backend HTTP client |
| Leaflet | Interactive maps |
| Tailwind CSS | Styling |
| shadcn/ui and Radix UI | UI components |
| Lucide React | Icons |
| React Hook Form / Zod | Form and validation dependencies |
| next-themes | Theme support |
| Sonner | Notification infrastructure |

## Setup

### Requirements

- Node.js compatible with Next.js 15.
- pnpm.
- DevRadar backend running for persistent search, registration, and profile updates.

Clone and install:

```bash
git clone https://github.com/Jyagami99/Devradar-frontend.git
cd Devradar-frontend
pnpm install
```

Create a `.env.local` file:

```dotenv
NEXT_PUBLIC_BACKEND_URL=http://localhost:8080
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
NEXTAUTH_SECRET=generate_a_strong_secret
NEXTAUTH_URL=http://localhost:3000
```

Create a GitHub OAuth App and set the callback URL to:

```text
http://localhost:3000/api/auth/callback/github
```

Generate a session secret:

```bash
openssl rand -base64 32
```

Install and run:

```bash
pnpm dev
```

The application is available at `http://localhost:3000`.

### Production build

```bash
pnpm build
pnpm start
```

## Backend integration

The Axios client in `lib/api.ts` reads `NEXT_PUBLIC_BACKEND_URL` and defaults to `http://localhost:8080`.

The frontend integrates with these backend endpoints:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/devs/search/location` | Search developers by coordinates and radius |
| `POST` | `/devs` | Register a developer |
| `PUT` | `/devs/{id}` | Update a developer profile |
| `GET` | `/devs/username/{username}` | Retrieve by GitHub username |
| `GET` | `/devs/id/{id}` | Retrieve by ID |
| `GET` | `/actuator/health` | Backend health check |

Location search uses latitude, longitude, and distance in kilometers. Registration and profile updates send the GitHub username, technology list, and coordinates as JSON.

## Location and map

The application requests the browser's Geolocation API. Some flows use IP-based geolocation as a fallback when GPS is unavailable or permission is denied.

Leaflet renders the map using OpenStreetMap tiles, including a marker for the current user, markers for developer results, and a circle representing the selected search radius.

IP-based location is approximate and should not be treated as GPS-level accuracy.

## Known limitations

- Internal `/api/developers` handlers use in-memory mock data; changes are not persisted.
- The search page currently calls the backend with an empty `techs` parameter value, so the remote request does not apply the selected technology filter in that flow.
- Registration and profile updates require a working backend and a valid GitHub session.
- GitHub OAuth credentials and callback configuration are required.
- IP-based location depends on an external service and is less accurate than GPS.
- Map rendering depends on Leaflet and OpenStreetMap tile availability.
- `next.config.mjs` disables TypeScript and ESLint checks during builds; re-enable them as part of a quality pipeline.
- Some dependencies use the `latest` tag; pin versions for reproducible builds.

---

## Projeto relacionado / Related project

- [DevRadar API](https://github.com/Jyagami99/Devradar-API)
