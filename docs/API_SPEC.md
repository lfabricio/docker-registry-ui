# API Specification

## Base URL
- **Development**: `http://localhost:8000/api/v1`
- **Production**: `https://your-domain.com/api/v1`

## Authentication
Todas as rotas protegidas requerem um token JWT no header:
```
Authorization: Bearer <jwt_token>
```

## Endpoints

### Authentication

#### POST /auth/login
Autentica um usuário e retorna tokens JWT.

**Request:**
```json
{
  "username": "string",
  "password": "string"
}
```

**Response:**
```json
{
  "access_token": "string",
  "refresh_token": "string",
  "token_type": "bearer",
  "expires_in": 3600,
  "user": {
    "id": "string",
    "username": "string",
    "email": "string",
    "role": "admin|user|viewer"
  }
}
```

#### POST /auth/refresh
Renova o access token usando o refresh token.

**Request:**
```json
{
  "refresh_token": "string"
}
```

#### POST /auth/logout
Invalida os tokens do usuário.

### Repositories

#### GET /repositories/
Lista todos os repositórios disponíveis.

**Query Parameters:**
- `page` (int): Página (default: 1)
- `size` (int): Itens por página (default: 20, max: 100)
- `search` (string): Busca por nome
- `sort` (string): Campo para ordenação (name, created, updated)
- `order` (string): Direção (asc, desc)

**Response:**
```json
{
  "items": [
    {
      "name": "string",
      "description": "string",
      "tag_count": 0,
      "size": 0,
      "last_updated": "2024-01-01T00:00:00Z",
      "pull_count": 0,
      "is_public": true
    }
  ],
  "total": 0,
  "page": 1,
  "size": 20,
  "pages": 1
}
```

#### GET /repositories/{name}
Obtém detalhes de um repositório específico.

**Response:**
```json
{
  "name": "string",
  "description": "string",
  "tag_count": 0,
  "size": 0,
  "created_at": "2024-01-01T00:00:00Z",
  "last_updated": "2024-01-01T00:00:00Z",
  "pull_count": 0,
  "is_public": true,
  "tags": [
    {
      "name": "string",
      "digest": "string",
      "size": 0,
      "created_at": "2024-01-01T00:00:00Z",
      "architecture": "amd64",
      "os": "linux"
    }
  ]
}
```

#### DELETE /repositories/{name}
Remove um repositório completo.

**Response:**
```json
{
  "message": "Repository deleted successfully",
  "deleted_tags": 5
}
```

### Tags

#### GET /repositories/{name}/tags/
Lista todas as tags de um repositório.

**Query Parameters:**
- `page`, `size`, `sort`, `order` (mesmo que repositories)

**Response:**
```json
{
  "items": [
    {
      "name": "string",
      "digest": "string",
      "size": 0,
      "created_at": "2024-01-01T00:00:00Z",
      "architecture": "amd64",
      "os": "linux",
      "layers": [
        {
          "digest": "string",
          "size": 0,
          "media_type": "string"
        }
      ]
    }
  ],
  "total": 0,
  "page": 1,
  "size": 20,
  "pages": 1
}
```

#### GET /repositories/{name}/tags/{tag}
Obtém detalhes específicos de uma tag.

**Response:**
```json
{
  "name": "string",
  "digest": "string",
  "size": 0,
  "created_at": "2024-01-01T00:00:00Z",
  "architecture": "amd64",
  "os": "linux",
  "config": {
    "digest": "string",
    "size": 0,
    "media_type": "string"
  },
  "layers": [
    {
      "digest": "string",
      "size": 0,
      "media_type": "string",
      "urls": []
    }
  ],
  "history": [
    {
      "created": "2024-01-01T00:00:00Z",
      "created_by": "string",
      "comment": "string"
    }
  ]
}
```

#### DELETE /repositories/{name}/tags/{tag}
Remove uma tag específica.

**Response:**
```json
{
  "message": "Tag deleted successfully",
  "digest": "string"
}
```

### Manifests

#### GET /repositories/{name}/manifests/{tag}
Obtém o manifest de uma tag.

**Response:**
```json
{
  "schema_version": 2,
  "media_type": "application/vnd.docker.distribution.manifest.v2+json",
  "config": {
    "media_type": "string",
    "size": 0,
    "digest": "string"
  },
  "layers": [
    {
      "media_type": "string",
      "size": 0,
      "digest": "string"
    }
  ]
}
```

### Statistics

#### GET /stats/overview
Obtém estatísticas gerais do registry.

**Response:**
```json
{
  "total_repositories": 0,
  "total_tags": 0,
  "total_size": 0,
  "total_pulls": 0,
  "storage_usage": {
    "used": 0,
    "available": 0,
    "percentage": 0
  },
  "activity": {
    "pulls_today": 0,
    "pushes_today": 0,
    "active_users": 0
  }
}
```

#### GET /stats/repositories
Top repositórios por pulls, tamanho, etc.

**Query Parameters:**
- `metric` (string): pulls, size, tags (default: pulls)
- `limit` (int): Número de repositórios (default: 10, max: 50)
- `period` (string): 1d, 7d, 30d, all (default: 7d)

**Response:**
```json
{
  "metric": "pulls",
  "period": "7d",
  "items": [
    {
      "name": "string",
      "value": 0,
      "percentage": 0
    }
  ]
}
```

#### GET /stats/activity
Atividade ao longo do tempo.

**Query Parameters:**
- `period` (string): 24h, 7d, 30d (default: 7d)
- `interval` (string): hour, day (default: day)

**Response:**
```json
{
  "period": "7d",
  "interval": "day",
  "data": [
    {
      "timestamp": "2024-01-01T00:00:00Z",
      "pulls": 0,
      "pushes": 0,
      "unique_users": 0
    }
  ]
}
```

### Users (Admin only)

#### GET /users/
Lista usuários do sistema.

#### POST /users/
Cria um novo usuário.

**Request:**
```json
{
  "username": "string",
  "email": "string",
  "password": "string",
  "role": "admin|user|viewer",
  "is_active": true
}
```

#### PUT /users/{user_id}
Atualiza um usuário.

#### DELETE /users/{user_id}
Remove um usuário.

### Health & Info

#### GET /health
Health check da aplicação.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2024-01-01T00:00:00Z",
  "services": {
    "registry": "healthy",
    "database": "healthy",
    "redis": "healthy"
  }
}
```

#### GET /info
Informações da aplicação.

**Response:**
```json
{
  "name": "Docker Registry UI",
  "version": "1.0.0",
  "registry": {
    "url": "https://registry.example.com",
    "version": "2.8.1",
    "features": ["delete", "catalog"]
  }
}
```

## Error Responses

Todos os erros seguem o formato padrão:

```json
{
  "error": {
    "code": "string",
    "message": "string",
    "details": {},
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### HTTP Status Codes
- `400` - Bad Request (dados inválidos)
- `401` - Unauthorized (não autenticado)
- `403` - Forbidden (sem permissão)
- `404` - Not Found (recurso não encontrado)
- `422` - Unprocessable Entity (erro de validação)
- `429` - Too Many Requests (rate limit)
- `500` - Internal Server Error (erro interno)
- `503` - Service Unavailable (registry indisponível)

## Rate Limiting

- **Authenticated users**: 1000 requests/hour
- **Admin users**: 5000 requests/hour
- **Public endpoints**: 100 requests/hour per IP

Headers de rate limit são incluídos nas responses:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```