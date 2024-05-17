FEEDBACK DOS USUÁRIOS
```mermaid
flowchart TD;
    A1[👤 Usuário ]
    A1 ---A[Baixar APP] 
    A --> 1[Autenticação]
    1 --> 2[Navega Pelo APP]
    2 --> 3[Decide Fornecer Feedback]
    3 --> 4[Acesso ao Formulário]
    4 --> 5[Apresentação do Formulário]
    5 --> 6[Preenche o Formulário]
    6 --> 7[Validação do Feedback]
    7 --> 8[Feedback em Processamento]
    8 --> 9[Confirmação do Feedback]  
    7 --> 10[Erro de Validação]
    10 --> 4

   
   