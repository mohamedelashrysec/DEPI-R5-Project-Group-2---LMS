FROM node:alpine3.24 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG VITE_API_BASE
ARG VITE_SOCKET_URL
ENV VITE_API_BASE=$VITE_API_BASE
ENV VITE_SOCKET_URL=$VITE_SOCKET_URL
RUN npm run build


# ---- Serve stage ----
FROM nginx:alpine3.24
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
.....................
# Node version follows frontend/package.json: >=22.12.0 <23
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci --no-audit --no-fund

COPY . .

# Vite embeds these values in the browser bundle. They must be public origins,
# never credentials or other private secrets.
ARG VITE_API_BASE
ARG VITE_SOCKET_URL
ARG VITE_ERROR_ENDPOINT
ENV VITE_API_BASE=${VITE_API_BASE} \
    VITE_SOCKET_URL=${VITE_SOCKET_URL} \
    VITE_ERROR_ENDPOINT=${VITE_ERROR_ENDPOINT}

RUN npm run build

FROM nginx:alpine AS runtime

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80
