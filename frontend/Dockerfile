# Stage 1: Compilazione clonando da GitHub
FROM node:20-alpine AS builder
RUN apk add --no-cache git

RUN git clone -b develop https://github.com/StefyGamer05/SSS2026.git /repo

WORKDIR /repo/lab-banking-app/frontend

RUN npm install
RUN npm run build

# Stage 2: Runtime Nginx
FROM nginx:alpine
WORKDIR /usr/share/nginx/html
COPY --from=builder /repo/lab-banking-app/frontend/dist/SomeBankingFrontend/browser .
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]