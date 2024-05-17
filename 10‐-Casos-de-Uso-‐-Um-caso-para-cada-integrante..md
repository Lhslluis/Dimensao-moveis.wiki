|ALUNO | LUIS ZYNGER |
|---------------------|------|
|RQF000 | CRIAR PROJETO| 


| CAMPO | DECRIÇÃO |
|---------------------|------|
Requisitos Relacionados|RQF020 - Medição de Espaços, RQF004 - Catálogo de Móveis, RQF022 - Personalização de Móveis, RQF027 - Visualização de Móveis em Tempo Real, RQF001 - Ajustes Manuais|
|Descrição Detalhada| Os usuários devem ser capazes de criar um novo projeto, definindo parâmetros iniciais como nome do projeto, tipo de espaço (ex.: sala de estar, cozinha, quarto), e dimensões básicas. Este recurso deve permitir a adição de elementos de design e a personalização do espaço desde o início de forma automática ou manual.|
|Pré- Condições| O usuário deve estar logado no aplicativo. O dispositivo do usuário deve estar conectado à internet (se aplicável para salvar no servidor). O aplicativo deve ter acesso aos sensores e funcionalidades necessárias, como câmera e AR (realidade aumentada), se forem usados na medição de espaços.|
|Pós - Condições de Sucesso| Um novo projeto é criado e salvo no banco de dados do aplicativo. O projeto aparece na lista de projetos do usuário. O usuário pode começar a editar e personalizar o projeto imediatamente.|
|Pós - Condições de Falha| Exibição de uma mensagem de erro indicando o problema (por exemplo, falta de conexão, erro de servidor). Nenhum projeto novo é criado ou salvo. O usuário permanece na tela de criação de projeto para tentar novamente.|
|Atores Principais| Usuário (interior designer, decorador, proprietário de imóvel).|
|Atores Secundários| Sistema de Autenticação (para verificar se o usuário está logado). Banco de Dados (para salvar o novo projeto). Sistema de Suporte (para ajuda e suporte técnico).|
|Gatilho| O usuário seleciona a opção de criar um novo projeto no menu do aplicativo.|
|Casos Incluídos| Inclusão de dimensões do espaço (manual ou via AR). Seleção inicial de móveis e decoração do catálogo. Personalização do layout do espaço. Salvamento automático ou manual do projeto.|"

| FP| FLUXO PRINCIPAL | FP |
|---------------------|------|------|
|PASSO|AÇÃO| DESCRIÇÃO|
|1|Acesso à Tela de Criação de Projeto| O usuário faz login no aplicativo e navega até a seção de criação de projeto.|
|2|Entrada de Dados do Projeto| O usuário insere o nome do projeto, tipo de espaço, dimensões básicas de forma manual ou automática (fotos ou outros softwares de medição). O usuário pode adicionar preferências iniciais de design (opcional).|
|3|Configuração Inicial| O usuário configura a estrutura inicial do projeto, incluindo layout e tema.|
|4|Adição de Móveis e Elementos| O usuário adiciona móveis e outros elementos decorativos do catálogo ao projeto.|
|5|Salvamento do Projeto| O usuário salva o projeto, que é então armazenado no banco de dados do aplicativo.|
|6|Visualização do Projeto| O usuário visualiza o projeto criado na lista de projetos e pode continuar a edição, exportar ou compartilhar.|

|FA |FLUXO ALTERNATIVO|FA |
|---------------------|------|------|
|PASSO|AÇÃO| DESCRIÇÃO|
|1|Erro de Conexão| O usuário tenta salvar o projeto, mas ocorre um erro de conexão com o servidor.|
|2|Notificação de Erro| O aplicativo exibe uma mensagem de erro indicando o problema de conexão.|
|3|Salvamento Local Temporário | O projeto é salvo localmente no dispositivo.|
|4|Tentativa de Resolução| O usuário tenta resolver o problema de conexão e salva novamente.|
|5|Sincronização Após Resolução| Após a resolução do problema, o projeto é salvo no banco de dados do aplicativo.|


| ALUNO | WELLINGTON COQUEIRO |
|---------------------|------|
| RQF001 | AJUSTES MANUAIS. | 



