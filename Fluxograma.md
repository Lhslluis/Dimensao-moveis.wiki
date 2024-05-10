#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP]  
    C -->|NÃO| F --> E[Fim]
    C -->|SIM| D[Consequência 2]
    --> D[Cadastrar usuário]
    --> E[Acessar]
    F --> E[Fim]

