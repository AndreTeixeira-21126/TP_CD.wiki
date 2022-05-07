# Início do Projeto

Para este trabalho prático, utilizou-se as bibliotecas da framework Node.js com Javascript, mais especificamente a biblioteca Express.js

![NodeJS](./img/node.png) *Figura 1- Node JS*

Optou-se por utilizar uma arquitetura de software chamada Model-View-Controller(MVC) para facilitar o desenvolvimento das funções definidas no enunciado do trabalho prático proposto pelo professor. Esta arquitetura de software é normalmente bastante utilizada em conjunto com uma base de dados, no entanto o enunciado não fala em persistência dos dados o que faz com que reduza a complexidade do problema proposto e considera-se uma base de dados InMemory para o problema ou seja o uso de uma lista para armazenar os dados.

Foram criadas estas pastas representadas na imagem seguinte:

![Diretoria](./img/diretoria.png)

*Figura 2- Diretorias para a arquitetura MVC*

A diretoria *models* vai guardar as funções e "*tabelas*" para manipulação dos dados. Como não se está a utilizar uma base de dados definiu-se uma lista e as funções para manipulação.~

A diretoria *controllers* faz a comunicação entre o servidor HTTP e os modelos/base de dados.

A diretoria *views* são as páginas HTML.

Optou-se por criar uma pasta *routes* para criar as rotas de forma a separar as rotas do próprio script do servidor.

Desta forma modulariza-se o código tornando-o mais limpo e legível