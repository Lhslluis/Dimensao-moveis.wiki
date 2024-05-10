#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP]  
    C -->|NÃO| E[Fim]
    C -->|SIM| D[Consequência 2]
    --> D[Cadastrar usuário]
    D --> E[Acessar]
    --> E[Fim]

