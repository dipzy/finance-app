# Imagem do frontend web (Expo export). Contexto de build: a pasta frontend/
#   docker build -t financas-web frontend
#
# A app é Expo/React Native com alvo web (expo export -p web), não um projeto React+Vite à parte.
# O build gera ficheiros estáticos em dist/; o nginx serve-os em produção.
#
# Duas fases (multi-stage): Node compila; a imagem final só tem nginx (~50 MB).
# O SDK Node e node_modules não vão para produção.

# ---- 1. Compilar o bundle web ----
FROM node:22-bookworm-slim AS build
WORKDIR /app

# Dependências primeiro (camada em cache enquanto package-lock.json não mudar)
COPY package.json package-lock.json ./
RUN npm ci

# Código da app (testes e e2e ficam de fora via .dockerignore)
COPY . .

# Variáveis EXPO_PUBLIC_* são embutidas no JavaScript em tempo de build (não no runtime).
# O browser chama a API pelo URL público do host (ex.: http://localhost:8080 no docker compose).
ARG EXPO_PUBLIC_API_URL
ARG EXPO_PUBLIC_FIREBASE_API_KEY
ARG EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN
ARG EXPO_PUBLIC_FIREBASE_PROJECT_ID
ARG EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET
ARG EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID
ARG EXPO_PUBLIC_FIREBASE_APP_ID
ARG EXPO_PUBLIC_SENTRY_DSN

ENV EXPO_PUBLIC_API_URL=$EXPO_PUBLIC_API_URL \
    EXPO_PUBLIC_FIREBASE_API_KEY=$EXPO_PUBLIC_FIREBASE_API_KEY \
    EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=$EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN \
    EXPO_PUBLIC_FIREBASE_PROJECT_ID=$EXPO_PUBLIC_FIREBASE_PROJECT_ID \
    EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=$EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET \
    EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=$EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID \
    EXPO_PUBLIC_FIREBASE_APP_ID=$EXPO_PUBLIC_FIREBASE_APP_ID \
    EXPO_PUBLIC_SENTRY_DSN=$EXPO_PUBLIC_SENTRY_DSN

# No repositório, app.json usa output "static" (HTML pré-renderizado por rota para o Firebase).
# Aqui forçamos "single" (um index.html + bundle): evita falhas de SSR no export em Linux/CI
# (ex.: Platform.OS em expo-linking) e combina com o nginx (try_files → index.html).
RUN node -e "const fs=require('fs');const j=JSON.parse(fs.readFileSync('app.json','utf8'));j.expo.web.output='single';fs.writeFileSync('app.json',JSON.stringify(j,null,2));" \
    && npx expo export -p web --clear

# ---- 2. Servir com nginx ----
FROM nginx:1.27-alpine AS final

# Configuração SPA (try_files) — substitui o default.conf da imagem oficial
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80