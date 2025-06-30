## Segue o modelo do nosso diagrama de classes para o sistema laço escolar.

    class Pessoa {
        -String nome
        -String cpf
        -String email
        -String telefone
        +void exibirDetalhes()
    }

    class Usuario {
        -String login
        -String senha
        -DateTime ultimoAcesso
        +boolean autenticar(String login, String senha)
        +void alterarSenha(String novaSenha)
    }

    class Responsavel extends Pessoa{
        -String endereco
        -List<Filho> filhos
        +void verComunicados()
        +void enviarMensagem(Professor professor, String mensagem)
        +void enviarMensagem(Coordenador coordenador, String mensagem)
    }

    class Professor extends Pessoa{
        -String disciplina
        -List<Turma> turmas
        +void criarComunicado(Turma turma, String titulo, String conteudo)
        +void responderMensagem(Mensagem mensagem, String resposta)
        +void lancarAviso(Turma turma, String titulo, String conteudo)
    }

    class Coordenador extends Pessoa{
        -String departamento
        +void gerenciarUsuarios()
        +void aprovarComunicado(Comunicado comunicado)
        +void enviarComunicadoGeral(String titulo, String conteudo)
    }

    class Comunicado {
        -String titulo
        -String conteudo
        -DateTime dataPublicacao
        -StatusComunicado status
        +void visualizar()
    }

    class Mensagem {
        -String conteudo
        -DateTime dataEnvio
        -Pessoa remetente
        -Pessoa destinatario
        +void lerMensagem()
    }

    class Turma {
        -String nomeTurma
        -String anoLetivo
        -List<Aluno> alunos
        -Professor professorResponsavel
        +List<Aluno> getAlunos()
    }

    class Aluno extends Pessoa{
        -String dataNascimento
        -String serie
        -Turma turma
        -Pai pai
    }

    class Arquivo {
        -String nomeArquivo
        -String tipoArquivo
        -String url
    }

   

## Abaixo a imagem do nosso diagrama de classe produzido.
![Laço DiagramaClasse](https://github.com/user-attachments/assets/189be4d7-5fa1-464b-9a25-ca6b104ec7be)
