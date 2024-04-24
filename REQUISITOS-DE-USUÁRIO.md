# Requisitos

##  Requisitos de usuário

###  Must have

> UR-01 - Como engenheiro, quero poder utilizar a IA para analisar imagens de obras e gerar automaticamente um diário de obra, para registrar o progresso e as atividades realizadas.

> UR-02 - Como colaborador da equipe de construção, desejo receber uma confirmação imediata após o envio das fotos das tarefas, para garantir que foram recebidas pelo sistema.

> UR-03 - Como usuário, preciso de um suporte que ensinasse como utilizar os itens fornecidos do site, pela plataforma manualmente e com utilização do plano mensal (IA).

> UR-04 - Como colaborador quero poder fazer o upload de imagens das atividades diárias em um formato específico, e o sistema deve automaticamente gerar um relatório descritivo dessas atividades, destacando os principais detalhes. .

> UR-05 - Como engenheiro, necessito de uma câmera para tirar fotos do que foi feito na obra e envia-las para a IA fazer a analise e salva-la na pasta, assim podendo dar continuidade no projeto.

### Should have

> UR-01 - Como engenheiro, quero poder criar e visualizar um cronograma de projeto, para gerenciar as etapas e prazos do projeto.

> UR-02 - Como engenheiro de obra, desejo ter a capacidade de adicionar comentários e notas às fotos enviadas para o sistema, para fornecer informações adicionais sobre as tarefas.

> UR-03 -  Como usuário, necessito de uma IA para separar arquivos de cada área para ter mobilidade e tempo para trabalhos curto-prazo e longo-prazo.

> UR-04 - O supervisor de obra deve ter a capacidade de revisar e editar as descrições geradas pela inteligência artificial, garantindo a precisão e relevância das informações apresentadas no relatório.

> UR-05 - Como supervisor de obras, quero poder criar novas planilhas com base nas informações e analise da IA sobre a andamento da obra, para melhor tomada de decisão sobre a próxima etapa.

### Could have

> UR-01 - Como engenheiro, quero utilizar um gráfico de Gantt para representar visualmente as atividades do projeto, para uma melhor compreensão e acompanhamento.

> UR-02 - Como gerente de projeto, gostaria de ter a opção de visualizar um resumo das tarefas concluídas e pendentes em um dashboard, para ter uma visão geral do progresso do projeto

> UR-03 - Como usuário, poderia ter uma IA que faria comparações de informações de antigas tarefas e atuais para melhores escolhas. 

> UR-04 - Como gerente de projeto quero receber notificações automáticas sobre a conclusão dos relatórios diários, permitindo uma rápida revisão e aprovação das atividades registradas.

> UR-05 - Como cliente do projeto, acho que poderia ter uma funcionalidade para notificar e enviar fotos dos processos da obra para os clientes, para que possamos ter acesso ao andamento da obra. 

### Would have

> UR-01 - Como engenheiro, quero que a IA me diga quais tarefas faltam para o termino do projeto sem que eu abra o cronograma, para facilitar e automatizar meu trabalho.

> UR-02 - Como supervisor de obra, gostaria de ter a capacidade de definir lembretes e prazos para as tarefas, para garantir o cumprimento dos cronogramas.

> UR-03 - Como usuário, eu gostaria que houvesse uma IA  para notificação de metas batidas por dia e mostrada ao final do mês os dados de tarefas feitas e tarefas não feitas no prazo determinado.

> UR-04 - Os trabalhadores em campo poderia  ter a opção de adicionar comentários adicionais ou notas de voz às imagens enviadas, para fornecer contextos adicionais sobre as atividades realizadas.

> UR-05 - Como supervisor de obras, gostaria que a IA me dissesse quais projetos estão avançados e quais estão em atraso com base nas fotos e informações da obra sem que eu precise visita-la diariamente.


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


|RQF-01-A|Funcionalidade|
|-|-|
|Função| Adicionar Comentários e Notas|
|Descrição| Este requisito permite aos usuários inserir comentários e notas em fotos enviadas para o sistema, fornecendo informações adicionais sobre as tarefas.|
|Entradas| Foto da tarefa, texto do comentário/nota.|
|Origem| Software BuildApp.|
|Saídas| Foto com comentários/notas adicionadas.|
|Destino| Engenheiros de obra e colaboradores da equipe de construção.|
|Ação|  Permitir que os usuários insiram comentários e notas nas fotos durante o envio.|
|Informações necessárias| Foto da tarefa e texto do comentário/nota.|
|Pré-condições| Sistema online e foto da tarefa disponível.|
|Pós-condições| Foto com comentários/notas adicionadas enviada com sucesso.|
|Efeito Colateral| Melhoria na documentação das tarefas e na comunicação entre os membros da equipe.|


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

