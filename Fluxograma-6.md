SEGURANÇA DA INFORMAÇÃO
```mermaid
flowchart TD;
    A1[👤 Usuário ]
    A1 ---A[Baixar APP] 
    A --> 1[Inicia Processo de Cadastro]
    1 --> 2[Sistema Solicita Informações]
    2 --> 3[Usuário Fornece Dados]
    3 --> 4[Sistema Faz Validação]
    4 --> 5[Usuário Recebe Confirmação]
    5 --> 6[Usuário Autentica no APP]

    