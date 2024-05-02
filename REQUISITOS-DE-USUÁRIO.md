# Requisitos

##  Requisitos de usuário

###  Must have

> UR-01 - Como engenheiro, quero poder salvar imagens de obras, para registrar o progresso.

> UR-02 - Como colaborador da equipe de construção, desejo receber uma confirmação imediata após o envio das fotos das tarefas, para garantir que foram recebidas pelo sistema.

> UR-03 - Como colaborador quero poder fazer o upload de imagens das atividades diárias, para registrar no diário de obra.

> UR-04 - Como engenheiro, necessito de uma câmera no aplicativo para tirar fotos do que foi feito na obra, para poder enviá-las após para o site.

> UR-05 - Como engenheiro, quero poder gerar o diário de obra, para registrar o progresso.

### Should have

> UR-06 - Como engenheiro, quero poder criar um cronograma de projeto, para gerenciar o projeto.

> UR-07 - Como engenheiro de obra, desejo ter a capacidade de adicionar comentários  às fotos enviadas para o sistema, para fornecer informações adicionais sobre as tarefas.

> UR-08 -  Como usuário, necessito de uma função de separar arquivos de cada área, para ter mobilidade para trabalhos curto-prazo e longo-prazo.

> UR-09 - Como supervisor de obra, desejo ter a capacidade de organizar descrições geradas pela inteligência artificial, para garantir a precisão informações apresentadas no relatório.

> UR-10 - Como supervisor de obras, quero poder gerar novas tabelas com base nas informações da IA sobre o andamento da obra, para melhor tomada de decisão sobre a próxima etapa.

> UR-11 - O sistema deve oferecer diferentes níveis de acesso, permitindo que diferentes usuários, como engenheiros, supervisores e gerentes, tenham permissões específicas de visualização e edição de relatórios.

### Could have

> UR-12 - Como engenheiro, quero utilizar um gráfico de Gantt representando visualmente as atividades do projeto, para uma melhor compreensão e acompanhamento.

> UR-13 - Como gerente de projeto, gostaria de ter a opção de visualizar um resumo das tarefas em um dashboard, para ter uma visão geral do progresso do projeto

> UR-14 - Como usuário, desejo ter uma tabela para fazer comparações de informações de antigas tarefas e atuais, para melhores escolhas. 

> UR-15 - Os usuários devem poder configurar notificações personalizadas, como lembretes para enviar o diário de obra ou alertas sobre a revisão dos relatórios

> UR-16 - Como gerente do projeto, desejo  uma funcionalidade para notificar e enviar fotos dos processos da obra para os donos das obras, para ter visão sobre o andamento da obra. 

> UR-17 - Como usuário, preciso de um tutorial no software que ensine como utilizar os itens fornecidos do site, para que eu possa saber utilizar.

> UR-18 - Como usuário, necessito de uma opção de envio para fazer envio dos diários aos supervisores, para que a tarefa esteja concluída.

> UR-19 - Como supervisor do projeto, desejo ter uma função para organizar as fotos, para maior entendimento de datas e tarefas.


### Would have

> UR-20 - Como engenheiro, quero que o software me informe quais tarefas faltam para o termino do projeto sem que eu abra o cronograma, para facilitar e automatizar meu trabalho.

> UR-21 - Como supervisor de obra, gostaria de ter a capacidade de definir lembretes e prazos para as tarefas, para garantir o cumprimento dos cronogramas.

> UR-22 - Como usuário, eu gostaria que houvesse a notificação de metas batidas por dia, para analisar o desempenho do projeto.

> UR-23 - Os usuários devem ter a capacidade de acessar e revisar relatórios anteriores, possibilitando a análise do progresso das atividades ao longo do tempo

> UR-24 - O sistema deve oferecer suporte a múltiplos idiomas, garantindo que usuários de diferentes regiões ou nacionalidades possam utilizar o site em seu idioma preferido




## Requisitos de sistema

### Requisitos funcionais