|RQF-02-A| Dashboard de Resumo de Tarefas|
|-|-|
|Funcão| Este requisito apresenta um resumo visual das tarefas concluídas e pendentes em um dashboard, proporcionando uma visão geral do progresso do projeto.|
|Descrição| Este requisito apresenta um resumo visual das tarefas concluídas e pendentes em um dashboard, proporcionando uma visão geral do progresso do projeto|
|Entradas| Dados das tarefas concluídas e pendentes.|
|Origem| Software BuildApp.|
|Saídas| Resumo visual das tarefas.|
|Destino| Gerentes de projeto e supervisores de obra|
|Ação| Apresentar um resumo visual das tarefas concluídas e pendentes em um dashboard.|
|Informações necessárias| Dados atualizados das tarefas.|
|Pré-condições| Sistema online e dados das tarefas disponíveis.|
|Pós-condições| Dashboard atualizado com o resumo das tarefas.|
|Efeito Colateral| Melhoria na capacidade de acompanhamento do progresso do projeto e na tomada de decisões informadas.|

|RQF-03|Inteligência Artificial|
|-|-|
|Função| Utilizar IA para gerar diário de obra.|
|Descrição| O usuário envia ou faz uma fotografia da tarefa realizada no dia, para que a IA possa analisar e entender a tarefa realizada, assim, gerando um diário de obra e marcando como concluídoa tarefa realizada após aprovaçãodo usuário|
|Entradas| Imagens da obra.|
|Origem| Dispositivo do usuário|
|Saídas| Diário de obra gerado automaticamente.|
|Destino| IA e servidores BuildApp |
|Ação| Analisar as imagens e identificar atividades.|
|Informações necessárias| Imagens de qualidade da obra.|
|Pré-condições| IA treinada e imagens disponíveis.|
|Pós-condições| Diário de obra atualizado com as atividades identificadas.|
|Efeito Colateral| Melhora na velocidade de execução de diários de obra e automatização da tarefa|

|RQF-03-A|Confirmação de Recebimento de Fotos|
|-|-|
|Função| Utilizar IA para gerar diário de obra.|
|Descrição|  Este requisito envia uma notificação imediata de confirmação após o recebimento bem-sucedido das fotos das tarefas, garantindo aos colaboradores que suas contribuições foram registradas pelo sistema.|
|Entradas| Envio de fotos das tarefas.|
|Origem| Dispositivo do usuário|
|Saídas| Notificação de confirmação de recebimento.|
|Destino| Este requisito envia uma notificação imediata de confirmação após o recebimento bem-sucedido das fotos das tarefas, garantindo aos colaboradores que suas contribuições foram registradas pelo sistema.|
|Ação| Enviar uma notificação imediata de confirmação após o recebimento das fotos das tarefas.|
|Informações necessárias| Foto recebida e informações do remetente.|
|Pré-condições| Sistema online e foto recebida.|
|Pós-condições| Notificação de confirmação enviada com sucesso.|
|Efeito Colateral| Aumento da confiança dos colaboradores no sistema e melhoria na comunicação entre a equipe.|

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

|RQF-04-A|Definição de Lembretes e Prazos|
|-|-|
|Função| IA reconhecer tarefas pendentes.|
|Descrição| Este requisito permite aos supervisores definir lembretes e prazos para as tarefas, com opções de notificação para os colaboradores, visando garantir o cumprimento dos cronogramas do projeto.|
|Origem| IA, gráfico de Gantt e cronograma|
|Entradas| Definição de lembretes e prazos para as tarefas.|
|Saídas| Notificações de lembretes e prazos.|
|Destino| Supervisores de obra e colaboradores da equipe de construção.|
|Ação| Permitir que os supervisores definam lembretes e prazos para as tarefas, com opções de notificação para os colaboradores.|
|Informações necessárias| Tarefas a serem lembradas/prazos definidos e lista de colaboradores.|
|Pré-condições| Sistema online e definição de lembretes/prazos.|
|Pós-condições| Lembretes e prazos definidos e notificações enviadas conforme configurado.|
|Efeito Colateral| Melhoria na gestão do tempo e dos recursos, garantindo uma maior eficiência na execução das tarefas.|

