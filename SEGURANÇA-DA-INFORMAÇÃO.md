```mermaid
sequenceDiagram
    participant User
    participant System
    User ->> System: 1. Inicia autenticação
    System ->> User: 2. Solicita credenciais
    User ->> System: 3. Fornece nome de usuário e senha
    System ->> User: 4. Valida credenciais
    alt Credenciais válidas
        System ->> User: 5a. Autenticação bem-sucedida
    else Credenciais inválidas
        System ->> User: 5b. Autenticação falhou
    end