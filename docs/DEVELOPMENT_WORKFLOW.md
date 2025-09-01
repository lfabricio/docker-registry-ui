# Development Workflow

## 🔄 Fluxo de Desenvolvimento

### Branch Strategy
Utilizamos **Git Flow** simplificado:

- `main` - Branch de produção (sempre estável)
- `develop` - Branch de desenvolvimento (features integradas)
- `feature/nome-da-feature` - Branches de funcionalidades
- `hotfix/nome-do-fix` - Correções urgentes
- `release/vX.X.X` - Preparação de releases

### Convenções de Commit
Seguimos **Conventional Commits**:

```
type(scope): description

[optional body]

[optional footer]
```

**Tipos:**
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Documentação
- `style`: Formatação/estilo
- `refactor`: Refatoração
- `test`: Testes
- `chore`: Tarefas de manutenção

**Exemplos:**
```bash
feat(api): add repository listing endpoint
fix(auth): resolve JWT token expiration issue
docs(readme): update installation instructions
```

## 🛠️ Ambiente de Desenvolvimento

### Setup Inicial
```bash
# 1. Clone do repositório
git clone https://github.com/lfabricio/docker-registry-ui.git
cd docker-registry-ui

# 2. Setup com Docker Compose
docker-compose up -d

# 3. Ou setup manual
# Backend
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload

# Frontend
cd frontend
npm install
npm run dev
```

### Docker Compose Services
```yaml
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - REGISTRY_URL=http://registry:5000
    depends_on:
      - redis
      - registry

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://localhost:8000

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  registry:
    image: registry:2
    ports:
      - "5000:5000"
```

## 🧪 Testes e Qualidade

### Backend Testing
```bash
# Testes unitários
pytest tests/unit/

# Testes de integração
pytest tests/integration/

# Coverage
pytest --cov=app --cov-report=html

# Linting
flake8 app/
black app/
isort app/
mypy app/
```

### Frontend Testing
```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Linting
npm run lint
npm run type-check

# Build test
npm run build
```

### Pre-commit Hooks
`.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.1.0
    hooks:
      - id: black
        language_version: python3.11

  - repo: https://github.com/pycqa/isort
    rev: 5.12.0
    hooks:
      - id: isort

  - repo: https://github.com/pycqa/flake8
    rev: 6.0.0
    hooks:
      - id: flake8

  - repo: https://github.com/pre-commit/mirrors-prettier
    rev: v3.0.0-alpha.6
    hooks:
      - id: prettier
        files: \.(js|jsx|ts|tsx|json|css|md)$
```

## 📋 Pull Request Process

### 1. Criação da Branch
```bash
# Atualizar develop
git checkout develop
git pull origin develop

# Criar feature branch
git checkout -b feature/user-authentication

# Fazer commits seguindo convenções
git add .
git commit -m "feat(auth): add JWT authentication endpoints"
```

### 2. Checklist antes do PR
- [ ] Testes passando localmente
- [ ] Linting sem erros
- [ ] Documentação atualizada
- [ ] CHANGELOG.md atualizado
- [ ] Branch atualizada com develop

### 3. Template do Pull Request
```markdown
## 📋 Descrição
Brief description of changes

## 🔗 Issue/Task
Closes #123

## 🧪 Tipo de mudança
- [ ] Bug fix (mudança que corrige um problema)
- [ ] Nova feature (mudança que adiciona funcionalidade)
- [ ] Breaking change (fix ou feature que quebra funcionalidade existente)
- [ ] Documentação

## ✅ Checklist
- [ ] Código segue padrões do projeto
- [ ] Self-review do código realizado
- [ ] Comentários em código complexo
- [ ] Documentação atualizada
- [ ] Testes adicionados/atualizados
- [ ] Testes passando

## 🧪 Como testar
1. Execute `docker-compose up -d`
2. Acesse http://localhost:3000
3. Faça login com user/password
4. Verifique se a funcionalidade X funciona

## 📱 Screenshots (se aplicável)
```

### 4. Review Process
1. **Automated checks** - CI/CD pipeline
2. **Code review** - Pelo menos 1 aprovação
3. **Manual testing** - Se necessário
4. **Merge** - Squash and merge para develop

## 🚀 Release Process

### 1. Preparation
```bash
# Criar release branch
git checkout develop
git pull origin develop
git checkout -b release/v1.0.0

# Atualizar versões
# - package.json (frontend)
# - pyproject.toml (backend)
# - CHANGELOG.md
```

### 2. Release Checklist
- [ ] Versões atualizadas
- [ ] CHANGELOG.md completo
- [ ] Testes passando
- [ ] Build de produção testado
- [ ] Documentação atualizada
- [ ] Migration scripts (se aplicável)

### 3. Deploy to Production
```bash
# Merge para main
git checkout main
git merge release/v1.0.0

# Tag da versão
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin main --tags

# Deploy automático via GitHub Actions
```

## 🔧 Troubleshooting

### Problemas Comuns

#### Backend não conecta no Registry
```bash
# Verificar conectividade
curl http://localhost:5000/v2/_catalog

# Logs do container
docker-compose logs backend
```

#### Frontend não conecta no Backend
```bash
# Verificar variáveis de ambiente
cat frontend/.env.local

# Verificar API
curl http://localhost:8000/api/v1/health
```

#### Redis connection error
```bash
# Verificar Redis
docker-compose logs redis
redis-cli ping
```

### Debug Mode
```bash
# Backend com debug
PYTHONDONTWRITEBYTECODE=1 LOG_LEVEL=DEBUG uvicorn app.main:app --reload

# Frontend com debug
DEBUG=* npm run dev
```

## 📊 Monitoring & Logs

### Desenvolvimento
```bash
# Backend logs
docker-compose logs -f backend

# Frontend logs
docker-compose logs -f frontend

# Todos os logs
docker-compose logs -f
```

### Estrutura de Logs
```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "level": "INFO",
  "service": "backend",
  "message": "Repository created",
  "metadata": {
    "user_id": "123",
    "repository": "app/web",
    "action": "create"
  }
}
```

## 🔐 Security Guidelines

### Backend Security
- Validar todos os inputs
- Usar parametrized queries
- Rate limiting em endpoints críticos
- Logs de auditoria para operações sensíveis
- Sanitizar logs (sem passwords/tokens)

### Frontend Security
- Sanitizar inputs de usuário
- CSP headers configurados
- Secure cookies para tokens
- XSS protection
- Input validation com Zod

### Secrets Management
```bash
# Nunca committar secrets
echo "*.env" >> .gitignore

# Usar variáveis de ambiente
export REGISTRY_URL=https://my-registry.com
export JWT_SECRET=your-secret-key
```

## 📈 Performance Guidelines

### Backend
- Usar async/await para I/O
- Cache com TTL apropriado
- Pagination para listas grandes
- Connection pooling
- Query optimization

### Frontend
- Code splitting por rotas
- Lazy loading de componentes
- Image optimization
- Bundle size monitoring
- Performance budgets