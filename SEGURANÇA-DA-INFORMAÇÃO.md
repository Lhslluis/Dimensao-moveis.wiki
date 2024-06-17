### Diagrama de Sequência UML: Verificação de Acesso Seguro

```mermaid
sequenceDiagram
    participant User
    participant System
    participant SecurityModule

    User ->> System: 1. Solicita acesso seguro
    System ->> SecurityModule: 2. Inicia verificação de acesso
    SecurityModule ->> System: 3. Verifica credenciais
    alt Credenciais válidas
        SecurityModule ->> System: 4a. Acesso permitido
    else Credenciais inválidas
        SecurityModule ->> System: 4b. Acesso negado
    end
    System ->> User: 5. Retorna resultado da verificação
