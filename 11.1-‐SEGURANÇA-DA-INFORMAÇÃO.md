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
    6 --> 7[Esqueceu Senha]
    7 --> 8[Inserir Email já Cadastrado]
    8 --> 9[Sistema Encaminha para Email]
    9 --> 10[Redefinição de Senha]
    10 --> 11[Segue Instruções]
    11 --> 12[Define Senha]
    12 --> 6

    