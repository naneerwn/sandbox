# --- СТАДИЯ 1: BUILDER & TEST (Сборка и тесты) ---
FROM node:20-alpine AS builder
WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --ignore-scripts

COPY . .

RUN NODE_OPTIONS=--openssl-legacy-provider npm run build


FROM node:20-alpine

WORKDIR /app

RUN npm install -g http-server && npm cache clean --force

COPY --from=builder /app/dist ./dist

EXPOSE 8080
CMD ["http-server", "dist", "-p", "8080"]