# Padrões GRASP

## 1. Creator

Além do padrão Creator nativo da Orientação a Objetos, onde as classes criam suas próprias instâncias, houve a aplicação do padrão Creator nos relacionamentos de composição do projeto, sendo eles entre:

- **Disciplina (Todo) e Turma (Parte):** Uma disciplina deve necessariamente estar vinculada a uma turma, logo, o todo, no caso, a disciplina, deverá ser o responsável por disparar a criação da instância da parte (Turma).


- **Evento (Todo) e Turma (Parte):** Um evento deve necessariamente estar vinculada a uma turma, logo, o todo, no caso, o evento, deverá ser o responsável por disparar a criação da instância da parte (Turma).

![Creator](https://github.com/Jullianaa/desenho201701/blob/development/Imagens/Captura%20de%20tela%20de%202017-05-06%2011-43-09.png)