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
|Funcionalidade| Cronograma de Projeto.|
|Entradas| Dados do projeto, etapas, prazos.|
|Saídas| Cronograma visualizado pelo usuário.|
|Ação| Criar, visualizar, editar e excluir cronogramas.|
|Informações necessárias| Detalhes do projeto e suas atividades.|
|Pré-condições| Projeto iniciado.|
|Pós-condições| Cronograma atualizado conforme alterações.|

|RQF-02|Gráfico de Gantt|
|-|-|
|Funcionalidade| Gráfico de Gantt para auxiliar nas tarefas.|
|Entradas| Dados do projeto, atividades, prazos.|
|Saídas| Gráfico de Gantt visualizado pelo usuário.|
|Ação| Representar visualmente as atividades do projeto.|
|Informações necessárias| Detalhes do projeto e suas atividades.|
|Pré-condições| Projeto iniciado.|
|Pós-condições| Gráfico de Gantt atualizado conforme alterações.|

|RQF-03|Inteligência Artificial|
|-|-|
|Funcionalidade| IA para Diário de Obra.|
|Entradas| Imagens da obra.|
|Saídas| Diário de obra gerado automaticamente.|
|Ação| Analisar as imagens e identificar atividades.|
|Informações necessárias| Imagens de qualidade da obra.|
|Pré-condições| IA treinada e imagens disponíveis.|
|Pós-condições| Diário de obra atualizado com as atividades identificadas.|

|RQF-04|Tarefas Pendentes|
|-|-|
|Funcionalidade| IA reconhecer tarefas pendentes.|
|Entradas| Informações do gráfico de Gantt e cronograma.|
|Saídas| Atividades pendentes em ambos.|
|Ação| Reconhecer e classificar automaticamente as atividades pendentes para o termino do projeto.|
|Informações necessárias| Solicitar para a IA que verifique as atividades pendentes.|
|Pré-condições| IA treinada e cronograma/gráfico montado.|
|Pós-condições| Atividades reconhecidas e informadas ao usuário.|

### Requisitos Não-Funcionais
> RQNF-01 - A IA deve processar as imagens e gerar o diário de obra em menos de 5 minutos, mesmo para grandes conjuntos de imagens. (Velocidade)

> RQNF-02 - Facilidade de uso: A interface do usuário para criar e visualizar o cronograma e o gráfico de Gantt deve ser intuitiva e de fácil aprendizado para engenheiros de todos os níveis de habilidade. (Facilidade de uso)

> RQNF-03 - A IA deve ser capaz de reconhecer corretamente pelo menos 90% das atividades nas imagens do diário de obra, para garantir a precisão das informações registradas. (Confiabilidade)

> RQNF-04 - O sistema deve ser capaz de lidar com diferentes condições de iluminação e qualidade das imagens da obra, garantindo um desempenho consistente do reconhecimento de atividades pela IA. (Robustez)