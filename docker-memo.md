# Dockerfile の作成

Dockerfile と .dockerignore のファイルを作成します。

```
touch Dockerfile
touch .dockerignore
touch docker-compose.yml
```

## Dockerfile

```
#==================================================
# Build Layer
FROM node:14-slim as build

WORKDIR /app

COPY package.json yarn.lock ./
# COPY package.json package-lock.json ./

RUN yarn install --non-interactive --frozen-lockfile
# RUN cpm ci

COPY . .

RUN yarn build
# RUN npm run build

#==================================================
# Package install Layer
FROM node:14-slim as node_modules

WORKDIR /app

COPY package.json yarn.lock ./
# COPY package.json package-lock.json ./

RUN yarn install --non-interactive --frozen-lockfile --prod
# RUN cpm ci --only=production

#==================================================
# Run Layer
FROM gcr.io/distroless/nodejs:14

WORKDIR /app

ENV NODE_ENV=production

COPY --from=build /app/dist /app/dist
COPY --from=node_modules /app/node_modules /app/node_modules

CMD ["dist/main"]
```

## .dockerignore

```
.git/
node_modules/
dist/
```

## docker-compose.yml

```
version: '3.7'
services:
  api-server:
    build: .
    tty: true
    restart: always
    ports:
      - '3000:3000'
    volumes:
      - type: bind
        source: .
        target: /api-server
```

### docker-composeのチェック

```
docker-compose -f docker-compose.yml config
```

## イメージをビルド

作成した Dockerfile をビルドします。

```
docker build --tag nestjs-docker .
```

```
docker run -d -p 3000:3000 --name hanii-api nestjs-docker
```