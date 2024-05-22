# Requisitos funcionais
> * Requisito A.1: O sistema irá permitir que o usuário possa fazer um cronograma para controle de atividade a serem feitas, desde que tenham atividades que o mesmo irá colocar no sistema para ser a base desse cronograma

> * Requisito A.2: O usuário deverá poder separar os arquivos em áreas específicas dentro do software para melhor organização, desde que estas áreas tenham sido criadas e tenha arquivos para separar por tarefa.

> * Requisito A.3: Permitir que os usuários adicionem comentários e notas às fotos enviadas para o sistema, melhorando a documentação das tarefas e a comunicação entre os membros da equipe.

> * Requisito A.4: O sistema permitirá que o usuário selecione o plano de assinatura que melhor se adapte às suas necessidades. Após a assinatura, o usuário terá acesso a todas as funcionalidades disponíveis no plano escolhido dentro do aplicativo BuildApp.

> * Requisito A.5: O sistema deve permitir que o usuário faça o diário de obra e selecione imagens para realizar o mesmo, possui a função automática onde a IA irá fazer o diário de obra apenas utilizando as informações da imagem enviada.

> * Requisito A.6: O sistema deve permitir que o usuário tenha o Dashboard de resumo de tarefas.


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

|UC-004|Assinar Planos|
|-|-|
|Requisitos Relacionados| Requisito A.4 |
|Descrição Detalhada| Quem contratar os serviços do software BuildApp terá três opções de assinatura e poderá escolher a que melhor se adapta às suas necessidades, definindo as funções que irá utilizar.|
|Pré-Condições| Entrar no site/app da BuildPro.|
|Pós-Condição de Sucesso| O usuário estará apto para utilizar os recursos do BuildApp.|
|Pós-Condição de Falha| O usuário terá o seu acesso negado na plataforma do BuildApp.|
|Atores Principais| Clientes|
|Atores Secundários| Equipe de Suporte ao cliente.|
|Gatilho| Necessidade de um software de Gestão de Tarefas.|
|Casos Incluídos| Nenhum.|

|UC-005|Upload de imagens no Diário de Obra|
|-|-|
|Requisitos Relacionados| Requisito A.5 |
|Descrição Detalhada| O sistema deve permitir que o usuário faça o diário de obra e selecione imagens para realizar o mesmo, possui a função automática onde a IA irá fazer o diário de obra apenas utilizando as informações da imagem enviada.|
|Pré-Condições| O colaborador deve estar autenticado no sistema - Deve possuir  as fotos da atividade.|
|Pós-Condição de Sucesso| A imagem é devidamente carregada e registrada no diário de obra.|
|Pós-Condição de Falha| A imagem não é carregada ou registrada corretamente no diário de obra.|
|Atores Principais| Usuário.|
|Atores Secundários| IA.|
|Gatilho| Necessidade do colaborador de registrar visualmente uma atividade no diário de obra.|
|Casos Incluídos| Nenhum.|

|UC-005|Upload de imagens no Diário de Obra|
|-|-|
|Requisitos Relacionados| Requisito A.6 |
|Descrição Detalhada| Iria servir para tirar foto da etapa concluída sendo enviada para IA analisar, assim facilitando o diário de obras.|
|Pré-Condições| Etapa ser concluída e acesso à câmera liberado para que o colaborador possa tirar a foto.|
|Pós-Condição de Sucesso| A Foto tirada e enviada para IA.|
|Pós-Condição de Falha| Após a análise a IA não aceitar a foto da etapa concluída.|
|Atores Principais| Usuário.|
|Atores Secundários| IA.|
|Gatilho| Tirar a foto.|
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

**UC-004: Assinar Planos**

| Passo | Ação |
|-|-|
| 1 | O cliente acessa a plataforma.|
| 2 | Escolhe o plano que melhor o atende.|
| 3 | Faz o pagamento do plano que escolheu.|
| 4 | Assiste o tutorial de como utilizar a plataforma.|
| 5 | O Sistema está pronto para uso e com os acessos definidos pelo plano escolhido.|

