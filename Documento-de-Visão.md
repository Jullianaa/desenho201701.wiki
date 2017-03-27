Data|Versão|Descrição|Autor
-----|------|---------|-------
18/03/2017|1.0|Criação do documento|Julliana Almeida|
18/03/2017|1.1|Visão geral da solução|Thiago Felix|
20/03/2017|1.2|Inclusão de outros tópicos|Stefânia Bezerra|
20/03/2017|1.3|Descrição dos _Stakeholders_|Thiago Felix|
25/03/2017|1.4|Grandes mudanças - Sincronização com o modelo do drive|Matheus Oliveira|
### 1. Introdução
O propósito deste documento é estabelecer uma visão geral sobre o sistema NãoBombei, definindo suas necessidades e características gerais, baseadas nas necessidades dos usuários finais, suas causas e como o sistema as solucionará. 

#### 1.1. Propósito
O propósito deste documento é coletar, analisar e definir as necessidades e características, utilizando uma visão de alto-nível, do sistema Não Bombei. Aqui estarão presentes as necessidades dos stakeholders e dos usuários do sistema, além do porquê da solução e porque essas necessidades existem.

#### 1.2. Escopo
O documento está limitado a descrever o projeto Não Bombei, que está sendo desenvolvido por estudantes de Engenharia de Software da Universidade de Brasília - Faculdade do Gama, para a disciplina de Desenho de Software, semestre 1.2017.
No momento, o projeto não tem nenhuma outra relação com qualquer outro projeto, aplicação ou negócio.

#### 1.3. Visão geral do documento
Este documento possui a função de esclarecer, de uma forma geral, a definição dos problemas que os stakeholders possuem, as características dos stakeholders e usuários, as características do sistema e as capacidades do sistema.

Em “Posicionamento”, o problema é descrito e explorado, para que seja de entendimento geral. Também serve para indicar como o projeto irá buscar solucionar esse problema.

Em “Stakeholders e descrições de usuário”, são descritos os usuários do sistema e os stakeholders do projeto. Isso inclui o perfil desses usuários e as principais necessidades dos envolvidos, além de citar as alternativas e concorrentes do sistema.

 Em “Visão geral do produto”, são descritos as perspectivas gerais do sistema, suas capacidades e funcionalidades gerais, além  de algumas considerações sobre o sistema. 

Em “Funcionalidades do produto”, as capacidades e características do sistema serão descritas e exploradas em detalhes, de forma clara e objetiva. 

 Por fim, as outras seções do documento, descrevem os requisitos não-funcionais do sistema em alto-nível, assim como limitações e outros requisitos do sistema, caso sejam necessários serem aplicados.

#### 1.4. Definições, Acrônimos, e Abreviações
* NãoBombei: Nome do aplicativo
* Stakeholder: Pessoas envolvidas no projeto que tem interesse na criação do sistema
* UnB: Universidade de Brasília
* FGA: Faculdade do Gama
* ES: Engenharia de Software


#### 1.5. Referências

### 2. Abordagem do Problema
#### 2.1. Oportunidade de negócio
Atualmente, existem muitos estudantes que possuem grande dificuldade de organização pessoal. Essa falta de organização, pode levar à problemas como atrasos e perder compromissos, que podem ser observadas claramente em um ambiente acadêmico como o da UnB. Mais especificamente, muitas pessoas possuem uma grande dificuldade em organizar o semestre de aulas, perdendo provas, monitorias e até não contabilizando quantas faltas tem por matéria.

#### 2.1. Descrição do Problema
|O problema|Falta de organização do semestre|
-----|--------|
|Afeta| Os estudantes com dificuldades de organização|
|Cujo impacto é|Atrasos e perda de compromissos|
|Uma boa solução seria|Simplificar a organização do semestre de uma forma intuitiva|

#### 2.1. Posicionamento do Produto
|**Para**|Estudantes com dificuldades de organização do semestre|
|-----------|----|
|**Que**|Gostariam de poder organizar o semestre de forma mais simples|
|**O NãoBombei**|É um aplicativo|
|**Que**|Permite administrar as informações do semestre e organizar compromissos|
|**Ao contrario**|De outros aplicativos de organização|
|**Nosso produto**|Irá simplificar a organização do estudante com foco no ambiente da UnB-FGA| 

