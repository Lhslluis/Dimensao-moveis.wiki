EXPORTAR PROJETO
```mermaid
flowchart TD;
    A1[👤 Usuário ]
    A1 ---A[Baixar APP] 
    A --> 1[Acessa APP]
    1 --> 2[Seleciona Projetos]
    2 --> 3[Escolha Formato de Exportação]
    3 --> 4[Sistema Iniciar Processo]
    4 --> 5[Concluí a Exportação]
    5 --> 6[Fornecido feedback]
    6 --> 7[Disponibilidade do Arquivo]
    1 --> 8[Autenticação]
    8 --> 2
    8 --> 9[Cria Projeto] 
    5 --> 10[Erro de Exportação]
    10 --> 6
    6 --> 11[Opções de Recuperação]
    11 --> 12[Resolução do Problema]
    12 --> 7 

