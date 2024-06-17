### Diagrama de Sequência UML: Medição de Espaços

```mermaid
sequenceDiagram
    participant User
    participant Device
    participant Application
    participant Backend

    User ->> Application: 1. Abre o aplicativo de medição
    Application ->> User: 2. Solicita permissão para acessar câmera
    User ->> Application: 3. Concede permissão
    Application ->> Device: 4. Ativa câmera do dispositivo
    Device ->> Application: 5. Retorna imagem da câmera
    Application ->> Backend: 6. Envia imagem para processamento
    Backend -->> Application: 7. Processa imagem e extrai dimensões
    Application -->> User: 8. Exibe dimensões na interface