|RQF-01|Cronograma|
|-|-|
|Função| Cronograma de Projeto.|
|Descrição| Cronograma de atividades disponibilizando a inclusão de tarefas com suas respectivas datas de entrega e responsáveis.|
|Entradas| Dados do projeto, etapas, prazos.|
|Origem| Software BuildApp.|
|Saídas| Cronograma visualizado pelo usuário.|
|Destino| Aplicativo e site BuildApp.|
|Ação| Criar, visualizar, editar e excluir cronogramas.|
|Pré-condições| Projeto iniciado.|
|Pós-condições| Cronograma atualizado conforme alterações.|
|Efeito Colateral| Maior controle e organização sobre o projeto.|


|RQF-02|Comentários e notas|
|-|-|
|Função| Adicionar comentários e notas|
|Descrição| Este requisito permite aos usuários inserir comentários e notas em fotos enviadas para o sistema, fornecendo informações adicionais sobre as tarefas.|
|Entradas| Foto da tarefa, texto do comentário/nota.|
|Origem| Software BuildApp.|
|Saídas| Foto com comentários/notas adicionadas.|
|Destino| Engenheiros de obra e colaboradores da equipe de construção.|
|Ação|  Permitir que os usuários insiram comentários e notas nas fotos durante o envio.|
|Pré-condições| Sistema online e foto da tarefa disponível.|
|Pós-condições| Foto com comentários/notas adicionadas enviada com sucesso.|
|Efeito Colateral| Melhoria na documentação das tarefas e na comunicação entre os membros da equipe.|


|RQF-03|Gráfico de Gantt|
|-|-|
|Funcão| Gráfico de Gantt para auxiliar nas tarefas.|
|Descrição| Gráfico de Gantt para melhor entendimento de responsabilidade e tarefas do projeto.|
|Entradas| Dados do projeto, atividades, prazos.|
|Origem| Software BuildApp.|
|Saídas| Gráfico de Gantt visualizado pelo usuário.|
|Destino| Aplicativo e site BuildApp.|
|Ação| Representar visualmente as atividades do projeto.|
|Pré-condições| Projeto iniciado.|
|Pós-condições| Gráfico de Gantt atualizado conforme alterações.|
|Efeito Colateral| Melhora na rastreabilidade de responsáveis por tarefas, prazos e organização do projeto.|

|RQF-04| Dashboard de Resumo de Tarefas|
|-|-|
|Funcão| Este requisito apresenta um resumo visual das tarefas concluídas e pendentes em um dashboard, proporcionando uma visão geral do progresso do projeto.|
|Descrição| Este requisito apresenta um resumo visual das tarefas concluídas e pendentes em um dashboard, proporcionando uma visão geral do progresso do projeto|
|Entradas| Dados das tarefas concluídas e pendentes.|
|Origem| Software BuildApp.|
|Saídas| Resumo visual das tarefas.|
|Destino| Gerentes de projeto e supervisores de obra|
|Ação| Apresentar um resumo visual das tarefas concluídas e pendentes em um dashboard.|
|Pré-condições| Sistema online e dados das tarefas disponíveis.|
|Pós-condições| Dashboard atualizado com o resumo das tarefas.|
|Efeito Colateral| Melhoria na capacidade de acompanhamento do progresso do projeto e na tomada de decisões informadas.|

|RQF-05|Diário de obra|
|-|-|
|Função| Realizar um diário de obra.|
|Descrição| O usuário envia ou faz uma fotografia da tarefa realizada no dia, para que a IA possa analisar e entender a tarefa realizada, assim, gerando um diário de obra e marcando como concluído a tarefa realizada após aprovação do usuário|
|Entradas| Imagens da obra.|
|Origem| Dispositivo do usuário|
|Saídas| Diário de obra gerado automaticamente.|
|Destino| IA e servidores BuildApp |
|Ação| Analisar as imagens e identificar atividades.|
|Pré-condições| IA treinada e imagens disponíveis.|
|Pós-condições| Diário de obra atualizado com as atividades identificadas.|
|Efeito Colateral| Melhora na velocidade de execução de diários de obra e automatização da tarefa|

