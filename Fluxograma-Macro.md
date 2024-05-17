Fluxograma Macro
```mermaid
flowchart TD;
    A1[👤 Usuário ]
    A1 ---A[Baixar APP] 
    A --> B[Autenticação]
    B --> C[Criar Projeto]
    C -->|INCLUI| D[Ajuste Espaços]
    C --> |INCLUI| E[Medir Espaços]
    C --> |INCLUI| F[Adiciona Móveis]
    D --> G[Finaliza Projeto]
    E --> G
    F --> G
    G --> H[Exportar Projeto]
    G --> |ESTENDE| I[Casso de Erro]
    I --> J[Feedback Do Usuário]
    J --> K[Positivo]
    J --> L[Negativo]
    
    