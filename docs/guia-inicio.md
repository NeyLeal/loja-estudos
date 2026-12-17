# Guia de início

## Instale
- Git e uma conta no GitHub com verificação em duas etapas
- VS Code (a configuração do repositório desliga as sugestões de IA)
- Docker Desktop
- Backend: SDK do .NET 10
- Dados: Python 3.13
- Frontend: Node 24

## Baixe e rode o ambiente
```
git clone https://github.com/NeyLeal/loja-estudos.git
cd loja-estudos
cp .env.example .env
docker compose up -d
```

- Banco PostgreSQL: `localhost:5432`
- Caixa de e-mail de teste: http://localhost:8025

## Antes do primeiro commit
Use o e-mail oculto do GitHub (Settings, Emails, "Keep my email addresses private"):
```
git config user.email "SEU_ENDERECO@users.noreply.github.com"
```

Depois, leia o [CONTRIBUTING](../CONTRIBUTING.md) e escolha uma Issue.
