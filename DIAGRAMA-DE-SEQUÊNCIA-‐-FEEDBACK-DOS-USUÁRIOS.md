### Diagrama de Sequência UML: Feedback dos Usuários

```mermaid
sequenceDiagram
    participant User
    participant Application
    participant FeedbackModule
    participant Database

    User ->> Application: 1. Envia feedback
    Application ->> FeedbackModule: 2. Recebe feedback
    FeedbackModule ->> Database: 3. Armazena feedback
    Database -->> FeedbackModule: 4. Confirmação de armazenamento
    FeedbackModule -->> Application: 5. Retorna mensagem de confirmação
    Application -->> User: 6. Confirma recebimento do feedback
