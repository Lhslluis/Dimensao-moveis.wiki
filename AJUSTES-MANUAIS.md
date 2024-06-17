### Diagrama de Sequência UML: Ajustes Manuais

```mermaid
sequenceDiagram
    participant User
    participant System
    participant ConfigurationModule

    User ->> System: 1. Acessa menu de configurações
    System ->> User: 2. Carrega opções de ajustes
    User ->> System: 3. Seleciona ajuste desejado
    System ->> ConfigurationModule: 4. Inicia ajuste manual
    ConfigurationModule ->> System: 5. Aplica ajuste solicitado
    System -->> User: 6. Confirmação de ajuste aplicado