|RQF-06|Confirmação de Recebimento de Fotos|
|-|-|
|Função| Utilizar IA para gerar diário de obra.|
|Descrição|  Este requisito envia uma notificação imediata de confirmação após o recebimento bem-sucedido das fotos das tarefas, garantindo aos colaboradores que suas contribuições foram registradas pelo sistema.|
|Entradas| Envio de fotos das tarefas.|
|Origem| Dispositivo do usuário|
|Saídas| Notificação de confirmação de recebimento.|
|Destino| Este requisito envia uma notificação imediata de confirmação após o recebimento bem-sucedido das fotos das tarefas, garantindo aos colaboradores que suas contribuições foram registradas pelo sistema.|
|Ação| Enviar uma notificação imediata de confirmação após o recebimento das fotos das tarefas.|
|Pré-condições| Sistema online e foto recebida.|
|Pós-condições| Notificação de confirmação enviada com sucesso.|
|Efeito Colateral| Aumento da confiança dos colaboradores no sistema e melhoria na comunicação entre a equipe.|

|RQF-07|Tarefas Pendentes|
|-|-|
|Função| IA reconhecer tarefas pendentes.|
|Descrição| A IA checa cronograma e gráfico de Gantt para ver se há alguma atividade pendente, caso houver, notifica o usuário.|
|Origem| IA, gráfico de Gantt e cronograma|
|Entradas| Informações do gráfico de Gantt e cronograma.|
|Saídas| Atividades pendentes em ambos.|
|Destino| Usuário|
|Ação| Reconhecer e classificar automaticamente as atividades pendentes para o termino do projeto.|
|Pré-condições| IA treinada e cronograma/gráfico montado.|
|Pós-condições| Atividades reconhecidas e informadas ao usuário.|
|Efeito Colateral| Ajuda na compreensão das tarefas pendentes para o término do projeto.|

|RQF-08|Definição de Lembretes e Prazos|
|-|-|
|Função| IA reconhecer tarefas pendentes.|
|Descrição| Este requisito permite aos supervisores definir lembretes e prazos para as tarefas, com opções de notificação para os colaboradores, visando garantir o cumprimento dos cronogramas do projeto.|
|Origem| IA, gráfico de Gantt e cronograma|
|Entradas| Definição de lembretes e prazos para as tarefas.|
|Saídas| Notificações de lembretes e prazos.|
|Destino| Supervisores de obra e colaboradores da equipe de construção.|
|Ação| Permitir que os supervisores definam lembretes e prazos para as tarefas, com opções de notificação para os colaboradores.|
|Pré-condições| Sistema online e definição de lembretes/prazos.|
|Pós-condições| Lembretes e prazos definidos e notificações enviadas conforme configurado.|
|Efeito Colateral| Melhoria na gestão do tempo e dos recursos, garantindo uma maior eficiência na execução das tarefas.|

|RQF-09|Câmera|
|-|-|
|Função| Tirar foto da etapa realizada|
|Descrição| Tira a foto de uma determinada etapa concluída na obra|
|Entradas| Registro da etapa realizada na obra.|
|Origem| Dispositivo do usuário.|
|Saídas| Foto enviada para a IA analisar.|
|Destino| Diário de obra.|
|Ação| Tirar foto|
|Pré-condição| Permitir acesso a câmera.|
|Pós-condição| Enviar a foto para IA fazer a análise.|
|Efeitos Colaterais| Nenhum.|

|RQF-10|Tabela de Andamento|
|-|-|
|Função| Informar andamento da obra|
|Descrição| Tabela gerada pela IA com informações da obra para melhor tomada de decisões futuras.|
|Entradas| Informações sobre atual estado da obra.|
|Origem| Informações sobre o andamento da obra fornecidas pela  IA.|
|Saídas| Tabela pronta para visualização.|
|Destino| Arquivos do supervisor.|
|Ação| Criar, conferir estado da obra, conferir analise da IA sobre a obra, editar.|
|Pré-condição| Analise e informações da IA sobre a obra feita.|
|Pós-condição| Tabela concluída e decisões sobre próximas etapas criadas.|
|Efeitos Colaterais| Terá de ser constantemente atualizada conforme o andamento da obra, oque tomará tempo.|

