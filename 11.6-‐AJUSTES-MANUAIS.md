AJUSTES MANUAIS
```mermaid
flowchart TD;
    A1[👤 Usuário ]
    A1 ---A[Baixar APP] 
    A --> 1[Autenticação]
    1 --> 2[Realização do Login]
    2 --> 3[Seleciona Projetos]
    3 --> 4[Seleciona Móvel]
    4 --> 5[Acessa Ajustes Manuais]
    5 --> 6[Realiza Ajustes]
    6 --> 7[Visualiza Alterações]
    7 --> 8[Salva Alterações]
    8 --> 9[Continua Projeto]
    3 --> 10[Identifica Necessidade de Ajustes]
    10 --> 11[Seleciona Vários Móveis]
    11 --> 12[Aplica Ajustes em Lote]
    12 --> 13[Visualiza Comparativa]
    13 --> 14[Revisão e Refinamento]
    14 --> 8
