# Requisitos funcionais
> * Requisito A.1: O sistema irá permitir que o usuário possa fazer um cronograma para controle de atividade a serem feitas, desde que tenham atividades que o mesmo irá colocar no sistema para ser a base desse cronograma

> * Requisito A.2: O usuário deverá poder separar os arquivos em áreas específicas dentro do software para melhor organização, desde que estas áreas tenham sido criadas e tenha arquivos para separar por tarefa.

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


##  Fluxos Principais

### UC-001: Cronograma de atividades.
| Passo | Ação |
|-|-|
| 1 | O usuário faz a autenticação no software através da tela de acesso.|
| 2 | Escolhe a função criar novo cronograma.|
| 3 | Seleciona o tipo de cronograma desejado.|
| 4 | Insere as tarefas a serem realizadas.|
| 5 | Designa datas para a realização.| 
| 6 | O usuário finaliza o cronograma ao clicar em "finalizar"|

### UC-002: Separar Arquivos

| Passo | Ação |
|-|-|
| 1 | O usuário se autentica no site/app.|
| 2 | O usuário seleciona os arquivos para a separação.|
| 3 | a IA moverá cada arquivo para sua pasta correspondida.|
| 4 | O usuário entrará em cada pasta para realizar as tarefas.|
| 5 | O usuário terminará todas as atividades do dia.| 

## Fluxo Alternativo

### UC-001: Cronograma de atividades.
| Passo | Ação |
|-|-|
| 1.1 | O usuário esquece a senha.|
| 1.2 | O mesmo a redefine utilizando a função "Esqueci a senha".|
| 4.1| A quantidade mínima de tarefas não é atingida.|
| 4.2 | O usuário adiciona mais tarefas para que satisfaça o mínimo.|
| 5.1 | O usuário designa datas passadas| 
| 5.2 | Uma mensagem de texto é gerada pedindo a mudança para uma data posterior a atual.|
| 5.3 | O usuário designa datas novas com período à frente da data atual.| 

### UC-002: Separar Arquivos.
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


# Diagrama de Casos de Uso

![Blank diagram (2)](https://github.com/ceborba/analise-e-projeto-de-sistemas/assets/168678938/f0b1f287-4a9b-4ab5-b476-3aa702f0b539)


