### Diagrama de Sequência UML: Criação de Projeto

```mermaid
sequenceDiagram
    participant User
    participant System
    participant Database

    User ->> System: 1. Solicita criação de novo projeto
    System ->> Database: 2. Verifica disponibilidade de nome
    Database -->> System: 3. Retorna disponibilidade
    alt Nome disponível
        System ->> User: 4a. Confirma disponibilidade
        User ->> System: 5a. Fornece detalhes do projeto
        System ->> Database: 6a. Salva informações do projeto
        Database -->> System: 7a. Confirmação de salvamento
        System -->> User: 8a. Retorna mensagem de sucesso
    else Nome indisponível
        System ->> User: 4b. Informa nome indisponível
    end
