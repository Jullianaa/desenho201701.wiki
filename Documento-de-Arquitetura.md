Data|Versão|Descrição|Autor
-----|------|---------|-------
22/03/2017|1.0|Criação do documento|Stefania Bezerra|ão de 
24/03/2017|1.1|Introdução, Finalidade e Escopo|Julliana Almeida|
24/03/2017|1.2|Metas, Restrições e Decisões Arquiteturais|Julliana Almeida|
24/03/2017|1.3|Diagrama de caso de uso|Lucas Rufino|
25/03/2017|1.4|Tamanho e Desempenho|Gabriel Viana|
09/04/2017|1.5|Diagrama de Caso de Uso|Stefânia Bezerra|

### 1. Introdução
Esse documento exibe uma visão geral da arquitetura de software do aplicativo (nomeDoApp).

### 2. Finalidade
Esse documento tem finalidade de apresentar uma visão geral sobre a arquitetura de software utilizada no projeto para construção do aplicativo nomeDoApp, de modo a estabelecer padrões de projeto e modularização de software, além disso aplicar reutilização de software.

### 3. Escopo
Nesse documento estará disponível diagrama de caso de uso, diagrama de classe e diagrama de pacotes.

### 4. Metas, Restrições e Decisões Arquiteturais
Utilizando o padrão MVP, evita que as classes fiquem sobrecarregadas e facilita a implementação de testes unitários automatizados. Veja a seguir uma breve descrição de cada camada:
* Model: é a interface que define o modelo de dados que será utilizado na aplicação.
* View: manipula os eventos da interface do usuário e gerencia os elementos que serão mostrados para o usuário.
* Presenter (Interface): interface que define os eventos que o Presenter poderá responder.
* Presenter: recupera os dados e faz as alterações necessárias para exibir na view.
![Padrão MVP](https://github.com/Jullianaa/desenho201701/blob/master/Imagens/mvp.jpeg)
Fonte: https://medium.com/android-dev-br/desmistificando-o-mvc-e-mvp-no-android-abe927d01df7#.2v107i5uy(2017)

### 5.Visão
#### 5.1. Visão de Caso de Uso
#### 5.1.1. Atores
Nesse sistema haverão dois atores: o estudante e o sistema.
#### 5.1.1. Diagrama de Caso de Uso 
![Diagrama de Casos de Uso](https://github.com/Jullianaa/desenho201701/blob/master/Imagens/diagrama_de_casos_de_uso.png)
#### 5.2. Visão Lógica
#### 5.2.1. Diagrama de pacotes 
![diagram_pacotes](https://github.com/Jullianaa/desenho201701/blob/master/Imagens/diagrama_de_pacotes.jpeg)
#### 5.2.2. Diagrama de Classe
![](http://imgur.com/meXtafp.jpg)

### 6. Tamanho e Desempenho

Por se tratar de uma aplicação de gerenciamento pessoal e local(dados salvos localmente no dispositivo) ou quando o usuário desejar, pode ser feito o backup dos dados para o Google Drive, não haverão dados transmitidos à algum servidor em tempo real, e apenas serão utilizados recursos do próprio dispositivo, tais como notificações e integração com o Google Drive, logo, se trata de uma aplicação de pequeno porte. Em questões de desempenho, o principal ponto deve ser a fluidez com que o usuário salva suas atividades e preferências, o que pode ser afetado diretamente pela qualidade do dispositivo em que a aplicação está sendo utilizada.
### 7. Qualidade

### 8. Bibliografia