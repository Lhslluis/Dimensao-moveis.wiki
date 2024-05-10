#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP] --> D[Cadastrar usuário] --> E[Acessar]
    C -->|NÃO| F[Consequência 1]
    C -->|SIM| D[Consequência 2]
    F --> E[Fim]
    G --> E