| CAMPO | DECRIÇÃO |
|---------------------|------|
|Requisitos Relacionados|RQF017 E RQF004  - Os requisitos relacionados podem incluir a disponibilidade de modelos 3D de móveis no catálogo do aplicativo, a capacidade de visualizar o ambiente em tempo real e a função de edição de projetos existentes.|
|Descrição Detalhada| Possibilita aos usuários mover, girar e redimensionar os móveis dentro do espaço virtual para experimentar diferentes layouts.|
|Pré- Condições| O usuário deve ter aberto o aplicativo Dimensão Móveis em um dispositivo compatível. Deve haver pelo menos um projeto de design de interiores aberto ou em andamento. Os móveis desejados para ajuste manual devem estar inseridos no projeto.|
|Pós - Condições de Sucesso| Os ajustes manuais nos móveis são feitos conforme desejado pelo usuário. As alterações são salvas automaticamente no projeto. Os móveis ajustados são exibidos corretamente no ambiente virtual.|
|Pós - Condições de Falha| Os ajustes manuais não são aplicados corretamente aos móveis selecionados. As alterações não são salvas ou são perdidas devido a falhas no sistema. Os móveis ajustados não são renderizados corretamente no ambiente virtual.|
|Atores Principais| Usuário: O usuário final do aplicativo Dimensão Móveis, responsável por fazer os ajustes manuais nos móveis dentro do ambiente virtual.|
|Atores Secundários| Sistema: O sistema do aplicativo Dimensão Móveis, responsável por processar e aplicar os ajustes manuais conforme especificado pelo usuário.|
|Gatilho| O usuário seleciona um móvel específico dentro do projeto de design de interiores e acessa a opção de ajustes manuais.|
|Casos Incluídos| O usuário move o móvel para uma posição diferente dentro do ambiente virtual. O usuário gira o móvel para alterar sua orientação. O usuário redimensiona o móvel para ajustar suas dimensões.|

| FP| FLUXO PRINCIPAL | FP |
|---------------------|------|------|
|PASSO|AÇÃO| DESCRIÇÃO|
|1|Abertura do Projeto| O usuário abre um projeto de design de interiores existente ou cria um novo dentro do aplicativo Dimensão Móveis.|
|2|Seleção do Móvel| O usuário seleciona o móvel que deseja ajustar manualmente dentro do ambiente virtual.|
|3|Acesso aos Ajustes Manuais| O usuário acessa a opção de ajustes manuais para o móvel selecionado, geralmente por meio de um menu de contexto ou de uma barra de ferramentas.|
|4|Realização dos Ajustes| O usuário faz os ajustes desejados no móvel selecionado, como movimentação para uma nova posição, rotação para uma orientação diferente ou redimensionamento para alterar suas dimensões.|
|5|Visualização das Alterações | O usuário visualiza as alterações feitas no móvel em tempo real dentro do ambiente virtual, garantindo que os ajustes estejam de acordo com suas preferências.|
|6|Salvar as Alterações | Após concluir os ajustes manuais, o usuário salva as alterações feitas no projeto, garantindo que os ajustes sejam mantidos e aplicados conforme necessário.
|7|Continuação do Projeto | O usuário pode continuar trabalhando no projeto, fazendo outros ajustes ou adicionando mais elementos conforme necessário.|

| FA | FLUXO ALTERNATIVO| FA |
|---------------------|------|------|
| PASSO | AÇÃO | DESCRIÇÃO |
|1|Abertura do Projeto Existente| Se o usuário já estiver trabalhando em um projeto existente, ele pode optar por abrir um projeto já salvo em vez de criar um novo.|
|2|Identificação de Necessidades de Ajuste| O usuário pode revisar o projeto existente e identificar os móveis que precisam de ajustes manuais para melhorar o layout ou a estética.|
|3|Seleção de Múltiplos Móveis| Em vez de ajustar apenas um móvel de cada vez, o usuário pode optar por selecionar vários móveis simultaneamente para ajustá-los em conjunto.|
|4|Aplicação de Ajustes em Lote| O usuário pode aplicar ajustes em lote para os móveis selecionados, como movê-los para uma nova posição, girá-los ou redimensioná-los de forma consistente.|
|5|Visualização Comparativa| Após realizar os ajustes em lote, o usuário pode comparar visualmente a disposição atual dos móveis com a disposição original para avaliar as mudanças feitas.|
|6|Revisão e Refinamento| Com base na visualização comparativa, o usuário pode revisar e refinar ainda mais os ajustes feitos, se necessário, para garantir que o layout atenda às suas expectativas.|
|7|Salvar e Atualizar o Projeto | Após concluir os ajustes, o usuário salva as alterações no projeto existente, substituindo a versão anterior ou criando uma nova revisão, conforme apropriado.|





