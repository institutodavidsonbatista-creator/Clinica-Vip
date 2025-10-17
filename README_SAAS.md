# README_SAAS

Checklist first-run:

- Copie `.env.example` para `.env` na raiz e preencha as variáveis:
  - DATABASE_URL=postgresql://user:pass@localhost:5432/clinica_vip_db
  - STRIPE_SECRET_KEY=sk_test_xxx
  - STRIPE_WEBHOOK_SECRET=whsec_xxx
  - INVITE_JWT_SECRET=xxx
  - APP_URL=http://localhost:3000

- Banco local (recomendado): instale Postgres localmente ou rode via Docker (ex.: see Docker commands abaixo).
- Crie wildcard DNS local via /etc/hosts para testes de subdomínio (opcional).

Comandos locais (PowerShell):

```powershell
# 1) Backend
cd "c:\Users\david\OneDrive\Desktop\clinica vip\saas-server"
npm ci --no-audit --no-fund
npm run build
npm run dev

# 2) Frontend (web-dashboard)
cd "c:\Users\david\OneDrive\Desktop\clinica vip"
npm run dev
```

Rodando Postgres via Docker (exemplo):

```powershell
docker run --name clinica_pg -e POSTGRES_USER=dev -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=clinica_vip_db -p 5432:5432 -d postgres:15
```

Arquivo utilitário para executar o backend local (`saas-server/run-local.ps1`):

```powershell
param(
  [string]$DatabaseUrl = "postgresql://dev:dev@localhost:5432/clinica_vip_db"
)
echo "Using DATABASE_URL=$DatabaseUrl"
setx DATABASE_URL $DatabaseUrl
cd "$(Resolve-Path ..)\saas-server"
npm ci --no-audit --no-fund
npm run dev
```

Dockerfile de exemplo para o `saas-server` (simplificado):

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY saas-server/package.json saas-server/package-lock.json ./
RUN npm ci --production
COPY saas-server ./
RUN npm run build
CMD ["node", "dist/index.js"]
```

Deploy exemplo (Cloud Run):

```powershell
# Build e push
gcloud builds submit --tag gcr.io/$PROJECT_ID/saas-server
# Deploy (configure secrets no Cloud Run)
gcloud run deploy saas-server --image gcr.io/$PROJECT_ID/saas-server --platform managed --region us-central1 --set-env-vars DATABASE_URL="$DATABASE_URL",STRIPE_SECRET_KEY="$STRIPE_SECRET_KEY"
```

LGPD checklist e endpoints de export/delete: ver documentação /docs/lgpd.md
