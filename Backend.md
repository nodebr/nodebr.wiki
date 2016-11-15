### Variáveis de ambiente

Algumas variáveis de ambiente são fundamentais para que a aplicação e/ou os testes rodem, você pode verificar o arquivo [.env]() para saber quais as variáveis você irá necessitar.

Este arquivo é só um template e não será carregado automaticamente pela aplicação. Você também pode modificar estas variáveis para que a aplicação funcione corretamente, exemplo para usuários que utilizam o bash como terminal: `NODE_ENV=production npm run start`.

### Exemplos

Você pode iniciar seus estudos com a funcionalidade [hello-world](https://github.com/nodebr/nodebr/tree/backend/resources/hello-world), esta funcionalidade somente é carregada quando a aplicação é iniciada em modo de desenvolvimento e contém todas as características que você irá necessitar para desenvolver outras funcionalidades da aplicação.

### Iniciando a aplicação

Para iniciar e rodar a aplicação localmente você precisará seguir alguns passos para garantir que tudo irá rodar como planejado:

* Verifique se todas as variáveis de ambiente estão corretas, principalmente a `DATABASE_URL`
* Verifique se o banco de dados está rodando e o usuário e senha estão de acordo com a variável de ambiente `DATABASE_URL`
* Verifique se você rodou a migração com o comando `npm run knex -- migrate:latest`
* Inicie a aplicação com o comando `npm start`

### Estrutura do projeto

O projeto é estruturado de forma simples e separado por funcionalidades:

* `lib` esta pasta contém arquivos que podem ser compartilhados entre as demais partes do projeto. Ex: a biblioteca `db` é utilizada tanto dentro da pasta `resources` quanto da pasta `test`.
* `resources` cada funcionalidade da aplicação deve ficar dentro da sua respectiva pasta. Assim uma funcionalidade pode ter os seguintes arquivos:
    * `model.js` contém definição de modelo para esta funcionalidade se a mesma necessitar de um modelo
    * `routes.js` contém as definições de rotas caso a funcionalidade necessite declarar algum endpoint de acesso
    * `schemas.js` contém um grupo de schemas de validação que podem ser utilizados pelas rotas ou modelos
    * `handlers.js` contém todos os controladores que o arquivo `routes.js` irá utilizar quando definir as rotas

### Roteamento

Toda funcionalidade que apresentar um arquivo `routes.js` terá sua rota incluída na aplicação automaticamente, sendo assim você não precisa se preocupar em inserir nenhuma rota na aplicação mas somente criar o arquivo e declarar suas rotas.

Imagine que você necessitasse criar uma rota `GET /hello-world`. para isso seria necessário apenas criar o arquivo `resources/hello-world/routes.js` com o seguinte conteúdo:

```javascript
'use strict'

const router = require('express').Router()
const handlers = require('./handlers')

// Declare a rota que você necessita
router.get('/hello-world', handlers.findAll)

// Não esqueça de exportar o seu router para que ele seja incluído automaticamente na aplicação
module.exports = router
```

### Handlers

Os handlers são os arquivos mais fáceis de entender pois representam um grupo de controladores para uma determinada funcionalidade. Se quisermos implementar o handler `findAll` para o exemplo acima basta criar o arquivo `resources/hello-world/handlers.js` com o seguinte conteúdo:

```javascript
'use strict'

exports.findAll = (req, res) => {
  // Deste ponto em diante é simplemente Express
  res.status(422).send({ error: true })
}
```