|ALUNO | LIGIA SANTOS |
|---------------------|------| 
| RQF009 | EXPORTAÇÃO DE PROJETOS |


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



| FP| FLUXO PRINCIPAL | FP |
|---------------------|------|------|
|PASSO|AÇÃO| DESCRIÇÃO|
| 01 | O Usuário acessa o aplicativo Dimensão Móveis e faz login em sua conta. |
| 02 | O usuário navega até a seção onde seus projetos estão listados.|
| 03 | Seleciona o projeto que deseja exportar.    |
| 04 | Escolhe o formato desejado para exportação do projeto. (JPEG, PNG, PDF, SVG ou DWG.|
| 05 | Sistema inicia processo de exportação, convertendo o projeto para o formato selecionado. |
| 06 | Concluída a exportação, o arquivo é disponibilizado para download ou salvo automaticamente no dispositivo do usuário ou local específico.|
| 07 | Aplicativo fornece feedback ao usuário sobre o status da exportação.|
| 08 | O usuário tem disponível o arquivo exportado disponível para uso fora do aplicativo, permitindo compartilhamento, impressão ou utilização em outros projetos.    |


| FA | FLUXO ALTERNATIVO| FA |
|---------------------|------|------|
| PASSO | AÇÃO | DESCRIÇÃO |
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


|ALUNO | LUIS LIMA |
|---------------------|------|
|RQF0010| FEEDBACK DOS USUÁRIOS|

|CAMPO|DECRIÇÃO|
|---------------------|------|
|Requisitos Relacionados| Autenticação do usuário: O usuário deve estar autenticado para fornecer feedback.  Interface do usuário: Deve haver uma interface intuitiva para coletar feedback do usuário. Processamento de feedback: O sistema deve ser capaz de processar e armazenar feedback.|
|Descrição Detalhada| O recurso “Feedback dos Usuários” permite que os usuários forneçam feedback sobre sua experiência com o aplicativo. Os usuários podem classificar sua experiência e fornecer comentários detalhados. Este feedback é então processado e armazenado pelo sistema para análise futura.|
|Pré- Condições| O usuário deve ter o aplicativo instalado em seu dispositivo móvel. O usuário deve estar logado no aplicativo.|
|Pós - Condições de Sucesso| O feedback do usuário é coletado com sucesso. O feedback do usuário é armazenado para análise futura.|
|Pós - Condições de Falha| O feedback do usuário não é coletado devido a um erro. O feedback do usuário não é armazenado devido a um erro.|
|Atores Principais| Usuário: A pessoa que usa o aplicativo e fornece feedback.|
|Atores Secundários| Sistema: O aplicativo que coleta e processa o feedback do usuário.|
|Gatilho| O usuário decide fornecer feedback após usar o aplicativo.|
|Casos Incluídos| Autenticação do usuário: O usuário deve estar autenticado para fornecer feedback. Visualização de móveis: O usuário deve ser capaz de visualizar os móveis em seu ambiente antes de fornecer feedback.|

| FP| FLUXO PRINCIPAL | FP |
|---------------------|------|------|
|PASSO|AÇÃO| DESCRIÇÃO|
|1| Navegação| O usuário navega pelo aplicativo e visualiza os móveis em seu ambiente real usando a funcionalidade de realidade aumentada.|
|2| Decisão de fornecer feedback| Após visualizar os móveis, o usuário decide fornecer feedback sobre sua experiência.|
|3| Acesso ao formulário de feedback| O usuário clica no botão “Feedback” no aplicativo.|
|4| Apresentação do formulário de feedback| O sistema apresenta uma tela de feedback com campos para o usuário preencher, como classificação, comentários e sugestões.|
|5| Preenchimento do formulário de feedback| O usuário preenche os campos de feedback e clica no botão “Enviar”.|
|6| Validação do feedback| O sistema valida as informações inseridas e envia o feedback para o servidor.|
|7| Processamento do feedback| O servidor processa o feedback e armazena as informações no banco de dados.|
|8| Confirmação do recebimento do feedback| O sistema confirma o recebimento do feedback e agradece ao usuário.|

|FA |FLUXO ALTERNATIVO|FA |
|---------------------|------|------|
|PASSO|AÇÃO| DESCRIÇÃO|
|1| Navegação| O usuário navega pelo aplicativo e visualiza os móveis em seu ambiente real usando a funcionalidade de realidade aumentada.|
|2| Decisão de fornecer feedback| Após visualizar os móveis, o usuário decide fornecer feedback sobre sua experiência.|
|3| Acesso ao formulário de feedback| O usuário clica no botão “Feedback” no aplicativo.|
|4| Apresentação do formulário de feedback| O sistema apresenta uma tela de feedback com campos para o usuário preencher, como classificação, comentários e sugestões.|
|5| Preenchimento incompleto do formulário de feedback| O usuário preenche alguns, mas não todos os campos de feedback obrigatórios, e clica no botão “Enviar”.|
|6| Validação do feedback| O sistema valida as informações inseridas e identifica que nem todos os campos obrigatórios foram preenchidos.|
|7| Erro de validação| O sistema mostra uma mensagem de erro ao usuário, indicando que todos os campos obrigatórios devem ser preenchidos antes de enviar o feedback.|

|ALUNO | LUCAS ANTONIO |
|---------------------|------|
|RQF020| MEDIÇÃO DE ESPAÇOS|

|CAMPO |DESCRIÇÃO 
|---------------------|------|
|Requisitos Relacionados| Captura de espaços físicos e tecnologias de realidade aumentada.|
|Descrição Detalhada| Permite aos usuários capturar e medir espaços físicos usando a câmera do dispositivo móvel ou sensores de realidade aumentada.|
|Pré- Condições| O usuário deve ter acesso à câmera do dispositivo móvel ou sensores de realidade aumentada.|
|Pós- Condições de Sucesso| O usuário captura e mede com precisão o espaço físico desejado.|
|Pós- Condições de Falha| Se a captura e medição do espaço físico falhar devido a problemas técnicos, o usuário recebe uma mensagem de erro apropriada.|
|Atores Principais| Usuário Registrado: O usuário que utiliza a funcionalidade de medição de espaços.|
|Atores Secundários| Tecnologia de Realidade Aumentada: Se a funcionalidade faz uso de tecnologias de AR, esta será um ator secundário.|
|Gatilho| O usuário seleciona a opção de medição de espaço dentro do aplicativo.|
|Casos Incluídos| Captura de Espaço: O usuário utiliza a câmera ou sensores de AR para capturar o espaço físico.|
||Medição de Espaço: O sistema processa as informações capturadas e fornece medições precisas do espaço.|
|Feedback ao Usuário| O aplicativo fornece feedback sobre o sucesso ou falha da captura e medição do espaço físico.|


| FP| FLUXO PRINCIPAL | 
|---------------------|------|
|PASSO|AÇÃO| DESCRIÇÃO|
|1|O usuário acessa o aplicativo Dimensão Móveis e faz login em sua conta.|
|2|O usuário navega até a seção onde seus projetos estão listados.|
|3|O usuário seleciona o projeto para o qual deseja capturar e medir um espaço físico.|
|4|Dentro do projeto selecionado, o usuário opta por capturar e medir um espaço físico usando a câmera do dispositivo ou os sensores de realidade aumentada.|
|5|O sistema inicia o processo de captura e medição do espaço físico, utilizando a tecnologia disponível.|
|6|Após a conclusão da captura e medição, o sistema fornece ao usuário as dimensões e outras informações relevantes do espaço físico.|
|7|O usuário tem a opção de salvar as medidas no projeto atual, compartilhar as informações ou utilizá-las em outras funcionalidades do aplicativo.|


|FA |FLUXO ALTERNATIVO|
|---------------------|------|
|PASSO|AÇÃO| DESCRIÇÃO|
|1|Em vez de selecionar um projeto existente, o usuário opta por criar um novo projeto para capturar e medir um espaço físico.|
|2|Durante a criação do novo projeto, o usuário encontra a opção de capturar e medir um espaço físico disponível.|
|3|O usuário segue os passos para capturar e medir o espaço físico conforme descrito no fluxo principal.|
|4|Se ocorrer uma falha durante o processo de captura e medição devido a problemas técnicos, o usuário recebe feedback adequado e pode tentar novamente após resolver o problema.|
| Pós | Pós- Condições de Sucesso |
|1|O usuário obtém com precisão as dimensões do espaço físico desejado.|
|2|As medidas são disponibilizadas para uso dentro do aplicativo.|
| Pós |Pós -Condições de Falha|
|1|Se ocorrer uma falha durante a captura e medição do espaço físico, o usuário recebe feedback apropriado e pode tentar novamente ou buscar suporte técnico conforme necessário.|

| ALUNO | IGOR MACHADO |
|---------------------|------|
| UC007 | Adicionar móveis |

| CAMPO | DESCRIÇÃO |
|---------------------|------|
| Requisitos Relacionados | RQF004 - Catálogo de Móveis. |
| Descrição Detalhada | O cliente adiciona móveis a um projeto a partir de um catálogo. |
| Pré- Condições | O cliente deve estar autenticado e ter um projeto criado. |
| Pós - Condições de Sucesso | O projeto tem a adição de um novo móvel |
| Pós - Condições de Falha | O cliente recebe uma mensagem de erro referente ao motivo pela falha na adição do móvel |
| Atores Principais | Cliente |
| Atores Secundários | API de catálogo de móveis |
| Gatilho | O cliente clica no botão de adicionar móvel |
| Casos Incluídos | Nenhum |

| FP  |FLUXO PRINCIPAL  |
|---------------------|------|
| PASSO | AÇÃO |
| 1 | O cliente acessa o aplicativo Dimensão Móveis e faz login em sua conta |
| 2 | O cliente navega até a seção onde seus projetos estão listados |
| 3 | O cliente seleciona o projeto que deseja entrar |
| 4 | O cliente clica em adicionar móvel |
| 5 | O sistema abre uma página com diversos imóveis |
| 6 | O cliente seleciona o móvel desejado |
| 7 | O sistema inclui o móvel no projeto e fecha a página de catálogos |

| FA | FLUXO ALTERNATIVO |
|---------------------|------|
| PASSO | AÇÃO |
| 6.1 | O Cliente fecha a página de catálogos |
| 6.2 | O sistema cancela a operação de adição de móvel |


| ALUNO | LUIZ GUMZ  |
|---------------------|------|
| UC001 | REGISTRO E AUTENTICAÇÃO DO USUÁRIO. |


| CAMPO | DECRIÇÃO |
|---------------------|------|
| Requisitos relacionados | Segurança da Informação - Registro e Autenticação Segura |
| Descrição detalhada | Um usuário novo solicita registro no aplicativo para acessar os recursos disponíveis. |
| Pré-condições | O usuário fornece informações pessoais válidas e seguras |
| Pós-condições | O usuário é registrado com sucesso e pode autenticar-se no aplicativo |
| Atores principais | Usuário, sistema de registro e autenticação |
| Atores secundários | Banco de dados de usuários e servidor de autenticação |
| Gatilho | O usuário solicita registro no aplicativo |

| FP  | FLUXO PRINCIPAL |
|---------------------|------|
| Passo | Ação |
| 1 | O usuário inicia o processo de registrar no aplicativo |
| 2 | O sistema solicita informações pessoais do usuário |
| 3 | O usuário fornece os dados necessários |
| 4 | O sistema valida as informações e verifica a identidade do usuário |
| 5 | O usuário recebe confirmação de registro bem-sucedido |
| 6 | O usuário pode agora autenticar-se usando suas credenciais |