### 3. Descrição dos _Stakeholders_
#### 3.1. Resumo dos Envolvidos 
|Nome|Descrição|Responsabilidades|
|-----------|----|----|
|Equipe de Desenho de _Software_|Alunos da disciplina de Desenho de _Software_ ministrada na FGA/UnB|Gerenciamento e desenvolvimento do projeto NãoBombei|
|_Coaches_|Monitor(es) da disciplina de Desenho de _Software_ na FGA/UnB|Auxiliar no planejamento e desenvolvimento da aplicação, tirando dúvidas ou repassando conhecimento|
|Professor|Professora ministrante da disciplina de Desenho de _Software_ na FGA/UnB|Dar suporte ao grupo, repassar conhecimento, tirar dúvidas e aconselhar quando necessário|
|Usuário do NãoBombei|Estudantes da UnB-FGA|Estudantes que gostariam de uma forma de poder organizar o semestre mais simples|

#### 3.2. Resumo dos Usuários
|Nome|Descrição|
|-----------|----|
|Estudantes da UnB-FGA|Estudantes que gostariam de uma forma de poder organizar o semestre mais simples|

#### 3.3. Ambiente dos Usuários
Os usuários estão envolvidos no ambiente da UnB-FGA. Nesse ambiente, os usuários estão constantemente recebendo informações das diversas matérias que cursam, sobre compromissos, provas e monitorias.
Para gerenciar essas informações, geralmente os usuários têm que utilizar diversos aplicativos em seus smartphones. Por exemplo, não é difícil encontrar usuários que utilizam um aplicativo de agenda e um aplicativo de anotações para organizar essas informações.
Dependendo, as informações passadas em um momento podem mudar em outro. Nesse caso, há uma perda de eficiência, pois as informações deverão ser atualizadas em todos os aplicativos em que as informações estão armazenadas.

#### 3.4. Perfil dos Envolvidos
###### 3.4.1  Equipe de Desenho de _Software_
|Representantes|Gabriel Viana, Indiara Duarte, Julliana Almeida, Lucas Rufino, Matheus Costa, Matheus Oliveira, Ramon Sales, Stefânia Bezerra e Thiago Felix|
-----|--------|
|Descrição|Os alunos da disciplina Desenho de _Software_ irão gerenciar e desenvolver o projeto da aplicação NãoBombei|
|Tipo|Desenvolvedores e estudantes de Desenho de Software|
|Responsabilidades|Desempenhar os papéis de gerenciamento de projeto de _software_ e desenvolvimento de _software_|
|Critérios de Sucesso|Apresentação de um produto que satisfaça todos os requisitos pré-estabelecidos para a entrega|
|Envolvimento|Altíssimo|

###### 3.4.2  _Coaches_
|Representantes|Arthur Temporim, Rafael Akiyoshi|
-----|--------|
|Descrição|Monitores da disciplina de Desenho de _Software_ (FGA/UnB)|
|Tipo|Monitores da matéria|
|Responsabilidades|Prestar assistência aos alunos durante o processo de desenvolvimento de _software_, previnindo-os de erros ou falhas|
|Critérios de Sucesso|xxx|
|Envolvimento|Alto|

###### 3.4.3  Professor
|Representantes|Milene Serrano|
-----|--------|
|Descrição|Ministra a disciplina de Desenho de Software|
|Tipo|Professor|
|Responsabilidades|Avaliar o desempenho dos alunos em relação ao projeto e prestar assistência caso necessário|
|Critérios de Sucesso|xxx|
|Envolvimento|Alto|

#### 3.5. Perfis dos Usuários
###### 3.5.1 Estudantes
|Representantes|Estudantes da UnB-FGA que estão interessadas em uma ferramenta de organização)|
-----|--------|
|Descrição|Graduandos em um dos cursos disponíveis na UnB-FGA, que possuem um smartphone com sistema operacional Android |
|Tipo|Usuário Comum|
|Responsabilidades|Utilizar o aplicativo e dar _feedbacks_ sempre que possível|
|Critérios de Sucesso|Satisfação do usuário ao utilizar o aplicativo|

#### 3.6. Principais necessidades do usuário
|**Necessidade**|**Prioridade**|**Preocupações**|**Solução Atual**|**Solução proposta**|
|-----------|----|----|----|-----|
|Gerenciamento de matérias|Alta|Tornar fácil a organização do semestre do estudante|Programas de planilhas ou vários aplicativos mobile|Aplicativo mobile que guarde as informações relevantes às matérias (faltas, provas, monitorias)|
|Interação humano-computador|Média|Tornar a aplicação intuitiva|Aplicativos com organizações confusas ou má estruturadas|Aplicativo que centralize todas as informações mais relevantes ao usuário|
|Armazenamento em nuvem das informações do aplicativo|Baixa|Tornar fácil o acesso às informações já cadastradas no app caso o app seja reinstalado|Os dados dos aplicativos semelhantes são armazenados localmente|Armazenamento no serviço Google Drive|

#### 3.7. Alternativas e Concorrência
* Minha Aula - iOs

