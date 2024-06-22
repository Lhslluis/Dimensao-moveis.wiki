### Diagrama de Classes UML 

```mermaid
classDiagram
    class Usuario {
        + nome: String
        + email: String
        + senha: String
        + idade: int
        + autenticar(): boolean
        + enviarFeedback(mensagem: String): void
    }

    class Projeto {
        + nome: String
        + descricao: String
        + dataCriacao: Date
        + adicionarItem(item: ItemProjeto): void
        + exportar(formato: String): File
    }

    class Espaco {
        + nome: String
        + largura: double
        + altura: double
        + profundidade: double
        + calcularVolume(): double
    }

    class Movel {
        + nome: String
        + categoria: String
        + cor: String
        + preco: double
        + modelo3D: File
        + adicionarNoAmbiente(espaco: Espaco): void
    }

    class Ajustes {
        + tema: String
        + idioma: String
        + configurarTema(novoTema: String): void
        + configurarIdioma(novoIdioma: String): void
    }

    class Feedback {
        + mensagem: String
        + dataEnvio: Date
        + usuario: Usuario
    }

    class SegurancaInformacao {
        + politicasSeguranca: String[]
        + revisarPoliticas(): void
        + atualizarPoliticas(): void
    }

    Usuario "1" --> "*" Feedback
    Usuario "1" --> "*" Projeto
    Projeto "1" --> "*" Espaco
    Espaco "1" --> "*" Movel
    Ajustes "1" --> "1" Usuario
    SegurancaInformacao "1" --> "1" Usuario
