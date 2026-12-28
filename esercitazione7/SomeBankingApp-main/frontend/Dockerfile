# Stage 1: clona il repo e build Angular
FROM node:22-alpine AS build
RUN apk add --no-cache git
RUN git clone https://github.com/mrlinux12a/SSS2026.git /repo
WORKDIR /repo/esercitazione6/SomeBankingApp-main/frontend

# Le chiamate al backend passano dal reverse proxy
RUN sed -i "s|http://127.0.0.1:8000|/api|" src/app/core/services/bank.services.ts

RUN npm ci
RUN npm run build

# Stage 2: serve i file statici con Nginx
FROM nginx:alpine
COPY --from=build /repo/esercitazione6/SomeBankingApp-main/frontend/dist/*/browser /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
