### Diagrama de Sequência UML: Exportar Projeto

```mermaid
sequenceDiagram
    participant User
    participant Application
    participant ExportModule
    participant Storage

    User ->> Application: 1. Solicita exportação do projeto
    Application ->> User: 2. Apresenta opções de exportação
    User ->> Application: 3. Seleciona formato de exportação
    Application ->> ExportModule: 4. Inicia processo de exportação
    ExportModule ->> Storage: 5. Acessa dados do projeto
    ExportModule -->> Application: 6. Retorna arquivo exportado
    Application -->> User: 7. Disponibiliza arquivo para download
