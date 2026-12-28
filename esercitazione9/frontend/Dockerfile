# Stage 1: clona il branch develop e build Angular
FROM node:22-alpine AS build
RUN apk add --no-cache git
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git /repo
WORKDIR /repo/frontend

# Le chiamate al backend passano dal reverse proxy
RUN sed -i "s|http://127.0.0.1:8000|http://localhost:4200/api|" src/app/core/auth.ts

RUN npm ci
RUN npm run build

# Stage 2: serve i file statici con Nginx
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /repo/frontend/dist/*/browser /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
