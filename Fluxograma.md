#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP]  
    C -->|NÃO| F[Fim]
    C -->|SIM| D[Cadastrar usuário]
    --> D[Cadastrar usuário]
    E --> E[Acessar]
    E --> |NÃO| F[Fim]
    F -->|SIM| D[Consequência 2]
    F --> F[Fim]

