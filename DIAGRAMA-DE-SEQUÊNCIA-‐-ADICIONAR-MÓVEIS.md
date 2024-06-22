### Diagrama de Sequência UML: Adicionar Móveis

```mermaid
sequenceDiagram
    participant User
    participant Application
    participant FurnitureDatabase
    participant ARModule

    User ->> Application: 1. Abre o aplicativo de realidade aumentada
    Application ->> User: 2. Carrega interface de adição de móveis
    User ->> Application: 3. Seleciona móvel para adicionar
    Application ->> FurnitureDatabase: 4. Consulta informações do móvel
    FurnitureDatabase -->> Application: 5. Retorna modelo 3D do móvel
    Application ->> ARModule: 6. Carrega modelo 3D no ambiente real
    ARModule -->> Application: 7. Confirma carregamento do modelo
    Application -->> User: 8. Exibe móvel no ambiente virtual
