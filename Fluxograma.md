#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP]  
    C -->|NÃO| F[]
    C -->|SIM| D[]
    --> D[Cadastrar usuário]
    --> E[Acessar]
    F --> E[Fim]
    G --> E