**UC-005: Upload de Imagens no Diário de Obra**

| Passo | Ação |
|-|-|
| 1 | O colaborador acessa a funcionalidade de upload de imagens no diário de obra.|
| 2 | O sistema exibe a interface para seleção de imagens.|
| 3 | O colaborador seleciona a imagem desejada em seu dispositivo.|
| 4 | O sistema verifica se a imagem selecionada está em um formato suportado.|
| 5 | O colaborador confirma a seleção da imagem.|
| 6 | O sistema faz o upload da imagem para o servidor.|
| 7 | O sistema associa a imagem ao registro correspondente no diário de obra.|

**UC-006: Dashboard de Resumo de Tarefas**

| Passo | Ação |
|-|-|
| 1 | Colaborador finalizar a etapa da obra.|
| 2 | Permitir acesso a câmera.|
| 3 | Tirar a foto da etapa concluída.|
| 4 | Enviar para IA.|
| 5 | IA irá analisar a imagem.|
| 6 | IA irá envia a imagem para a pasta que corresponde ao diário de obras.|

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

**UC-004: Assinar planos.**
| Passo | Ação |
|-|-|
| 3.1 | Problemas no Pagamento.|
| 3.2 | Cliente recebe uma notificação sobre a falha no pagamento.|
| 3.3 | Efetua o pagamento novamente.|
| 4.1 | Necessidade de Treinamento Adicional|
| 4.2 | Cliente contata o suporte para receber treinamento especial.| 

**UC-005: Upload de Imagens no Diário de Obra**
| Passo | Ação |
|-|-|
| 1.1 | O colaborador acessa a funcionalidade de upload de imagens no diário de obra.|
| 2.1 | O sistema exibe a interface para seleção de imagens.|
| 3.1 | O colaborador seleciona a imagem desejada em seu dispositivo.|
| 4.1 | O sistema verifica se a imagem selecionada está em um formato suportado.|
| 4.2 | Se a imagem não estiver em um formato suportado, o sistema exibe uma mensagem de erro.| 
| 4.3 | O colaborador pode selecionar outra imagem ou cancelar o processo de upload.| 
| 5.1 | O colaborador confirma a seleção da imagem.| 
| 6.1 | O sistema faz o upload da imagem para o servidor.| 
| 6.2 | Se houver uma interrupção na conexão durante o upload, o sistema exibe uma mensagem de erro e permite ao colaborador tentar novamente.| 
| 7.1 | O sistema tenta associar a imagem ao registro correspondente no diário de obra.|
| 7.2 | Se houver algum problema na associação da imagem, o sistema exibe uma mensagem de erro e registra a falha.| 
| 7.3 | O colaborador pode tentar associar a imagem novamente ou reportar o problema ao administrador.|  
| 8.1 | O sistema informa ao colaborador que o upload foi concluído com sucesso e a imagem está disponível no diário de obra.|  

**UC-006: Dashboard de Resumo de Tarefas**
| Passo | Ação |
|-|-|
| 2.1 | Câmera negar tentativa de acesso.|
| 2.2 | Colaborador entrará em contato com o suporte que irá lhe auxiliar a realizar o desbloqueio da camêra para o BuildApp.|
| 3.1 | Colaborador não tirar a foto da etapa.|
| 3.2 | Aplicativo enviará uma notificação sobre a falta da foto.|
| 4.1 | Colaborador erra o destino da foto.|
| 4.2 | Receberá uma mensagem de erro e informando onde o colaborador deve enviar a foto.|
| 5.1 | IA não aceita a foto.| 
| 5.2 | IA descarta a imagem e solicita outra.| 




# Diagrama de Casos de Uso

![Blank diagram (6)](https://github.com/ceborba/analise-e-projeto-de-sistemas/assets/168678938/3af9ce49-1b43-4052-9c00-7129148cbced)