### 4. Visão geral do produto
#### 4.1. Perspectiva do Produto
O sistema Não bombei será um aplicativo mobile para o sistema operacional Android que irá permitir que estudantes com a necessidade de se organizar melhor possam ser atendidos. O aplicativo será instalado localmente no smartphone Android do usuário, via um pacote de instalação.

Utilizando o aplicativo, será apresentada uma página inicial com as informações mais relevantes para o usuário. Por exemplo, matérias onde o número de faltas está próximo do máximo; provas que estão próximas; datas e horários de monitoria.

Além disso, o sistema irá permitir que o usuário possa cadastrar quais matérias ele está cursando no semestre, controlar o número de faltas para essas matérias, gerenciar provas e monitorias dessas disciplinas.

O sistema não é completamente isolado, pois para a funcionalidade de salvar as informações ele irá utilizar do serviço de armazenamento Google Drive, por meio de uma API disponível para Android. Esse serviço não é local ao smartphone do usuário e requer uma conexão estável à Internet para se comunicar com o sistema.

#### 4.2. Sumário de capacidades
|Benefício ao cliente|Recursos de suporte ao benefício|
|-----|--------|
|Controle de matérias|O sistema irá prover formas de que sejam adicionadas as matérias que o estudante cursa, além de indicar seus horários|
|Controle de faltas|O sistema irá controlar as faltas do usuário em uma determinada matéria, perguntando através de uma notificação se ele estava presente|
|Controle de provas|O sistema irá permitir que provas sejam adicionadas às matérias e então, avisar quando elas estiverem próximas|
|Acesso às informações mais importantes facilitada e centralizada|O sistema irá prover ao usuário uma página inicial de resumo, com todas as informações que possam ser de relevância para o usuário. Além disso, o usuário não terá a necessidade de utilizar vários outros sistemas em conjunto para organizar o semestre|
|Controle de monitorias|O sistema irá permitir que monitorias sejam adicionadas às matérias e então, avisar quando elas estiverem próximas ou acontecendo |
|Backup dos dados em nuvem|O sistema irá permitir, caso o usuário deseje, salvar as informações inseridas no sistema no serviço Google Drive, para caso seja necessário, o usuário possa restaurar as informações no sistema|


#### 4.3. Suposições e dependências
* Para utilizar o sistema, o usuário deverá possuir algum dispositivo eletrônico compatível com o sistema. No caso, um smartphone com o sistema operacional Android. Outras plataformas e sistemas operacionais não possuem planejamento para obter suporte.
* O sistema de backup dos dados em nuvem não é obrigatório. Porém, caso o usuário deseje utilizar a funcionalidade, será necessário conectar o smartphone à Internet e que essa conexão seja estável para a transferência de dados entre o smartphone e o serviço do Google Drive.

#### 4.4. Custos
O aplicativo será distribuído gratuitamente aos usuários. Caberá ao usuário arcar com os custos de obter um dispositivo próprio, compatível, para utilizar o sistema.

Caso o aplicativo seja disponibilizado via Play Store - Plataforma oficial de aplicativos Android, da Google, é necessário o pagamento de uma taxa de $25 USD para registrar uma conta de publicação na Play Store.

#### 4.5. Licenciamento e instalação

O aplicativo será instalado localmente no dispositivo do usuário, ou seja, o aplicativo estará atrelado ao dispositivo do usuário. A instalação poderá ser feita de duas formas:
- Via .apk (Pacote de instalação): Esse pacote é copiado manualmente para o dispositivo do usuário e então executado. Após finalizar a instalação, o aplicativo estará pronto para uso.
- Via Play Store: A instalação é feita de forma automatizada. A Play Store baixa o pacote de instalação do aplicativo e então o executa. Após o fim da instalação, a Play Store notifica o usuário que a instalação foi concluída.

Não há requisitos de licenciamento e distribuição de licenças para qualquer versão o sistema. O sistema será entregue “como ele está” ao usuário final, de forma gratuita, sem a necessidade de obter uma licença de uso por qualquer motivo. 

### 5. Funcionalidades do produto
Nesta seção do documento, serão descritas em alto-nível as funcionalidades do sistema Não Bombei. Essas funcionalidades serão descritas de forma breve, de forma que mostre como as funcionalidades trazem benefícios aos usuários.