|RQF-11|Chat com o dono da obra|
|-|-|
|Função| Informar o atual estado da obra, tirar a foto e envia-la ao dono da obra.|
|Descrição| Envio de fotos e informações da obra para o dono da obra, assim mantendo o mesmo informado sobre o andamento da obra.|
|Entradas| Informações geradas pela IA, acesso as fotos retiradas anteriormente.|
|Origem| Informações da IA e fotos salvas.|
|Saídas| Foto enviada ao dono da obra.|
|Destino| Dono da obra|
|Ação| Tirar a foto, enviar pra IA fazer analise, enviar para o dono da obra.|
|Pré-condição| Foto já analisada pela IA.|
|Pós-condição| Acesso do dono da obra ao andamento da obra.|
|Efeitos Colaterais| Nenhum.|

|RQF-12|Notificação do andamento|
|-|-|
|Função| Notificar e descrever andamento da obra.|
|Descrição| A IA com base em diários de obra já gerados e fotos, irá notificar e descrever o andamento da obra para o supervisor analisar e definir os próximos passos.|
|Entradas| Diários de obra e imagens.|
|Origem| IA|
|Saídas| Atual etapa da obra, etapa em atraso, etapa avançada.|
|Destino| Tabela de andamento de obras do supervisor, arquivos do mesmo.|
|Ação| Consultar a IA sobre o andamento dos projetos.|
|Pré-condição| Analise da IA feita e projetos em andamento.|
|Pós-condição| Supervisão realizada de forma mais eficiente|
|Efeitos Colaterais| No processo de recolher todas as informações para enviar ao supervisor a IA ficara indisponível por alguns segundos no servidor do cliente.|

|RQF-13|Plano de Assinatura|
|-|-|
|Função| Plano Corporativo|
|Descrição| Acesso às funcionalidades essenciais do software|
|Entradas| Nome de usuário, senha|
|Origem| Software BuildApp|
|Saídas| Interface do usuário, dados básicos|
|Destino| Sistema de banco de dados|
|Ação| Login do usuário|
|Pré-condição| Registro válido no sistema|
|Pós-condição| Acesso autorizado ao sistema|
|Efeitos Colaterais| Possíveis taxas adicionais por uso avançado|

|RQF-14| Tutorial Software/Site|
|-|-|
|Função| Descreva a função geral do software e do site|
|Descrição| Fornece uma descrição detalhada de cada item fornecido no site/software|
|Entradas| Liste quais informações ou ações o usuário precisa fornecer para usar cada item|
|Origem| Software BuildApp|
|Saídas| Software BuildApp|
|Destino| Descreve onde as informações ou ações inseridas pelos usuários serão armazenadas ou para onde serão direcionadas dentro do software|
|Ação| Descreve passo a passo como os usuários devem interagir com cada item|
|Pré-condição| Conexão à internet e acesso ao software|
|Pós-condição| Conseguirá dar play no video tutorial|
|Efeitos Colaterais| Aumento da eficiência no gerenciamento de tarefas|

|RQF-15| Diário de envio para supervisão|
|-|-|
|Função| Permitir que o usuário envie os diários aos supervisores|
|Descrição| Envio de diários aos supervisores no software|
|Entradas| Acesso ao software|
|Origem| Software BuildApp|
|Saídas| Confirmação de envio, notificações aos supervisores|
|Destino| Supervisores designados|
|Ação| Selecionar diários, escolher supervisores, enviar diários|
|Pré-condição| Diários prontos, permissões adequadas, conexão com o software|
|Pós-condição| Diários enviados corretamente, supervisores notificados|
|Efeitos Colaterais| Melhoria na comunicação e eficiência operacional|

