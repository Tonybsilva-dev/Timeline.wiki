<p align="center" > 
<img src="https://miro.medium.com/max/3200/1*kGSO3V_p93Ic69Uh9Q505A.png" alt="Minha Figura" width="500px" />
</p> 





---

<h1 align="center"> Structure of Project </h1>

1. /src
    1. /database
        1. /migrations
        2. /seeds
4. server.ts
5. knexfile.ts

### Instalando a dependência

```sh
npm install knex
yarn add knex
```

### Criar um knexfile.js

```sh
npm knex init
```

### Configurações do knexfile.js

```javascript
// Update with your config settings.

module.exports = {

  development: {
    client: 'mysql',
    connection: {
    host : 'yourhost',
    user : 'youruser',
    password : 'yourpassword',
    database : 'yourdatabase'
    },
    migrations:{
      tableName: 'migrations',
      directory: `${__dirname}/src/database/migrations`
    },
    seeds:{
      directory: `${__dirname}/src/database/seeds`
    }
  },

};

```

### Configuranto database /src/database/connection.ts

```typescript
const knexfile = require('../../knexfile')
const knex = require('knex')(knexfile.development)

module.exports = knex
```


<h1 align="center"> Tips </h1>

### Ciar uma migrate

```sh
npx knex migrate:make yourname_migrate
```

### Executar ultima migrate (Method Up)

```sh
npx knex migrate:latest 
```


### Executar todas as migrates (Method Up)

```sh
npx knex migrate:run
```

### Reverter todas migrates (Method Down)

```sh
npx knex migrate:down
```


### Listas de migrates

```sh
npx knex migrate:list
```


<h1 align="center"> Code Examples </h1>

### Migrate file
#### Código usando Javascript moderno

```javascript
exports.up = knex => knex.schema.createTable('users', table => {
    table.increments('id')
    table.string('name').notNullable()
    table.string('username').unique().notNullable()
    table.string('password').notNullable()
    table.date('birth')
    table.string('email')
    table.string('cpf').unique().notNullable()
    table.string('phone').notNullable()
    table.string('emergency_phone')
    table.string('city')
    table.string('street')
    table.string('suite')
    table.string('zip_code')
    table.string('lat')
    table.string('lng')

    table.timestamp('created_at').defaultTo(knex.fn.now())
    table.timestamp('updated_at').defaultTo(knex.fn.now())
  });


exports.down = knex => knex.schema.dropTable('users')

```

<h1 align="center"> Seeds </h1>

#### Seeds servem para popular uma tabela criada


### Criar uma Seed

```sh
npx knex seed:make 001_yourname_seed
```

### Exexutar uma Seed

```sh
npx knex seed:run
```

<h1 align="center"> Code Examples </h1>

```javascript

exports.seed = function(knex) {
  // Deletes ALL existing entries
  return knex('users').del()
    .then(function () {
      // Inserts seed entries
      return knex('users').insert([
        {
          name: 'Guide Lunar',
          username: 'GLune',
          password: '000000',
          birth: '2020-01-01',
          email: 'admin@admin.com',
          cpf: '000.000.000-00',
          phone:'00 0 0000 0000',
          emergency_phone: '00 0 0000 0000',
          city: 'Somewhere',
          street: 'Somewhere',
          suite: 'No suite',
          zip_code: '00.000-000',
          lat: '-7.2238951',
          lng: '-35.8825037',
        }
      ]);
    });
};

```