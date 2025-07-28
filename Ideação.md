# Declaração do problema
### Devido ao dia a dia corrido dos pais eles não tem mais tempo para ir a reuniões escolares e isso faz com que eles não acompanhem os filhos devidamente. Os professores não conseguem se comunicar com os pais por um meio que não seja WhatsApp e isso incomoda os mesmo devido o equipamento não ser fornecido pela escola (celulares e internet) e eles utilizarem o pessoal, ligações indesejadas e fora do horário de trabalho é um dos principais pontos em que afeta os profissionais da escola. A comunicação entre os responsáveis dos alunos e a escola é falha, e isso impacta no aprendizado dos alunos. 
# Declaração da solução
### Para a solução iremos desenvolver um sistema web onde a comunicação será feita totalmente pelo sistema, o professor pode comunicar com os pais e até mesmo passar atividades para que os pais cobrem os alunos, ao mesmo tempo os pais podem comunicar os professor de um ocorrido. Além disso, a coordenação/secretaria da escola pode enviar comunicados gerais sobre eventos na escola, exemplo: gincana/dia sem aula/eventos comemorativos, desse método a notificação chegaria para os pais sem que precisasse comunicar cada grupo de turma por WhatsApp. 
# Listar requisitos funcionais e não funcionais de alto nível
## Funcionais 
### * Cadastro e autenticação de usuários
### * Envio de mensagens entre pais e professores
### *Envio de atividades pelos professores
### *Notificações de eventos pela coordenação/secretaria
### *Solicitação e resposta de feedbacks acadêmicos
## Não Funcionais
### *Segurança dos dados
### *Disponibilidade do sistema
### *Usabilidade/Facilidade
### *Compatibilidade com dispositivos móveis
### *Tempo de resposta


# Caso de uso