|RQF-16|Organizador de fotos|
|-|-|
|Função| Permitir que o supervisor do projeto organize fotos para melhor entendimento das datas e tarefas|
|Descrição| O Supervisor do projeto conseguirá organizar melhor as fotos para sua equipe.|
|Entradas| Software BuildApp|
|Origem| Software BuildApp|
|Saídas| Fotos organizadas por data ou tarefa, melhor compreensão visual das atividades|
|Destino| Todos os membros da equipe do projeto|
|Ação| Acessar a opção de organização de fotos, criar categorias ou pastas, mover fotos para categorias correspondentes|
|Pré-condição| Acesso  internet e licença do software.|
|Pós-condição| Fotos organizadas conforme necessidade do projeto, melhor compreensão das datas e tarefas|
|Efeitos Colaterais| Melhoria na visualização e entendimento do cronograma do projeto, facilitando a comunicação e o acompanhamento da equipe|

|RQF-17|Arquivos Separados|
|-|-|
|Função|A IA separa arquivos de diferentes áreas|
|Descrição|A configuração da IA será deslocar arquivos identificados paracada área|
|Entradas|Ficará em cada pasta cada arquivo para tarefa|
|Origem|A IA separa os arquivos|
|Saídas|Poderá achar os arquivos em suas devidas categorias|
|Destino|Usuário do App|
|Ação|A IA terá a função de separar os arquivos em cada pasta de sua categoria para facilitar a diferença dos arquivos|
|Pré-condição|Atividades separadas e salvas em suas respectivas pastas|
|Pós-condição|Atividades de Curto e Longo prazo feitas|
|Efeitos Colaterais|Se o usuário mudar o arquivo de lugar, a IA não retornará o arquivo para olugar exato.|

|RQF-18|Ensino do sistema|
|-|-|
|Função|O sistema ensinará como funciona o app|
|Descrição|O sistema deixará uma IA para dar u m tutorial de cada item|
|Entradas|Mostrará como funciona cada funcionalidade dos itens|
|Origem|Sistema|
|Saídas|Após o tutorial, o uso será normal do sistema|
|Destino|Cliente novo do BuildApp|
|Ação|Após o cliente cadastrar no site, a IA automaticamente será ativada para mostrar cada item e como funciona manualmente|
|Pré-condição|A IA ensinará ao começo do login para conta sem e com plano|
|Pós-condição|O sistema terá uma opção de tutorial caso o necessário |
|Efeitos Colaterais|Para contas sem plano, será feito manualmente|

|RQF-19|Metas Batidas|
|-|-|
|Função|A IA avisará sobre o meta ao final do dia|
|Descrição|A IA manda uma notificação para o Superior para mostrar o desempenho|
|Entradas|Atividades do dia concluído de cada funcionário|
|Origem|Sistema|
|Saídas|Após o numero batido, será programado um novo ao dia seguinte|
|Destino|Gerente da empresa|
|Ação|A IA mostrará no sistema o meta de cada dia, e mostrando dados para possível melhoramento na empresa|
|Pré-condição|Inicio do dia terá novas atividades para concluir o meta|
|Pós-condição|Final do dia será fechado o possível meta|
|Efeitos Colaterais|Caso o meta não seja completo, ainda será salvo para análise.|

|RQF-20|Arquivos Salvos|
|-|-|
|Função|A IA salvar automaticamente os arquivos|
|Descrição|Se a tarefa for feita, a IA salvará os arquivos no dispositivo usado|
|Entradas|Arquivos feitos salvos no Pc/Celular|
|Origem|Salvamento de arquivos|
|Saídas|Poderá visualizar os arquivos futuramente|
|Destino|Cliente do App|
|Ação|Quando o usuário concluir o serviço, a IA salvará numa pasta dentro do dispositivo|
|Pré-condição|Concluir a atividade para ocorrer o download da IA|
|Pós-condição|Arquivo salvo pela IA e guardado na pasta do dispositivo para futuros eventos|
|Efeitos Colaterais|Caso o item seja excluído pelo usuário, A IA não conseguirá restaurar|

