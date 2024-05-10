#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP]
    C -->|NÃO| H[Consequência 1]
    C -->|SIM| F[Consequência 2]
    F -->[Cadastrar usuário]
    G -->[Acessar]
    H --> E[Fim]
    I --> E


