FROM node:alpine3.24 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .

# ---- Production stage ----
FROM node:alpine3.24
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app .

RUN addgroup --system --gid 1001 nodejs \
    && adduser --system --uid 1001 --ingroup nodejs nodejs

COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs . .

USER nodejs

EXPOSE 3000

# Adjust this if your entrypoint file has a different name
CMD ["node", "server.js"]
....................................................
# Node version follows backend/package.json: >=22.12.0 <23
FROM node:22-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=production \
    PORT=3000

# Install only runtime dependencies. This project does not require a compile step.
COPY package*.json ./
RUN npm ci --omit=dev --no-audit --no-fund \
    && npm cache clean --force

# Source only; .dockerignore excludes local secrets, tests and local artifacts.
COPY --chown=node:node . .

USER node

EXPOSE 3000

CMD ["node", "server.js"]