|RQF-21|Auditoria de Acessos Multinível|
|-|-|
|Função|Garantir a segurança e rastreabilidade das operações realizadas por diferentes níveis de usuários|
|Descrição|O sistema deve manter registros detalhados de todos os acessos e manipulações de informações, garantindo a rastreabilidade e segurança das operações realizadas por diferentes níveis de usuários|
|Entradas|Ações de acesso e manipulação de dados realizadas pelos usuários|
|Origem|Software BuildApp|
|Saídas|Registros de auditoria detalhados para análise de segurança|
|Destino|Diferentes níveis de usuários|
|Ação|Monitoramento contínuo das atividades dos usuários e registro de eventos relevantes|
|Pré-condição|Definição clara dos níveis de acesso e permissões dos usuários|
|Pós-condição|Disponibilidade dos registros de auditoria para fins de segurança e conformidade|
|Efeitos Colaterais|Aumento do volume de dados armazenados|

|RQF-22|Suporte Multilíngue Integrado|
|-|-|
|Função|Permitir que o sistema ofereça suporte a múltiplos idiomas, possibilitando que os usuários escolham o idioma de sua preferência para interagir com a plataforma|
|Descrição|O sistema deve oferecer suporte integrado a múltiplos idiomas, permitindo que os usuários escolham o idioma preferido para interação com a plataforma, garantindo assim uma experiência personalizada e inclusiva|
|Entradas|Seleção do idioma preferido pelos usuários|
|Origem|Necessidade dos usuários|
|Saídas|Interface e conteúdo apresentados no idioma selecionado pelo usuário|
|Destino|Software BuildApp|
|Ação|Adaptação dinâmica da interface e conteúdo do sistema com base no idioma escolhido|
|Pré-condição|Disponibilidade de traduções adequadas para os idiomas suportados|
|Pós-condição|Experiência consistente e acessível em diferentes idiomas para os usuários|
|Efeitos Colaterais|O aumento da complexidade do desenvolvimento e manutenção da plataforma, devido à necessidade de gerenciar e atualizar as traduções para cada idioma suportado|

|RQF-23|Arquivamento Histórico Escalável|
|-|-|
|Função|Garantir que o sistema tenha a capacidade de armazenar de forma eficiente e segura um grande volume de dados históricos, como relatórios passados, permitindo o acesso rápido e organizado a essas informações|
|Descrição|O sistema deve possuir capacidade de armazenamento escalável para garantir o arquivamento eficiente e seguro dos relatórios históricos, permitindo o acesso rápido e organizado às informações passadas|
|Entradas|Volume crescente de dados históricos a serem arquivados|
|Origem|Necessidade de garantir que o sistema seja capaz de lidar com o crescente volume de dados históricos a serem arquivados|
|Saídas|Acesso rápido aos relatórios históricos armazenados|
|Destino|Software BuildApp|
|Ação|Implementação de estratégias de arquivamento eficiente e indexação dos dados históricos|
|Pré-condição|Definição de políticas claras de retenção e arquivamento de dados históricos|
|Pós-condição|Disponibilidade contínua dos relatórios históricos para consulta e análise|
|Efeitos Colaterais|Necessidade de expandir a capacidade de armazenamento conforme o volume de dados históricos cresce|

