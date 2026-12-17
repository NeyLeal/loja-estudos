# Arquitetura

```mermaid
flowchart LR
  R[React] --> A[API .NET 10]
  A --> D[(PostgreSQL)]
  P[Python] --> D
  A --> M[E-mail]
  A --> MP[Pagamento em teste]
  A --> C[ViaCEP]
  G[Login Google] --> A
```

- A API .NET é dona das tabelas e das migrações.
- O Python só lê essas tabelas e grava os resultados no esquema `analytics`.
- O React fala apenas com a API.
