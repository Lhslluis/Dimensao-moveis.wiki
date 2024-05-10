#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP]  
    C -->|NÃO| F[Consequência 1]
    C -->|SIM| D[Consequência 2]
    --> D[Cadastrar usuário]
    --> E[Acessar]
    F --> E[Fim]
    G --> E


