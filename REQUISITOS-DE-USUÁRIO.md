# Requisitos

##  Requisitos de usuário

###  Must have

> UR-01 - Como engenheiro, quero poder utilizar a IA para analisar imagens de obras e gerar automaticamente um diário de obra, para registrar o progresso e as atividades realizadas.

### Should have

> UR-02 - Como engenheiro, quero poder criar e visualizar um cronograma de projeto, para gerenciar as etapas e prazos do projeto.

### Could have

> UR-03 - Como engenheiro, quero utilizar um gráfico de Gantt para representar visualmente as atividades do projeto, para uma melhor compreensão e acompanhamento.

### Would have

> UR-04 - Como engenheiro, quero que a IA me diga quais tarefas faltam para o termino do projeto sem que eu abra o cronograma, para facilitar e automatizar meu trabalho.

## Requisitos de sistema

### Requisitos funcionais

|RQF-01|Cronograma|
|-|-|
|Função| Cronograma de Projeto.|
|Descrição| Cronograma de atividades disponibilizando a inclusãode tarefas com suas respectivas datas de entrega e responsáveis.|
|Entradas| Dados do projeto, etapas, prazos.|
|Origem| Software BuildApp.|
|Saídas| Cronograma visualizado pelo usuário.|
|Destino| Aplicativo e site BuildApp.|
|Ação| Criar, visualizar, editar e excluir cronogramas.|
|Informações necessárias| Detalhes do projeto e suas atividades.|
|Pré-condições| Projeto iniciado.|
|Pós-condições| Cronograma atualizado conforme alterações.|
|Efeito Colateral| Maior controle e organização sobre o projeto.|

|RQF-02|Gráfico de Gantt|
|-|-|
|Funcão| Gráfico de Gantt para auxiliar nas tarefas.|
|Descrição| Gráfico de Gantt para melhor entendimento de responsabilidade e tarefas do projeto.|
|Entradas| Dados do projeto, atividades, prazos.|
|Origem| Software BuildApp.|
|Saídas| Gráfico de Gantt visualizado pelo usuário.|
|Destino| Aplicativo e site BuildApp.|
|Ação| Representar visualmente as atividades do projeto.|
|Informações necessárias| Detalhes do projeto e suas atividades.|
|Pré-condições| Projeto iniciado.|
|Pós-condições| Gráfico de Gantt atualizado conforme alterações.|
|Efeito Colateral| Melhora na rastreabilidade de responsáveis por tarefas, prazos e organização do projeto.|

|RQF-03|Inteligência Artificial|
|-|-|
|Função| Utilizar IA para gerar diário de obra.|
|Descrição| O usuário envia ou faz uma fotografia da tarefa realizada no dia, para que a IA possa analisar e entender a tarefa realizada, assim, gerando um diário de obra e marcando como concluídoa tarefa realizada após aprovaçãodo usuário|
|Entradas| Imagens da obra.|
|Origem| Dispositivo do usuário|
|Saídas| Diário de obra gerado automaticamente.|
|Destino| IA e servidores BuildApp|
|Ação| Analisar as imagens e identificar atividades.|
|Informações necessárias| Imagens de qualidade da obra.|
|Pré-condições| IA treinada e imagens disponíveis.|
|Pós-condições| Diário de obra atualizado com as atividades identificadas.|
|Efeito Colateral| Melhora na velocidade de execução de diários de obra e automatização da tarefa|

|RQF-04|Tarefas Pendentes|
|-|-|
|Função| IA reconhecer tarefas pendentes.|
|Descrição| A IA checa cronograma e gráfico de Gantt para ver se há alguma atividade pendente, caso houver, notifica o usuário.|
|Origem| IA, gráfico de Gantt e cronograma|
|Entradas| Informações do gráfico de Gantt e cronograma.|
|Saídas| Atividades pendentes em ambos.|
|Destino| Usuário|
|Ação| Reconhecer e classificar automaticamente as atividades pendentes para o termino do projeto.|
|Informações necessárias| Solicitar para a IA que verifique as atividades pendentes.|
|Pré-condições| IA treinada e cronograma/gráfico montado.|
|Pós-condições| Atividades reconhecidas e informadas ao usuário.|
|Efeito Colateral| Ajuda na compreensãodas tarefas pendentes para o término do projeto.|

### Requisitos Não-Funcionais
> RQNF-01 - A IA deve processar as imagens e gerar o diário de obra em menos de 5 minutos, mesmo para grandes conjuntos de imagens. (Velocidade)

> RQNF-02 - Facilidade de uso: A interface do usuário para criar e visualizar o cronograma e o gráfico de Gantt deve ser intuitiva e de fácil aprendizado para engenheiros de todos os níveis de habilidade. (Facilidade de uso)

> RQNF-03 - A IA deve ser capaz de reconhecer corretamente pelo menos 90% das atividades nas imagens do diário de obra, para garantir a precisão das informações registradas. (Confiabilidade)

> RQNF-04 - O sistema deve ser capaz de lidar com diferentes condições de iluminação e qualidade das imagens da obra, garantindo um desempenho consistente do reconhecimento de atividades pela IA. (Robustez)