# graphql-dataloader

**English** · [Türkçe](README.tr.md)

An Apollo Server + MongoDB experiment (2020) that logs every database request to compare an N+1 resolver with DataLoader batching.

> **Status:** Archived. Experiment from 2020, kept for reference; no longer maintained.

I wrote this in March 2020 to see the N+1 problem with my own eyes. It reuses the resolver layout of [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate), converted to CommonJS, but reads MongoDB through the official driver instead of Mongoose, so that the driver's debug logger can print a numbered line for every cursor request.

`Post.user` runs one query per post (the N+1 case, marked in the code). `User.posts` goes through a DataLoader that fetches the posts of all requested users with a single `$in` query. The batch function still returns one flat list instead of one list per user, so the experiment shows the drop in query count but is not a finished resolver; the working version of the pattern is in [gql-api](https://github.com/furkancelik/gql-api), written three days later.

## Features
- Schema: queries `users`, `user(id)`, `posts`, `post(id)`; mutations `createUser`, `createPost`.
- MongoDB request log (`MONGO DB REQUEST n: …`) to count database calls per GraphQL request.
- `Post.user` without batching and `User.posts` with DataLoader, side by side.

## Tech stack
- Node.js (CommonJS), Express 4, apollo-server-express 2.11, graphql 14, graphql-import
- MongoDB Node.js driver 3.x (installed through Mongoose 5.9), dataloader 2.0, lodash

## Project structure
```text
server.js              # MongoDB connection + request logger, DataLoader, Apollo Server
graphql/
  schema.graphql       # imports types/*.graphql
  types/               # user.graphql, post.graphql
  resolvers/
    queries/           # users, user, posts, post
    mutations/         # createUser, createPost
    user.js            # User.posts (DataLoader)
    post.js            # Post.user (one query per post)
```

## Running locally
Needs MongoDB on the local machine (the connection address is hard-coded in `server.js`); the port comes from `PORT` in `.env`.
```bash
yarn install
yarn start   # nodemon server.js
```
Then open GraphQL Playground at `http://localhost:5000/graphql`.

> Written for Apollo Server 2 and MongoDB driver 3.x in 2020; it will likely need updates to run on current versions.

## Architecture family

From 2018 to 2020 I built websites on a GraphQL API + React admin panel architecture and kept reworking it. These repositories are the versions that ended up on GitHub:

| Year | Repository | Role | Key technology |
| --- | --- | --- | --- |
| 2018 | [cms](https://github.com/furkancelik/cms) | Admin panel (CMS start) | React 16, MobX 4, AdminLTE 2 |
| 2019 | [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate) | API boilerplate | Apollo Server (Express), Mongoose, bcrypt, JWT |
| 2019 | [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) | Admin panel | AdminLTE 3, Apollo Client hooks, JWT login |
| 2020 | [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader) | Experiment | MongoDB driver, DataLoader, N+1 query logging |
| 2020 | [gql-api](https://github.com/furkancelik/gql-api) | API | PostgreSQL, DataLoader, JWT, schema merging |
| 2020 | [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) | API | Mongoose, DataLoader, JWT, file uploads |
| 2020 | [react-admin](https://github.com/furkancelik/react-admin) | Admin panel | Apollo Client, React Bootstrap, file manager |

`graphql-dataloader` sits between the boilerplate and the next API: it starts from `graphql-boilerplate`'s skeleton and tries the batching that `gql-api` gets right three days later.