|RQF-24|Sistema de Notificações Personalizadas Eficientes|
|-|-|
|Função|Proporcionar uma experiência de comunicação mais eficaz e personalizada para os usuários do sistema|
|Descrição|O sistema deve permitir a configuração e entrega eficiente de notificações personalizadas aos usuários, levando em consideração suas preferências individuais e garantindo que as mensagens sejam entregues no momento adequado, contribuindo assim para uma comunicação eficaz|
|Entradas|Preferências individuais dos usuários em relação às notificações|
|Origem|Demanda por uma comunicação mais eficaz e personalizada com os usuários da plataforma|
|Saídas|Entrega oportuna e personalizada das notificações aos destinatários|
|Destino|Software BuildApp|
|Ação|Personalização das mensagens com base nas configurações individuais dos usuários e agendamento eficiente das notificações|
|Pré-condição|Registro preciso das preferências individuais dos usuários em relação às notificações|
|Pós-condição|Recebimento confiável e relevante das notificações pelos destinatários|
|Efeitos Colaterais|O excesso de notificações personalizadas pode levar à fadiga do usuário ou até mesmo à perda de interesse na plataforma|

### Requisitos Não-Funcionais
> RQNF-01 - A IA deve processar as imagens e gerar o diário de obra em menos de 5 minutos. (Velocidade)

> RQNF-02 - O sistema deve fornecer uma interface de usuário com ícones grandes para ser de fácil visualização, para uma experiência positiva para o usuário. (Facilidade de uso)

> RQNF-03 - A interface para criar e visualizar o cronograma e o gráfico de Gantt deve ter botões com significados únicos para facilitar o entendimento do uso. (Facilidade de uso)

> RQNF-04 - O sistema deve permitir que os usuários escolham preferências e necessidades individuais, para aumentar a flexibilidade e usabilidade. (Facilidade de uso)

> RQNF-05 - A IA deve ser capaz de reconhecer corretamente pelo menos 90% das atividades nas imagens do diário de obra, para garantir a precisão das informações registradas. (Confiabilidade)

> RQNF-06 - O sistema deve garantir que a notificação de confirmação seja enviada em menos de 5 segundos após o recebimento das fotos, para poupar tempo. (Velocidade)

> RQNF-07 - O sistema deve ser capaz de lidar com diferentes condições de iluminação e qualidade das imagens da obra, para um melhor diário de obra. (Robustez)

> RQNF-08 - O sistema deve ser capaz de lidar com múltiplos lembretes e prazos definidos pelos supervisores, garantindo uma gestão eficaz do tempo. (Robustez)

> RQNF-09 - A câmera deve ter uma boa resolução para capturar imagens claras e detalhadas do progresso da obra. (Confiabilidade)

> RQNF-10 - O sistema deve fornecer as informações e análise da obra diretamente para a tabela em até 30 segundos. (Velocidade) 

> RQNF-11 - Os diários de obra devem ter o tamanho máximo de 200MB. (Tamanho)

> RQNF-12 - Após a análise a IA deve informar qual obra está em atraso ou avançada em até 10 segundos. (Velocidade)

> RQNF-13 - O tempo de resposta da IA avisar sobre tarefas do dia será no momento em que o login for feito para não ocorrer nenhum problema (Velocidade)

> RQNF-14 - O sistema receberá atualizações para evitar bugs e erros e não atrapalhar a experiência.  (Confiabilidade)

> RQNF-15 - O serviço seria disponível para sistemas operacionais (Windows, MacOS, Android, IOS, etc...) (Portabilidade) 

> RQNF-16 - O serviço de suporte ficaria 24/7 online para atender usuários que precisassem de ajuda nos serviços. (Confiabilidade)

> RQNF-17 -  O sistema deve ser capaz de reconhecer automaticamente e classificar fotos com base em critérios como data, localização geográfica, pessoas identificadas e conteúdo visual, para facilitar a organização e a busca de imagens. (Automatização)

> RQNF-18 - O sistema deve ser acessível para pessoas com deficiências visuais, auditivas e motoras, seguindo as diretrizes de acessibilidade WCAG 2.1, para proporcionar uma experiência inclusiva. (Acessibilidade)

> RQNF-19 - O sistema deve oferecer opções de planos flexíveis e personalizáveis, permitindo aos usuários escolherem recursos e serviços de acordo com suas necessidades e orçamento. (Flexibilidade)

