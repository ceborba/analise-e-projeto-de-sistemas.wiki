# Requisitos funcionais
> * Requisito A.1: O sistema irá permitir que o usuário possa fazer um cronograma para controle de atividade a serem feitas, desde que tenham atividades que o mesmo irá colocar no sistema para ser a base desse cronograma

> * Requisito A.2: O usuário deverá poder separar os arquivos em áreas específicas dentro do software para melhor organização, desde que estas áreas tenham sido criadas e tenha arquivos para separar por tarefa.

> * Requisito A.3: Permitir que os usuários adicionem comentários e notas às fotos enviadas para o sistema, melhorando a documentação das tarefas e a comunicação entre os membros da equipe.

# Descrições dos casos de uso
|UC-001|Cronograma de atividades|
|-|-|
|Requisitos Relacionados| Requisito A.1 |
|Descrição Detalhada| O usuário terá a opção de criar um cronograma para controlar e monitorar as atividades a serem feitas e definir prazos para elas, afim de ter maior organização e entendimento do seu time para com o projeto.|
|Pré-Condições| - O usuário deve possuir um plano ativo no BuildApp; Deve registrar as tarefas a serem realizadas.|
|Pós-Condição de Sucesso | O usuário terá um cronograma totalmente organizado|
|Pós-Condição de Falha| Caso insira datas erradas da do projeto, haverá conflito de datas podendo gerar desentendimentos.|
|Atores Principais| Gerente de Projeto|
|Atores Secundários| Sistema BuildApp|
|Gatilho| Selecionar a opção criar cronograma.|
|Casos Incluídos| Nenhum.|

|UC-002|Separar Arquivos|
|-|-|
|Requisitos Relacionados| Requisito A.2 |
|Descrição Detalhada| O usuário terá suporte da IA para ter separação de arquivos em sua devida pasta em cada categoria para facilitar o trabalho e ter uma maior organização em cima do projeto.|
|Pré-Condições| O usuário deve ter a versão premium do BuildApp; Ter os Arquivos.|
|Pós-Condição de Sucesso | Terá os Arquivos em cada área correspondida.|
|Pós-Condição de Falha| A IA irá cancelar o processo e irá solicitar que o usuário selecione os arquivos novamente.|
|Atores Principais| Usuário do Aplicativo.|
|Atores Secundários| IA do aplicativo.|
|Gatilho| O usuário usar o sistema para selecionar os arquivos. |
|Casos Incluídos| Nenhum.|

|UC-003|Adicionar Comentários e Notas|
|-|-|
|Requisitos Relacionados| Requisito A.3 |
|Descrição Detalhada| Este caso de uso permite aos usuários inserir comentários e notas em fotos enviadas para o sistema, fornecendo informações adicionais sobre as tarefas. Isso melhora a documentação das atividades e a comunicação entre os membros da equipe.|
|Pré-Condições| Sistema online; Foto da tarefa disponível.|
|Pós-Condição de Sucesso| Foto com comentários/notas adicionadas é enviada com sucesso e armazenada no sistema.|
|Pós-Condição de Falha| Comentários/notas não são adicionados à foto. O usuário é notificado sobre a falha e a foto original permanece sem modificações.|
|Atores Principais| Engenheiros de obra; Colaboradores da equipe de construção.|
|Atores Secundários| Administradores do sistema.|
|Gatilho| O usuário seleciona a opção de adicionar comentários e notas a uma foto da tarefa no sistema. |
|Casos Incluídos| Nenhum.|

##  Fluxos Principais

**UC-001: Cronograma de atividades.**
| Passo | Ação |
|-|-|
| 1 | O usuário faz a autenticação no software através da tela de acesso.|
| 2 | Escolhe a função criar novo cronograma.|
| 3 | Seleciona o tipo de cronograma desejado.|
| 4 | Insere as tarefas a serem realizadas.|
| 5 | Designa datas para a realização.| 
| 6 | O usuário finaliza o cronograma ao clicar em "finalizar"|

**UC-002: Separar Arquivos**

