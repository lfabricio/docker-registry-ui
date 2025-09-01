# Docker Registry UI

Uma interface web moderna para gerenciar Docker Registry, construída com FastAPI + Next.js.

## 🏗️ Arquitetura

### Backend - FastAPI
- **API REST** para comunicação com Docker Registry
- **Validação automática** com Pydantic v2
- **Documentação interativa** com Swagger/OpenAPI
- **Cache** com Redis para performance
- **Autenticação** JWT para segurança

### Frontend - Next.js
- **Interface moderna** com Tailwind CSS + shadcn/ui
- **TypeScript** para type safety
- **TanStack Query** para cache e sincronização
- **Responsive design** para desktop e mobile

## 🚀 Funcionalidades

### Core Features
- ✅ Navegação de repositórios e tags
- ✅ Visualização de manifests e layers
- ✅ Dashboard com métricas de uso
- ✅ Busca e filtragem avançada
- ✅ Gestão de usuários e permissões

### Features Avançadas
- 🔄 Cleanup automático de imagens
- 📊 Relatórios de uso e storage
- 🔔 Notificações de eventos
- 🚀 Deploy tracking
- 🔍 Vulnerabilidade scanning (integração)

## 📁 Estrutura do Projeto

```
docker-registry-ui/
├── backend/                 # FastAPI application
│   ├── app/
│   │   ├── api/            # API routes
│   │   ├── core/           # Core functionality
│   │   ├── models/         # Pydantic models
│   │   ├── services/       # Business logic
│   │   └── main.py
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/               # Next.js application
│   ├── src/
│   │   ├── app/           # Next.js 14 App Router
│   │   ├── components/    # React components
│   │   ├── lib/          # Utilities
│   │   └── types/        # TypeScript definitions
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml     # Development environment
├── docs/                  # Documentation
└── .github/              # GitHub workflows
```

## 🛠️ Setup de Desenvolvimento

### Pré-requisitos
- Python 3.11+
- Node.js 18+
- Docker & Docker Compose
- Git

### Backend (FastAPI)
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Linux/Mac
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend (Next.js)
```bash
cd frontend
npm install
npm run dev
```

### Ambiente Completo
```bash
docker-compose up -d
```

## 📊 Roadmap

### Fase 1 - MVP Core (4-6 semanas)
- [ ] Setup inicial do projeto
- [ ] API básica do FastAPI
- [ ] Integração com Docker Registry
- [ ] Interface básica Next.js
- [ ] CRUD de repositórios e tags

### Fase 2 - Features Essenciais (3-4 semanas)
- [ ] Sistema de autenticação
- [ ] Dashboard com métricas
- [ ] Busca e filtros
- [ ] Gestão de permissões

### Fase 3 - Features Avançadas (4-6 semanas)
- [ ] Cache e performance
- [ ] Cleanup automático
- [ ] Relatórios e analytics
- [ ] Notificações

### Fase 4 - Produção (2-3 semanas)
- [ ] Testes automatizados
- [ ] CI/CD pipeline
- [ ] Documentação completa
- [ ] Deploy e monitoramento

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.