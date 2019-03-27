
# Protocolo HTTP:
**Hypertext Transfer Protocol** (HTTP) é um protocolo de [camada de aplicação](https://pt.wikipedia.org/wiki/Camada_de_aplica%C3%A7%C3%A3o) para transmissão de documentos hipermídia, como o HTML. Foi desenvolvido para comunicação entre navegadores web e servidores web, porém pode ser utilizado para outros propósitos também. Segue um [modelo cliente-servidor](https://pt.wikipedia.org/wiki/Cliente-servidor) clássico, onde um cliente abre uma conexão, executa uma requisição e espera até receber uma resposta. 

O protocolo HTTP possui diversos métodos, sendo que cada um possui uma semântica distinta, e devem ser utilizados para indicar o tipo de manipulação a ser realizada em um determinado [recurso](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Basico_sobre_HTTP/Identifying_resources_on_the_Web).

|**Método**| **Descrição** |
|----------------|------------------------------------------------------------|
|GET|     Obter os dados de um recurso.       |
|POST|    Criar um novo recurso.       |
|PUT|		Substituir os dados de um determinado recurso.	 |
|PATCH| Atualizar parcialmente um determinado recurso.|
|DELETE|Excluir um determinado recurso.|
|HEAD|Similar ao GET, mas utilizado apenas para se obter os cabeçalhos de resposta, sem os dados em si.|
|OPTIONS|Obter quais manipulações podem ser realizadas em um determinado recurso.|

Geralmente as aplicações apenas utilizam os métodos GET, POST, PUT e DELETE.
# Axios:
Axios é um cliente HTTP, que funciona tanto no browser quanto em node.js. A biblioteca é basicamente uma API que sabe interagir tanto com [`XMLHttpRequest`](https://developer.mozilla.org/pt-BR/docs/Web/API/XMLHTTPRequest) quanto com a interface `http` do [node](https://nodejs.org/en/about/). Isso significa que o mesmo código utilizado para fazer requisições Ajax no browser também funciona no servidor.

### instalação:
Os passos para a instalação podem ser vistos na [página de instalação](https://github.com/ES2-UFPI/gerenciamento-do-time-404/wiki/Instala%C3%A7%C3%A3o-e-Configura%C3%A7%C3%A3o-do-Ambiente#axios).
### Exemplo:
Vamos criar uma aplicação simples que captura dados da API do GitHub.

Crie uma pasta para abrigar a aplicação e dentro dessa pasta execute o comando: 
>Esse comando cria um **JSON** contendo as configurações do projeto.
```
 $ npm init -y
```
Agora, crie o arquivo que vai conter o programa e use o seguinte exemplo:
```js
const axios = require('axios');
// Pegar o nome de usuário passado como parâmetro
const args = process.argv;
const user = args[2]

// Fazer uma requisição do tipo para a API do git passando o usuario dado como argumento
axios.get('https://api.github.com/users/' + user)
    .then(function (response) {
    // sucesso
    console.log("Nome: " + response.data.name);
    console.log("Localização: " + response.data.location);
    console.log("Biografia: " + response.data.bio);
    })
    .catch(function (error) {
    // em caso de erro
    console.log(error);
    })
    .then(function () {
    // sempre executado
});
```
Para executar o programa use o seguinte comando:
```
$ node <nome_do_arquivo.js> "user_name"
```
Caso o usuário informado exista o programa vai mostrar o nome, a localização e a bio do usuário. Caso contrário ele vai mostrar todo o conteúdo recebido dentro de `response`.

No [Repositório do Axios](https://github.com/axios/axios) é possível ver o uso dos outros métodos.


> Written with [StackEdit](https://stackedit.io/).