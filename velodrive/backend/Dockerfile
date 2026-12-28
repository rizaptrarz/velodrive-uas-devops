# Stage 1: Builder (Install production dependencies saja)
FROM node:22-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

# Stage 2: Runner (Runtime image bersih tanpa devDependencies)
FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./
COPY src ./src

EXPOSE 4000
CMD ["npm", "start"]
