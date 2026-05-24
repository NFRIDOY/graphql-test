# GraphQL Test

## Documentations

 - [apollographql](https://www.apollographql.com/docs/apollo-server/getting-started)
  
 ```
 1. Setup Apollo Server
 2. Setup GraphQL Schema
 3. Setup Resolvers
 4. Setup Playground
 5. SetupApollo Server
 6. Setup GraphQL Schema
 7. Setup Resolvers
 8. Setup Playground
 ```

## Initialize - Quick Start

```bash
mkdir graphql-server-example
cd graphql-server-example
```

```bash
npm init --yes && npm pkg set type="module"
```

```bash
npm install @apollo/server graphql
```

```bash
mkdir src
touch src/index.ts

npm install --save-dev typescript @types/node
touch tsconfig.json
```

✅ update: tsconfig.json
```json
{
  "compilerOptions": {
    "rootDirs": ["src"],
    "outDir": "dist",
    "lib": ["es2023"],
    "target": "es2023",
    "module": "esnext",
    "moduleResolution": "node",
    "esModuleInterop": true,
    "types": ["node"]
  }
}
```

✅ update: package.json
```json
{
  "type": "module",
  "scripts": {
    "build": "tsc",
    "start": "node --watch ./src/index.ts"
  }
}
```
Or, use this one:
```json
{
  // ...etc.
  "type": "module",
  "scripts": {
    "compile": "tsc",
    "start": "npm run compile && node ./dist/index.js"
  }
  // other dependencies
}
```

✨ Create index.ts

```ts
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';

// A schema is a collection of type definitions (hence "typeDefs")
// that together define the "shape" of queries that are executed against
// your data.
const typeDefs = `#graphql
  # Comments in GraphQL strings (such as this one) start with the hash (#) symbol.

  # This "Book" type defines the queryable fields for every book in our data source.
  type Book {
    title: String
    author: String
  }

  # The "Query" type is special: it lists all of the available queries that
  # clients can execute, along with the return type for each. In this
  # case, the "books" query returns an array of zero or more Books (defined above).
  type Query {
    books: [Book]
  }
`;
```
