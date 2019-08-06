### How to get up and running:

There are two options to run this project on local machine:

1. Start **all** services via <ins>docker</ins>
    - Advantages:
        * Easy install
        * Cross-platform
    - Disadvantages:
        * Tricky integration with your local workflow cause' `node_modules` are not in sync between your containers and local machine unless you'll try some tweaks like this: [stackoverflow.com/questions/51097652](https://stackoverflow.com/questions/51097652/)
2. Start **db** service via <ins>docker</ins> and **node** applications via <ins>local install</ins>
    - Advantages:
        * Full integration with your local workflow: inspect `node_modules` and perform VS Code debugging without any additional efforts
    - Disadvantages:
        * Node.js should be installed on local machine (via [nvm](https://github.com/nvm-sh/nvm), [brew](https://brew.sh/) or any other way)
        * a little bit more steps to perform full local setup

#### Start all services via docker

1. Install docker on your local machine: [docker.com/community-edition#/download](https://www.docker.com/community-edition#/download)
2. Set up the `/etc/hosts` file. Your client container uses the following api url on server side rendering side, but it also should be available in browser context. Browser lives in your host system, that's why we need to setup this host: `echo "127.0.0.1 server.graphql-server.local" | sudo tee -a /etc/hosts`
3. Build your containers: `docker-compose build`
4. Enter the bash of server app: `docker-compose run --rm server --entrypoint /bin/bash`
5. Create the database: `npm run db:create`
6. Migrate the database: `npm run db:migrate`
7. Seed the database: `npm run db:seed`
8. Exit server's container bash: `exit`
9. Start your services `docker-compose up`

#### Start db service via docker and node applications via local install

1. Install docker on your local machine: [docker.com/community-edition#/download](https://www.docker.com/community-edition#/download)
2. Start database service: `docker-compose up postgres`
3. Install [node](https://nodejs.org/en/) via [nvm](https://github.com/nvm-sh/nvm), [brew](https://brew.sh/) or any other way
4. Install npm dependencies for <ins>root</ins> app: `cd graphql-auth && npm install`
5. Install npm dependencies for <ins>client</ins> app: `cd graphql-auth/client && npm install`
6. Install npm dependencies for <ins>server</ins> app: `cd graphql-auth/server && npm install`
7. Setup `development.env` and `test.env` files for server app: 

```
cd graphql-auth/server/src
cp config/example/development.env.example config/development.env
cp config/example/test.env.example config/test.env
``` 

> By default `DATABASE_HOST` in .env files refers to `postgres`.  
> It's working in docker network, but for local setup our database is available at `localhost`  
> (despite the fact that db is still running in docker)  
> So change `DATABASE_HOST=postgres` to `DATABASE_HOST=localhost` in both .env files.  

8. Setup `development.env` and `test.env` files for **client** app: 

```
cd graphql-auth/client
cp config/example/development.env.example config/development.env
cp config/example/test.env.example config/test.env
``` 

> Again `API_URL` by default set for docker network setup.  
> Update it from `API_URL=http://server.graphql-auth.local:4000` to `http://localhost:4000`.

9. Create the database: `cd graphql-auth/server && npm run db:create`
10. Migrate the database: `cd graphql-auth/server && npm run db:migrate`
11. Seed the database: `cd graphql-auth/server && npm run db:seed`
12. Start your services: `cd graphql-auth && npm run dev`