### Requisitos Não-Funcionais
> RQNF-01 - A IA deve processar as imagens e gerar o diário de obra em menos de 5 minutos, mesmo para grandes conjuntos de imagens. (Velocidade)

> RQNF-01-A - O sistema deve fornecer uma interface de usuário intuitiva e fácil de usar para adicionar comentários e notas às fotos, garantindo uma experiência positiva para o usuário.


> RQNF-02 - Facilidade de uso: A interface do usuário para criar e visualizar o cronograma e o gráfico de Gantt deve ser intuitiva e de fácil aprendizado para engenheiros de todos os níveis de habilidade. (Facilidade de uso)

> RQNF-02-A - O sistema deve permitir que os usuários personalizem o layout e o conteúdo do dashboard de acordo com suas preferências e necessidades individuais, aumentando a flexibilidade e a usabilidade.


> RQNF-03 - A IA deve ser capaz de reconhecer corretamente pelo menos 90% das atividades nas imagens do diário de obra, para garantir a precisão das informações registradas. (Confiabilidade)

> RQNF-03-A - O sistema deve garantir que a notificação de confirmação seja enviada em menos de 5 segundos após o recebimento das fotos, garantindo uma resposta rápida aos usuários.


> RQNF-04 - O sistema deve ser capaz de lidar com diferentes condições de iluminação e qualidade das imagens da obra, garantindo um desempenho consistente do reconhecimento de atividades pela IA. (Robustez)

> RQNF-04-A - O sistema deve ser capaz de lidar com múltiplos lembretes e prazos definidos pelos supervisores, garantindo uma gestão eficaz do tempo e dos recursos.



## Matriz de rastreabilidade

||UR-01|UR-02|UR-03|UR-04|UR-05|UR-06|UR-07|UR-08|UR-09|UR-10|UR-11|UR-12|UR-13|UR-14|UR-15|UR-16|UR-17|UR-18|UR-19|UR-20|UR-21|UR-22|UR-23|UR-24| 
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|RQF-01|x||||||||||||||||||||||||
|RQF-02||x|||||||||||||||||||||||
|RQF-03|||X||||||||||||||||||||||
|RQF-04||||X|||||||||||||||||||||
|RQF-05|||||||||||||||||||||||||
|RQF-06|||||||||||||||||||||||||
|RQF-07|||||||||||||||||||||||||
|RQF-08|||||||||||||||||||||||||
|RQF-09|||||||||||||||||||||||||
|RQF-10|||||||||||||||||||||||||
|RQF-11|||||||||||||||||||||||||
|RQF-12|||||||||||||||||||||||||
|RQF-13|||||||||||||||||||||||||
|RQF-14|||||||||||||||||||||||||
|RQF-15|||||||||||||||||||||||||
|RQF-16|||||||||||||||||||||||||
|RQF-17|||||||||||||||||||||||||
|RQF-18|||||||||||||||||||||||||
|RQF-19|||||||||||||||||||||||||
|RQF-20|||||||||||||||||||||||||
|RQF-21|||||||||||||||||||||||||
|RQF-22|||||||||||||||||||||||||
|RQF-23|||||||||||||||||||||||||
|RQF-24|||||||||||||||||||||||||
|RQNF-01|X||||||||||||||||||||||||
|RQNF-02||X|||||||||||||||||||||||
|RQNF-03|||X||||||||||||||||||||||
|RQNF-04||||X|||||||||||||||||||||
|RQNF-05|||||||||||||||||||||||||
|RQNF-06|||||||||||||||||||||||||
|RQNF-07|||||||||||||||||||||||||
|RQNF-08|||||||||||||||||||||||||
|RQNF-09|||||||||||||||||||||||||
|RQNF-10|||||||||||||||||||||||||
|RQNF-11|||||||||||||||||||||||||
|RQNF-12|||||||||||||||||||||||||
|RQNF-13|||||||||||||||||||||||||
|RQNF-14|||||||||||||||||||||||||
|RQNF-15|||||||||||||||||||||||||
|RQNF-16|||||||||||||||||||||||||
|RQNF-17|||||||||||||||||||||||||
|RQNF-18|||||||||||||||||||||||||
|RQNF-19|||||||||||||||||||||||||
|RQNF-20|||||||||||||||||||||||||
|RQNF-21|||||||||||||||||||||||||
|RQNF-22|||||||||||||||||||||||||
|RQNF-23|||||||||||||||||||||||||
|RQNF-24|||||||||||||||||||||||||