#### 5.1 Gerenciar matérias
O usuário terá uma página no aplicativo responsável por gerenciar as matérias que ele está cursando no semestre. Nessa página, será possível adicionar e remover matérias.
Na adição de matérias, o usuário terá acesso à uma lista de matérias disponíveis na UnB-FGA, além de ter a opção de filtrar a matéria por nome ou código. Ao achar a matéria e turma desejada, ele poderá adicioná-la à sua grade horária. Caso já exista uma outra matéria chocando horário, o usuário será perguntado se realmente deseja adicionar a matéria, pois existem casos em que há a quebra de horários via coordenador. Ao finalizar a adição da matéria, o usuário será enviado de volta para a página de gerenciar matérias, caso ele deseje adicionar mais alguma matéria.

#### 5.2 Controle de faltas
O usuário terá uma página no aplicativo responsável por mostrar a quantidade de faltas que ele possui em cada matéria adicionada à grade horária. Nessa página, ele poderá remover alguma falta de alguma matéria caso seja necessário.
O controle de faltas será feito via notificações. O sistema irá conferir se o usuário estaria em uma aula em determinado horário e então, no provável final da aula, será enviada uma notificação perguntando se o usuário estava presente na última aula. Será possível responder na própria notificação, “sim” ou “não”.

#### 5.3 Controle de provas
O usuário terá uma página no aplicativo responsável por mostrar as provas de cada matéria que está cursando. Nessa página, será possível adicionar novas provas, remover provas existentes e atribuir notas às provas que foram realizadas.
Outra capacidade do sistema em relação à essa função é notificar o usuário se alguma prova está próxima de acontecer.

#### 5.4 Página central
O usuário terá uma página no aplicativo responsável por ser a página incial, ou principal. O sistema irá manter controle das informações mais relevantes para o usuário, caso existam para serem mostradas.
Algumas das informações são:
- Dias restantes para o fim do semestre
- Matérias próximas a estourar o limite de faltas
- Provas próximas
- Monitorias próximas
- Eventos do dia

#### 5.5 Página de configuração
O usuário terá uma página no aplicativo responsável por controlar a forma que o aplicativo funciona. Por exemplo, caso o usuário, por algum motivo, não queira visualizar a contagem de dias para o fim do semestre na página inicial, ele pode desabilitar essa funcionalidade.
Algumas das configurações que podem ser ajustadas:
Visualização de dias restantes para o fim do semestre (Habilitado/Desabilitado)
Notificações gerais (Habilitado/Desabilitado)
Questionamento de faltas (Habilitado/Desabilitado)

#### 5.6 Controle de monitorias
O usuário terá uma página no aplicativo responsável por mostrar as monitorias de cada matéria que está cursando. Nessa página, será possível adicionar novas monitorias, editar monitorias e excluir monitoras.
Outra capacidade do sistema em relação à essa função é notificar o usuário se alguma monitoria está próxima de acontecer.

#### 5.7 Armazenamento de dados em nuvem
Caso seja de interesse do usuário, ele poderá exportar todos os dados já inseridos no aplicativo para serem armazenados na “nuvem”. Esse armazenamento remoto é fornecido pela Google por meio do Drive. Então o usuário poderá exportar e restaurar os dados da aplicação caso deseje.
Para a funcionalidade ser habilitada, será necessário primeiramente que o usuário se conecte aos serviços da Google pelo próprio aplicativo, fazendo login no Drive.

### 6. Restrições
* O sistema não possui suporte a outras línguas a não ser o Português (Brasil);
* O sistema foi desenvolvido com a ideia de que seja utilizado apenas em território nacional (Brasil), mais especificamente, por estudantes de graduação da UnB-FGA;
* O sistema dependerá de que o usuário possua uma conta Google válida para utilizar o serviço de armazenamento em nuvem;
* O sistema de armazenamento em nuvem é totalmente dependente de uma conexão estável com a Internet para acessar os serviços providos pela Google;
* O sistema não deve exigir que sejam criados hardware ou produtos específicos para ele

### 7. Alcance de Qualidade

Esta seção do documento define os alcances da qualidade para performance, robustez, tolerância a falhas, usabilidade e características similares para o sistema Não Bombei, que não estão presentes na seção de características do produto. 

#### 7.1 Disponibilidade
* O sistema deverá estar disponível dependentemente da disponibilidade do dispositivo instalado, ou seja, caso o dispositivo esteja desligado, o sistema não deverá estar obrigatoriamente funcionando.

#### 7.2 Usabilidade
* O sistema deverá ser de fácil uso para os usuários-alvo do sistema
As informações gerais da página principal deverão ser apresentadas de forma não confusa

#### 7.3 Desempenho
* O desempenho do sistema deverá ser razoável para realizar todas as operações locais em no máximo 3 segundos.

#### 7.4 Manutenção
* O sistema deverá permitir que as matérias sejam facilmente atualizadas no banco de dados;
* O sistema deve ser projetado com o foco na facilidade de manutenção e simplicidade.