![Caso de uso](https://github.com/user-attachments/assets/0ff6849b-042f-4cdd-b363-4c6ec137b649)

## Professor:
### Informa sobre reuniões e eventos escolares aos alunos e responsáveis;
### Informa o rendimento do aluno aos responsáveis;
### Aplica atividades e avaliações para os alunos.

## Aluno:
### Recebe e informa sobre reuniões e eventos escolares aos seus responsáveis;
### Faz suas atividades e avaliações e deveres escolares.

## Responsáveis:
### Recebe informações sobre o rendimento do aluno;
### Recebe informações sobre reuniões e eventos escolares.



# Diagrama de atividade- Ação com início pela escola

![Escola](https://github.com/user-attachments/assets/cf61bd0d-1e2b-46d7-9e27-cee3076423b0)

## Docente:
### 1. Efetua aulas com conteúdos;
### 2. Desenvolve atividades e avaliações;
### 3. Informa datas das atividades e avaliações;
### 4. Recebe atividades e avaliações;
### 5. Corrige;
### 6. Marca reunião;
### 7. Recepciona responsáveis;
### 8. Entrega notas;
### 9. Efetua feedback do rendimento do aluno.

## Responsável:
### 1. Recebe o informativo da reunião;
### 2. Vai até a escola;
### 3. Recebe notas e feedbacks.

## Discente:
### 1. Participa das aulas;
### 2. Estuda conteúdo apresentado;
### 3. Realiza atividades e avaliações;
### 4. Entrega atividades e avaliações;
### 5. Recebe bilhete da reunião;
### 6. Entrega bilhete para o responsável.

# Diagrama de atividade- Ação com início pelos pais

![Reponsáveis](https://github.com/user-attachments/assets/76a006fb-49e1-43db-ace9-4dcfbef45857)

## Responsáveis:
### 1. Vai até a escola;
### 2. Confirma ser responsável;
### 3. Solicita feedbacks;
### 4. Recebe feedbacks e orientações.

## Docente:
### 1. Recepciona.
### 2. Solicita informações do responsável;
### 3. Verifica registros do aluno;
### 4. Informa feedbacks.


# Diagrama de Classe


![WhatsApp Image 2025-07-28 at 11 44 30](https://github.com/user-attachments/assets/7abc7b37-6d08-4505-b4d7-4a58a4f80c9b)



## Classe Instituição
* Descrição: Representa a escola ou unidade educacional.
* Por que existe: Para agrupar pessoas pertencentes a uma unidade escolar.
* Relacionamentos:
1. Com a classe Pessoa (1..:1..): A instituição é composta por várias pessoas.

## Classe Pessoa
* Descrição: Representa qualquer pessoa envolvida no sistema. Contém informações pessoais.
* Por que existe: Para evitar repetição de atributos comuns e permitir herança de informações básicas como nome, CPF, e-mail etc.
* Relacionamentos:
1. Pessoa é superclasse de Aluno, Responsável, Professor e Coordenador.
2. Com a classe Instituição (1..:1..): Cada instituição pode conter várias pessoas.

## Classe Aluno
* Descrição: Representa um estudante vinculado a uma turma e responsável.
* Por que existe: Para manter informações específicas de alunos e integrá-los ao ambiente escolar.
* Relacionamentos:
1. Herda da classe Pessoa.
2. Com a classe Turma (1:1..*): Cada aluno participa de exatamente uma turma
3. Com a classe Responsável (1:1..*): Um aluno pode ter apenas um responsável.
4. Com a classe Disciplina (1..:1..): Um aluno cursa várias disciplinas.

## Classe Responsável
* Descrição: Pessoa responsável legal por um ou mais alunos.
* Por que existe: Para representar pais ou tutores que acompanham e interagem com a vida escolar do aluno.
* Relacionamentos:
1. Herda da classe Pessoa.
2. Com a classe Alunos (1..*:1): Um responsável pode acompanhar mais de um aluno.
3. Com a classe Notificação (0..:1..): O responsável pode enviar e receber notificações de comunicados.


## Classe Professor
* Descrição: Representa o docente que leciona disciplinas para turmas.
* Por que existe: Para estruturar os vínculos entre ensino, turmas e comunicado.
* Relacionamentos:
1. Herda da classe Pessoa.
2. Com a classe Disciplinas (1..*:1): Um professor pode administrar uma ou mais turmas
3. Com a classe Carga Horária (1..*: 1): Um professor possui uma ou mais carga horária de disciplinas.
4. Com a classe Disciplina (1:1): O professor está vinculado a uma disciplina.
5. Com a classe Comunicado (0..:0..) O professor pode realizar nenhum ou vários comunicados.

## Classe Coordenador
* Descrição: Representa a gestão pedagógica da instituição.
* Por que existe: Para gerenciar comunicados, aprovações e organização institucional.
* Relacionamentos:
1. Herda da classe Pessoa.
2. Com a classe Comunicado (0..*:0..1) O coordenador pode realizar e gerenciar nenhum ou vários comunicados.

## Classe Turma
* Descrição: Representa um agrupamento de alunos em um ano letivo.
* Por que existe: Para estruturar o funcionamento das aulas e alocação dos alunos.
* Relacionamentos:
1. Com a classe Alunos(1..*:1): Conta com a participação de um ou vários alunos.
2. Com a classe Professor (1:1..*): Cada turma é administrada por um professor.
3. Com a classe Disciplina (1..:1..): Cada turma pode possuir diversas disciplinas.



## Classe Disciplina
* Descrição: Matéria ou conteúdo curricular ministrado para uma turma.
* Por que existe: Para organizar o conteúdo pedagógico.
* Relacionamentos:
1. Com a classe Professor(1..:1..): Uma disciplina sempre estará associada a um professor.
2. Com a classe Turma(1..:1..): Uma disciplina pode conter em várias turmas.
3. Com a classe Alunos (1..:1..): Uma disciplina está associada a vários alunos.
4. Com a classe Carga Horária (1..:1..): Uma disciplina possui várias cargas horárias


## Classe Carga Horária
* Descrição: Representa a programação semanal de disciplinas.
* Por que existe: Para definir dias, horários, professores e turmas das aulas.
* Relacionamentos:
1. Com a classe Disciplina (1:1..*): Uma carga horária pode conter uma disciplina.
2. Com a classe Professor (1:1..*): Uma carga horária sempre estará ligada a um professor.
3. Com a classe Turma (1:1..*): Uma carga horária pode conter uma turma.

## Classe Comunicado
* Descrição: Mensagem oficial gerada por professores ou coordenadores.
* Por que existe: Para comunicar acontecimentos diários, eventos, avisos e informações importantes.
* Relacionamentos:
1. Com a classe Professor (0..1:1..*): Um comunicado pode ser gerado por um professor.
2. Com a classe Coordenador (0..1:1..*): Um comunicado pode ser gerado por um coordenador.
3. Com a classe Notificação (1:1..*) Todo comunicado gera uma notificação.
4. Com a enumeração ComunicadoStatus (1:0..*):  Todo comunicado possui um status.


## Classe Notificação
* Descrição: Envio individual de um comunicado a uma pessoa.
* Por que existe: Para registrar e garantir que a informação foi entregue ao destinatário.
* Relacionamentos:
1. Com a classe Comunicado (1*:0..*): Uma notificação precisa estar associada a um comunicado.
2. Com a classe Pessoa (1:1..*): Possui um remetente e um destinatário, ambos do tipo Pessoa.


## Enumeração ComunicadoStatus
* Descrição: Define os estados de um comunicado.
* Por que existe: Para classificar o comunicado como Pendente, Aprovado ou Rejeitado.
* Relacionamentos: 
1. Com a classe Comunicado(1:0..*): Associado à classe Comunicado para indicar seu estado atual.
