# Arquitetura do Sistema

## Visão Geral

O Docker Registry UI é uma aplicação web full-stack que oferece uma interface moderna para gerenciar Docker Registries. A arquitetura segue o padrão de separação frontend/backend para máxima flexibilidade e escalabilidade.

## Componentes Principais

### Backend - FastAPI

#### Estrutura de Diretórios
```
backend/
├── app/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── endpoints/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── auth.py          # Autenticação e autorização
│   │   │   │   ├── repositories.py  # Gestão de repositórios
│   │   │   │   ├── images.py        # Gestão de imagens
│   │   │   │   ├── tags.py          # Gestão de tags
│   │   │   │   ├── manifests.py     # Manifests e layers
│   │   │   │   ├── users.py         # Gestão de usuários
│   │   │   │   └── stats.py         # Métricas e estatísticas
│   │   │   ├── __init__.py
│   │   │   └── api.py
│   │   ├── __init__.py
│   │   └── deps.py                  # Dependencies injection
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py                # Configurações da aplicação
│   │   ├── registry_client.py       # Cliente Docker Registry API
│   │   ├── security.py              # JWT, hashing, etc.
│   │   ├── database.py              # Configuração do banco
│   │   └── cache.py                 # Configuração do Redis
│   ├── models/
│   │   ├── __init__.py
│   │   ├── base.py                  # Base models
│   │   ├── registry.py              # Models relacionados ao registry
│   │   ├── user.py                  # Models de usuário
│   │   └── responses.py             # Response models
│   ├── services/
│   │   ├── __init__.py
│   │   ├── registry_service.py      # Lógica de negócio do registry
│   │   ├── auth_service.py          # Lógica de autenticação
│   │   ├── cache_service.py         # Serviços de cache
│   │   └── stats_service.py         # Serviços de estatísticas
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── helpers.py               # Funções auxiliares
│   │   └── validators.py            # Validadores customizados
│   ├── __init__.py
│   └── main.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_api/
│   ├── test_services/
│   └── test_utils/
├── alembic/                         # Database migrations
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
└── .env.example
```

#### Tecnologias Utilizadas
- **FastAPI 0.104+** - Framework web moderno e rápido
- **Pydantic v2** - Validação de dados e serialização
- **SQLAlchemy 2.0** - ORM para persistência (opcional)
- **Alembic** - Migrations de banco de dados
- **Redis** - Cache em memória
- **httpx** - Cliente HTTP assíncrono
- **JWT** - Autenticação stateless
- **pytest** - Testes automatizados

### Frontend - Next.js

#### Estrutura de Diretórios
```
frontend/
├── public/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── dashboard/
│   │   ├── repositories/
│   │   │   ├── [name]/
│   │   │   │   ├── tags/
│   │   │   │   └── manifests/
│   │   │   └── page.tsx
│   │   ├── users/
│   │   ├── settings/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── ui/                      # shadcn/ui components
│   │   ├── layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── Footer.tsx
│   │   ├── auth/
│   │   ├── repository/
│   │   ├── dashboard/
│   │   └── common/
│   ├── lib/
│   │   ├── api-client.ts            # Cliente HTTP para backend
│   │   ├── auth.ts                  # Autenticação client-side
│   │   ├── utils.ts                 # Utilities gerais
│   │   └── validations.ts           # Schemas de validação
│   ├── hooks/
│   │   ├── use-auth.ts
│   │   ├── use-registry.ts
│   │   └── use-stats.ts
│   ├── types/
│   │   ├── api.ts                   # Tipos da API
│   │   ├── auth.ts
│   │   └── registry.ts
│   └── store/                       # Zustand stores
├── package.json
├── tailwind.config.js
├── next.config.js
├── Dockerfile
└── .env.example
```

#### Tecnologias Utilizadas
- **Next.js 14** - React framework com App Router
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS
- **shadcn/ui** - Component library
- **TanStack Query** - Data fetching e cache
- **Zustand** - State management
- **React Hook Form** - Formulários
- **Zod** - Schema validation
- **Lucide React** - Ícones

## Fluxo de Dados

### Autenticação
1. **Login**: Frontend → FastAPI `/auth/login` → JWT Token
2. **Requests**: Frontend (JWT Header) → FastAPI → Docker Registry API
3. **Refresh**: Automático via interceptors

### Operações Registry
1. **Listar Repos**: Frontend → FastAPI → Registry API → Cache → Frontend
2. **Buscar Tags**: Frontend → FastAPI → Registry API → Cache → Frontend
3. **Delete Tag**: Frontend → FastAPI → Registry API → Cache Invalidation

### Cache Strategy
- **Registry Data**: Redis cache com TTL de 5 minutos
- **User Sessions**: Redis com TTL configurável
- **Stats Data**: Cache com invalidação por eventos

## Integrações Externas

### Docker Registry API v2
- **Catalog**: `GET /v2/_catalog`
- **Tags**: `GET /v2/{name}/tags/list`
- **Manifests**: `GET /v2/{name}/manifests/{tag}`
- **Blobs**: `GET /v2/{name}/blobs/{digest}`
- **Delete**: `DELETE /v2/{name}/manifests/{tag}`

### Banco de Dados (Opcional)
- **Usuários e permissões**
- **Logs de auditoria**
- **Configurações personalizadas**
- **Cache persistente**

## Segurança

### Backend
- **JWT Authentication** com refresh tokens
- **CORS** configurado adequadamente
- **Rate limiting** por IP/usuário
- **Validação** rigorosa de inputs
- **Logs de auditoria** para operações críticas

### Frontend
- **CSP** (Content Security Policy)
- **Sanitização** de inputs
- **Token storage** seguro (httpOnly cookies)
- **Route protection** baseada em roles

## Performance

### Backend
- **Async/await** em todas as operações I/O
- **Connection pooling** para Redis e DB
- **Response caching** com TTL inteligente
- **Pagination** para grandes datasets

### Frontend
- **Code splitting** automático do Next.js
- **Image optimization** para logos e ícones
- **React Query** para cache inteligente
- **Lazy loading** de componentes pesados

## Monitoramento

### Métricas
- **Request/response times**
- **Error rates**
- **Registry operations**
- **User activity**

### Logs
- **Structured logging** com JSON
- **Request tracking** com correlation IDs
- **Error tracking** com stack traces
- **Audit logs** para operações críticas