MEDIÇÃO DE ESPAÇOS
```mermaid
flowchart TD;
    A1[👤 Usuário ]
    A1 ---A[Baixar APP] 
    A --> 1[Acessar App]
    1 --> C[Medição de Espaços]
    C --> 2[Projetos Listados]
    2 --> 3[Seleciona Projeto]
    3 --> 4[Medir Usando Câmera]
    4 --> 5[Sistema inicia Medição]
    5 --> 6[Conclui a Medição]
    6 --> 7[Salvar]
    2 --> 8[Criar Novo Projeto]
    8 --> 4
    6 --> 9[Erro na Medição]
    9 --> 10[Feedback do Usuário]
    10 --> 8
    5 --> 11[Obtém a precisão]
    11 --> 12[Medidas disponibilizadas]