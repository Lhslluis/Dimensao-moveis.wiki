ADICIONAR MÓVEIS
```mermaid
flowchart TD;
    A1[👤 Usuário ]
    A1 ---A[Baixar APP] 
    A --> 1[Acessa o APP]
    1 --> 2[Autenticação do Usuário]
    2 --> 3[Realiza Login]
    3 --> 4[Seleciona o projeto]
    4 --> 5[Adiciona Móveis]
    5 --> 6[Abre Catálogo]
    6 --> 7[Seleciona Móvel]
    7 --> 8[Inclui o Móvel]
    8 --> 9[Fecha Catálogo]
    9 --> 10[Cancela Operação]
    10 --> 4
   

    