| Passo | Ação |
|-|-|
| 1 | O usuário se autentica no site/app.|
| 2 | O usuário seleciona os arquivos para a separação.|
| 3 | a IA moverá cada arquivo para sua pasta correspondida.|
| 4 | O usuário entrará em cada pasta para realizar as tarefas.|
| 5 | O usuário terminará todas as atividades do dia.| 

**UC-003: Adicionar Comentários e Notas**

| Passo | Ação |
|-|-|
| 1 | O usuário acessa o sistema online e seleciona a tarefa relevante.|
| 2 | O usuário escolhe a foto da tarefa para adicionar comentários/notas.|
| 3 | O sistema apresenta uma interface para inserção de comentários/notas.|
| 4 | O usuário insere o texto do comentário/nota e confirma a operação.|
| 5 | O sistema valida as entradas e adiciona os comentários/notas à foto.|
| 6 | O sistema armazena a foto com os comentários/notas e notifica o usuário sobre o sucesso da operação.|

## Fluxos Alternativos

**UC-001: Cronograma de atividades.**
| Passo | Ação |
|-|-|
| 1.1 | O usuário esquece a senha.|
| 1.2 | O mesmo a redefine utilizando a função "Esqueci a senha".|
| 4.1| A quantidade mínima de tarefas não é atingida.|
| 4.2 | O usuário adiciona mais tarefas para que satisfaça o mínimo.|
| 5.1 | O usuário designa datas passadas| 
| 5.2 | Uma mensagem de texto é gerada pedindo a mudança para uma data posterior a atual.|
| 5.3 | O usuário designa datas novas com período à frente da data atual.| 

**UC-002: Separar Arquivos.**
| Passo | Ação |
|-|-|
| 1.1 | O usuário não pagou a mensalidade.|
| 1.2 | Efetuar pagamento para ativar o plano novamente e poder autenticar.|
| 2.1 | IA não reconheceu todos os arquivos.|
| 2.2 | Os arquivos que não foram selecionados ou identificados pela IA não serão mudados e uma mensagem de aviso será mostrada.|
| 3.1 | A quantidade mínima de tarefas não é atingida.|
| 3.2 | O usuário adiciona mais tarefas para que satisfaça o mínimo.|
| 5.1 | O usuário faz apenas uma pasta.|
| 5.2 | A IA irá alertar que existe apenas uma pasta e não tem outro local para mover.|

**UC-003: Adicionar Comentários e Notas.**
| Passo | Ação |
|-|-|
| 1.1 | O sistema está offline ou inacessível.|
| 1.2 | O usuário recebe uma mensagem de erro indicando a indisponibilidade do sistema. O usuário tenta novamente acessar o sistema mais tarde ou contata o suporte técnico.|
| 2.1 | A foto da tarefa não está disponível.|
| 2.2 | O sistema notifica o usuário sobre a ausência da foto. O usuário seleciona outra foto ou tenta novamente mais tarde.|
| 3.1 | A interface de inserção de comentários/notas não carrega corretamente.|
| 3.2 | O sistema notifica o usuário sobre o problema na interface. O usuário recarrega a página ou contata o suporte técnico.|
| 4.1 | O texto do comentário/nota está vazio ou inválido.|
| 4.2 | O sistema solicita ao usuário que insira informações válidas. O usuário corrige o texto do comentário/nota e tenta novamente.|
| 5.1 | Ocorre um erro ao adicionar os comentários/notas à foto.|
| 5.2 | O sistema notifica o usuário sobre a falha na operação. O usuário tenta novamente ou contata o suporte técnico.|
| 6.1 | Ocorre um erro ao armazenar a foto com os comentários/notas.|
| 6.2 | O sistema notifica o usuário sobre a falha no armazenamento. A foto original permanece sem modificações e o usuário tenta novamente ou contata o suporte técnico.|

# Diagrama de Casos de Uso

![Blank diagram (2)](https://github.com/ceborba/analise-e-projeto-de-sistemas/assets/168678938/f0b1f287-4a9b-4ab5-b476-3aa702f0b539)


