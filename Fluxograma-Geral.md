BAIXAR APP
```mermaid
flowchart TD;
    A1[👤 Usuário ]
    A1 ---A[Baixar APP] 
    A --- B[Criar Projeto]
    B ---|INCLUI| C[Medição de Espaços]
    12 --- D[Adicionar Móveis]
    12 --- E[Exportação de Projetos]
    1 --- F[Ajustes Manuais]
    1 --> G[Segurança da informação]
    12 --> H[Feedback do Usuário]
    B --> b[Fluxo Principal]
    b --> 1[Acesso a tela]
    1 --> 2[Entrada de Dados]
    2 --> 3[Configuração Inicial]
    3 --> 4[Adiciona móveis]
    4 --> 5[Salva Projeto]
    5 --> 6[Visualização do Projeto]
    B --> b1[Fluxo Alternativo]
    b1 --> 7[Erro de Conexão]
    7 --> 8[Notifica o Erro]
    8 --> 9[Salvamento]
    9 --> 10[Tentativa de conexão]
    10 --> 11[Sincronização]
    C --> c[Fluxo Alternativo]
    c --> 18[criação de novo Projeto]
    18 --> 15
    17 --> 19[Erro]
    19 --> H
    C --> c1[Fluxo Principal]
    c1 --> 12[Acessar App]
    12 --> 1
    1 --> 13[Projetos  salvos]
    13 --> 14[Selecionar Projeto]
    14 --> 15[Seleciona forma de Medição]
    15 --> 16[Inicia Medição]
    16 --> 17[Finaliza a Medição]
    17 --- 5
    D --> d[Fluxo Principal]
    d --> 14
    14 --> 20[Seleciona o Projeto]
    20 --> 21[Adiciona Móvel]
    21 --> 22[Lista de Móveis]
    22 --> 23[Seleciona o Móvel]
    23 --> 24[Inclui o Móvel]
    24 --> 25[Fecha Catálogo]
    D --> d1[Fluxo Alternativo]
    d1 --> 25
    25 --> 26[Cancela a Operação]
    E --> e[Fluxo Principal]
    e --> 20
    20 --> 38[Escolhe Formato]
    38 --> 39[Sistema de Exportação]
    39 --> 40[Conclui a exportação]
    40 --> H
    H --> 41[Disponibilidade do Arquivo]
    E --> e1[Fluxo Alternativo]
    e1 --> 12
    12 --> 20
    20 --> 42[Criação de Novo Projeto]
    42 --> 43[Configura Novo Projeto]
    43 --> 44[Exporta Novo Projeto]
    44 --> 38
    38 --> 40
    40 --> 45[Falha]
    45 --> H
    H --> 46[Opção de Recuperação]
    46 --> 47[Resolução do Problema]
    47 --> 40
    F --> f[Fluxo Principal]
    f --> 20
    f --> 1
    20 --> 22
    1 --> 22
    22 --> 27[Ajustes Manuais]
    27 --> 28[Realização de Ajustes]
    28 --> 29[Visualiza as Alterações]
    29 --> 30[Salva as Alterações]
    30 --> 31[Continuação do Projeto]
    31 --> 4
    F --> f1[Fluxo Alternativo]
    f1 --> 6
    6 --> 32[Identificação de Ajustes]
    32 --> 33[Seleciona Móveis]
    33 --> 34[Aplica Ajuste]
    34 --> 35[Visualiza Comparação]
    35 --> 36[Revisão e Refinamento]
    36 --> 30
    30 --> 37[Atualização do Projeto]
    G --> g[Fluxo Principal]
    g --> 1
    1 --> 55[Processo de Registro]
    55 --> 56[Solicitação de Informações]
    56 --> 57[Fornecimento de Dados]
    57 --> 58[Validação de identidade]
    58 --> 59[Confirmação de Registro]
    59 --> B
    H --> h[Fluxo Principal]
    h --> 48
    48 --> 49
    49 --> 50
    50 --> 51
    51 --> 52
    52 -->54
    H --> h1[Fluxo Alternativo]
    h1 --> 48[Feedback do usuário]
    48 --> 49[Acesso ao Formulário]
    49 --> 50[Apresenta Formulário]
    50 --> 51[Preenchimento]
    51 --> 52[Validação do Feedback]
    52 --> 53[Erro de Validação]
    52 --> 54[Feedback Enviado]
    53 --> 51
    
   