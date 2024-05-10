#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP]  
    C -->|NÃO| F[Fim]
    C -->|SIM| D[Consequência 2]
    --> D[Cadastrar usuário]
    E --> E[Acessar]
    E --> |NÃO| F[Fim]
    C -->|SIM| D[Consequência 2]
    --> F[Fim]

