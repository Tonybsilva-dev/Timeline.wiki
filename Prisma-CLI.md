
<h1 align="center"> 
<img src="https://res.cloudinary.com/practicaldev/image/fetch/s--B6jGJv0G--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://dev-to-uploads.s3.amazonaws.com/i/g706n112zckhcnz6ymaw.png" alt="PrismaORM" width="400px" />
</h1>

<h1 align="center"> Next-generation ORM for Node.js and TypeScript </h1>

Prisma ajuda os desenvolvedores de aplicativos a construir mais rápido e cometa menos erros com um ORM de código aberto para PostgreSQL, MySQL e SQLite.

## Instalação

( Recomendado ) Instale-o localmente
```sh
yarn add prisma --dev
```

Para ter acesso a CLI
```sh
yarn prisma
```

Gerando as configurações do prima
```sh
yarn prisma generate
```

Exemplo de um Schema 

```typescript
datasource db {
  url      = env("DATABASE_URL")
  provider = "postgresql"
}
generator client {
  provider = "prisma-client-js"
}
model User {
  id        Int      @id @default(autoincrement())
  createdAt DateTime @default(now())
  email     String   @unique
  name      String?  
  role      Role     @default(USER)
  posts     Post[]
}
model Post {
  id        Int      @id @default(autoincrement())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  published Boolean  @default(false)
  title     String   @db.VarChar(255)
  author    User?    @relation(fields: [authorId], references: [id])
  authorId  Int?
}
enum Role {
  USER
  ADMIN
}
```