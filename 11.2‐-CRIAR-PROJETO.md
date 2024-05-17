CRIAR PROJETO
```mermaid
flowchart TD;
    A1[👤 Usuário ]
    A1 ---A[Baixar APP] 
    A --- B[Criar Projeto]
    B --> 1[Acesso a tela]
    1 --> 2[Entrada de Dados]
    2 --> 3[Configuração Inicial]
    3 --> 4[Adiciona móveis]
    4 --> 5[Salva Projeto]
    5 --> 6[Visualização do Projeto]
    B --> 7[Erro de Conexão]
    7 --> 8[Notifica o Erro]
    8 --> 9[Salvamento]
    9 --> 10[Tentativa de conexão]
    10 --> 11[Sincronização]
    11 --> 1
    