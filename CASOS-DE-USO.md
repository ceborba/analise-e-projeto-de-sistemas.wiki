# Requisitos funcionais
> * Requisito A.1: O sistema irá permitir que o usuário possa fazer um cronograma para controle de atividade a serem feitas, desde que tenham atividades que o mesmo irá colocar no sistema para ser a base desse cronograma

# Descrição dos casos de uso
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

##  Fluxo Principal

| Passo | Ação |
|-|-|
| 1 | O usuário faz a autenticação no software através da tela de acesso.|
| 2 | Escolhe a função criar novo cronograma.|
| 3 | Seleciona o tipo de cronograma desejado.|
| 4 | Insere as tarefas a serem realizadas.|
| 5 | Designa datas para a realização.| 
| 6 | O usuário finaliza o cronograma ao clicar em "finalizar"|

## Fluxo Alternativo

| Passo | Ação |
|-|-|
| 1.1 | O usuário esquece a senha.|
| 1.2 | O mesmo a redefine utilizando a função "Esqueci a senha".|
| 4.1| A quantidade mínima de tarefas não é atingida.|
| 4.2 | O usuário adiciona mais tarefas para que satisfaça o mínimo.|
| 5.1 | O usuário designa datas passadas| 
| 5.2 | Uma mensagem de texto é gerada pedindo a mudança para uma data posterior a atual.|
| 5.3 | O usuário designa datas novas com período à frente da data atual.| 

# Diagrama de Casos de Uso

![Blank diagram (2)](https://github.com/ceborba/analise-e-projeto-de-sistemas/assets/168678938/f0b1f287-4a9b-4ab5-b476-3aa702f0b539)


