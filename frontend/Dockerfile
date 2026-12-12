FROM node:22-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
ENV NGINX_PORT=80 \
    API_UPSTREAM=http://gateway-service:8080 \
    GATEWAY_HTTP_HOST=localhost:8080
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template
EXPOSE 80
