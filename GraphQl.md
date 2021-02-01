
<h1 align="center"> 
<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRphhnaD05YK4ohQneMLXeUu2Ulfq_X7a25Zw&usqp=CAU" alt="GraphQl" />
</h1>

<h1 align="center"> A query language for you API </h1>

A principal função do GraphQl é evitar o Overfetching, ou seja buscar da requisição apenas o necessário, isso em ambientes como AWS que tem a monetização pay per use (cobra pelo tráfego da informação) é uma mão na roda, ja que você não gasta dinheiro atoa com dados de uma requisição que vocẽ não precisaria.

## Instalação

Inicie o Package.json
```sh
npm init -y
yarn init -y
```

Baixe as dependências
```sh
npm install apollo-server graphql
yarn add apollo-server graphql
```

## Coding
> Starter index.js

<h1 align="center">
<img src="https://i.imgur.com/lJGn0pl.png" alt="example" />
</h1>

> Sem definição de tipos do GraphQl. 


## Observação

No graphQl toda requisição é post, e toda Request bate no mesmo endpoint que por convenção é ```/graphql ```.

Então, como é que a requisição sabe oque ela precisa fazer ou que rumo ela precisa tomar?
> R: Nós fazemos isso por meio de ``` Query, Mutation ```.

Se nós quisermos listar as informações específicas de um usuário por exemplo nos usamos ``` Query ```
> Em paralelo com HTTP ela seria o método GET

Já ``` Mutation ``` ele serve pra quando queremos manipular dados
> Em paralelo com HTTP (POST/PUT/PATCH/DELETE)

## Scalar Types
> São basicamente os tipos primitivos que temos, são eles:

1. String
2. Int
3. Boolean
4. Float
5. ID

Beleza, então como escrevemos agora um hello world com GraphQl?

## Hello World

Dentro das definições de tipos nos diremos oque o usuário poderá pesquisar, assim:

<h1 align="center">
<img src="https://i.imgur.com/6VRhA8M.png" alt="example" />
</h1>

> Imagem das definições de tipos

Logo em seguida, diremos oque o usuário poderá obter com os 'resolvers', ao realizar uma consulta onde tentará trazer o ``` hello ``` por meio de sua requisição do tipo ``` Query ```.

<strong> Observação! </strong>
> O GraphQl usa o mapeamento de 1-1 logo a primeira informação a ser consultada na Query, deve ser também a primeira a ser trazida no resolver de sua Query e assim sucessivamente.

<h1 align="center" >
<img src="https://i.imgur.com/wPM96HL.png" alt="example" />
</h1>

> Imagem da Query + Resolver

## Executando o código

Primeiro inicializamos o servidor.
``` node src/index.js ```
> 🚀 Server Started at http://localhost:4000/

## The Playground GraphQl

Aqui nesse exemplo: executaremos uma Query assim como definimos no tipo de requisição, e ele deverá trazer os dados estabelecidos pelo Resolver baseado no mapeamento de 1 por 1.
Assim:

<h1 align="center" >
<img src="https://i.imgur.com/xxlB4xO.gif" alt="example" />
</h1>