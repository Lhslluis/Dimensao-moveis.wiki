#APP
```mermaid
flowchart TD;
    A[Início] --> B[Acessar Playstore] --> C[Baixar APP] --> D[Cadastrar usuário] -->E[Acessar]
    C -->|NÃO| D --> E[Fim]
    C -->|SIM| E[Baixar APP]
    F --> E[Fim]
    G --> E


