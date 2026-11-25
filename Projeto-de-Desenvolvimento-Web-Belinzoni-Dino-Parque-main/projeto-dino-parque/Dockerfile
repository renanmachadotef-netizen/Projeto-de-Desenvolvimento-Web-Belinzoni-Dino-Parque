# Site (dino-site): monta o React com Vite e serve com nginx.
# O nginx repassa /api/ para o backend (dino-api, porta 3001).

FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY index.html vite.config.js ./
COPY public ./public
COPY src ./src
RUN npm run build

FROM nginx:1.27-alpine
# Endereco interno do backend. No Easypanel o nome interno e <projeto>_<servico>.
ENV API_UPSTREAM=tudoehfesta_dino-api:3001
COPY nginx.conf /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