> RQNF-20 - O sistema deve garantir que as atualizações de status e notificações de envio sejam entregues aos supervisores e partes interessadas em menos de 1 minuto após a submissão dos relatórios, para manter a comunicação eficiente e oportuna. (Eficiência de Comunicação)

> RQNF-21 - Devido ao acesso multinível, o sistema deve implementar medidas de segurança robustas para garantir que apenas usuários autorizados possam acessar e manipular as informações, mantendo a integridade dos dados sensíveis

> RQNF-22 - Para garantir uma experiência consistente em diferentes idiomas, o sistema deve ser capaz de processar e apresentar informações de forma eficiente, independentemente do idioma selecionado pelo usuário

> RQNF-23 - Considerando a necessidade de visualização histórica dos relatórios, o sistema deve ser capaz de lidar com o crescimento contínuo de dados ao longo do tempo, garantindo que a performance não seja comprometida com o acúmulo de informações

> RQNF-24 - As notificações personalizadas devem ser entregues de forma eficaz e oportuna, independentemente da quantidade de usuários e das configurações individuais, garantindo que os alertas sejam úteis e confiáveis para os destinatários


## Matriz de rastreabilidade

||UR-01|UR-02|UR-03|UR-04|UR-05|UR-06|UR-07|UR-08|UR-09|UR-10|UR-11|UR-12|UR-13|UR-14|UR-15|UR-16|UR-17|UR-18|UR-19|UR-20|UR-21|UR-22|UR-23|UR-24| 
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|RQF-01||||||X|||||||||||||||||||
|RQF-02|||||||X||||||||||||||||||
|RQF-03||||||||||||X|||||||||||||
|RQF-04|||||||||||||X||||||||||||
|RQF-05|||||X||||||||||||||||||||
|RQF-06||X|||||||||||||||||||||||
|RQF-07||||||||||||||||||||X|||||
|RQF-08|||||||||||||||||||||X||||
|RQF-09||||X|||||||||||||||||||||
|RQF-10||||||||||||||||||||||||X|
|RQF-11||||||||||||||||X|||||||||
|RQF-12||||||||||||||||||||||X|||
|RQF-13|||||||||||X||||||||||||||
|RQF-14|||||||||||||||||X||||||||
|RQF-15||||||||||||||||||X|||||||
|RQF-16|||||||||||||||||||X||||||
|RQF-17||||||||X|||||||||||||||||
|RQF-18|||||||||||||||||X||||||||
|RQF-19||||||||||||||||||||||X|||
|RQF-20||||||||||||||X|||||||||||
|RQF-21|||||||||||X||||||||||||||
|RQF-22|||||||||||||||X||||||||||
|RQF-23|||||||||||||||||||||||X||
|RQF-24||||||||||||||||||||||||X|
|RQNF-01|||||||||||||||||||||||||
|RQNF-02||X|||||||||||||||||||||||
|RQNF-03||||||X|||||||||||||||||||
|RQNF-04|||||||||||||X||||||||||||
|RQNF-05|X||||||||||||||||||||||||
|RQNF-06||||||X|||||||||||||||||||
|RQNF-07|||||||||||||X||||||||||||
|RQNF-08||||||||X|||||||||||||||||
|RQNF-09|||||||||X||||||||||||||||
|RQNF-10||||||||||X|||||||||||||||
|RQNF-11||||||||||||||||X|||||||||
|RQNF-12||||||||||||||||||||||X|||
|RQNF-13||||||||||||||X|||||||||||
|RQNF-14|||||X||||||||||||||||||||
|RQNF-15|||||||||||||||||X||||||||
|RQNF-16||||||||X|||||||||||||||||
|RQNF-17||||||||||||||||||X|||||||
|RQNF-18|||||||||||||||||X||||||||
|RQNF-19|||||||||||X||||||||||||||
|RQNF-20|||||||||||||||||||X||||||
|RQNF-21|||||||||||X||||||||||||||
|RQNF-22|||||||||||||||X||||||||||
|RQNF-23|||||||||||||||||||||||X||
|RQNF-24||||||||||||||||||||||||X|