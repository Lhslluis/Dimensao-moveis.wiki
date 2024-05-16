| RQF009 | EXPORTAÇÃO DE PROJETOS. |
|---------------------|------|

| CAMPO | DECRIÇÃO |
|---------------------|------|
| Requisitos Relacionados | Armazenamento de projeto e Formatos de exportação.|
| Descrição Detalhada | Oferece a capacidade de exportar projetos em formatos de arquivos populares, como imagens ou documentos PDF, para compartilhamento com clientes ou colegas. | 
| Pré- Condições | O usuário deve estar autenticado no aplicativo. Um projeto deve estar criado e salvo anteriormente no aplicativo.|
| Pós - Condições de Sucesso | O projeto é exportado no formato desejado pelo usuário. O arquivo exportado é salvo com sucesso no dispositivo do usuário ou em outro local designado.   |
| Pós - Condições de Falha | Se o projeto não puder ser exportado devido a erros técnicos ou problemas de conectividade, o usuário recebe uma mensagem de erro adequada e orientação sobre como resolver o problema.|
| Atores Principais | Usuário Registrado: O usuário que criou e está exportando o projeto.  |
| Atores Secundários | Sistema de Armazenamento: Se os projetos forem armazenados em um servidor remoto, o sistema de armazenamento será um ator secundário envolvido na exportação.  |
| Gatilho | O usuário seleciona a opção de exportação de projeto dentro do aplicativo, indicando sua intenção de exportar o projeto atual.  | 
| Casos Incluídos | Seleção de Formato de Exportação: O usuário seleciona o formato desejado para exportação do projeto. Confirmação de Exportação: O usuário confirma a exportação e fornece quaisquer informações adicionais necessárias, como nome do arquivo e local de salvamento. Processo de Exportação: O sistema processa o pedido de exportação, converte o projeto para o formato selecionado e salva o arquivo exportado no local especificado. Feedback ao Usuário: O aplicativo fornece feedback ao usuário informando sobre o status da exportação, seja ela bem-sucedida ou não.   | 



| FLUXO PRINCIPAL |
|---------------------|

| PASSO | AÇÃO |
|---------------------|------|
| 01 | O Usuário acessa o aplicativo Dimensão Móveis e faz login em sua conta. |
| 02 | O usuário navega até a seção onde seus projetos estão listados.|
| 03 | Seleciona o projeto que deseja exportar.    |
| 04 | Escolhe o formato desejado para exportação do projeto. (JPEG, PNG, PDF, SVG ou DWG.|
| 05 | Sistema inicia processo de exportação, convertendo o projeto para o formato selecionado. |
| 06 | Concluída a exportação, o arquivo é disponibilizado para download ou salvo automaticamente no dispositivo do usuário ou local específico.|
| 07 | Aplicativo fornece feedback ao usuário sobre o status da exportação.|
| 08 | O usuário tem disponível o arquivo exportado disponível para uso fora do aplicativo, permitindo compartilhamento, impressão ou utilização em outros projetos.    |


| FLUXO ALTERNATIVO|
|---------------------|

| PASSO | AÇÃO | DESCRIÇÃO |
|---------------------|------|------|
| 01 | Autenticação do Usuário| O usuário acessa o aplicativo Dimensão Móveis e faz login em sua conta.     |
| 02 | Seleção do Projeto| O usuário navega até a seção onde seus projetos estão listados. Em vez de selecionar um projeto existente, o usuário decide criar um novo projeto para exportação.|
| 03 | Criação de um Novo Projeto| O usuário seleciona a opção de criar um novo projeto dentro do aplicativo.    |
| 04 | Configuração do Novo Projeto| Ele preenche os detalhes necessários para o novo projeto, como nome, dimensões do espaço, preferências de design, etc. |
| 05 | Exportação Durante a Criação| Enquanto o usuário está criando o novo projeto, ele encontra a opção de exportação disponível durante o processo de criação.   |
| 06 | Seleção do Formato de Exportação| O usuário escolhe o formato desejado para exportação do projeto antes mesmo de finalizar sua criação.   |
| 07 | Conclusão do Projeto e Exportação| O usuário completa a criação do novo projeto e, ao finalizar, o sistema inicia automaticamente o processo de exportação no formato selecionado.|
| 08 | Falha na Exportação | Durante o processo de exportação, ocorre uma falha devido a problemas técnicos, como falta de conexão com a internet, erro de servidor ou falha na conversão do arquivo.    |
| 09 | Feedback de Falha | O aplicativo exibe uma mensagem de erro informando ao usuário que a exportação falhou e fornece orientações sobre como resolver o problema.   |
| 10 | Opções de Recuperação |  O usuário pode tentar exportar novamente selecionando um formato diferente, verificando sua conexão com a internet ou contatando o suporte técnico, se necessário.   |
| 11 | Resolução do Problema | Após resolver o problema, o usuário tenta exportar o projeto novamente seguindo os passos adequados. |
| 12 | Conclusão | Uma vez que a exportação é concluída com sucesso, o arquivo exportado está disponível para uso conforme necessário. |