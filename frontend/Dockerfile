FROM node:22-alpine AS build-stage
WORKDIR /app
COPY package*.json ./
COPY .npmrc ./
COPY npm-shrinkwrap.json ./
RUN npm ci
COPY public ./public
COPY src ./src
COPY scripts ./scripts
COPY *.js ./
COPY *.ts ./
COPY *.npmrc ./
COPY *.cjs ./
COPY *.conf ./
COPY *.json ./
COPY *.quasar ./
COPY index.html ./index.html
# COPY .env ./
RUN npm run build

# nginx as uid 101 on port 8080. The digest pins the content of the tag.
FROM nginx/nginx-unprivileged:stable-alpine-slim@sha256:2f4941bde3c236817a85477f838e0a327cca4f221a20d01bcd49d5b34153636f AS production-stage

# The alpine base lags the package repository of Alpine: take every fixed package.
USER root
RUN apk upgrade --no-cache && mkdir /app
USER 101

COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=build-stage /app/dist/spa /app
EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]

