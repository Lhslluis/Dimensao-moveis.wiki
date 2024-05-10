#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP]
    C -->|NÃO| D --> E[Fim]
    C -->|SIM| E[Baixar APP]
    F -->[Cadastrar usuário]
    G -->[Acessar]
    H --> E[Fim]
    I --> E


