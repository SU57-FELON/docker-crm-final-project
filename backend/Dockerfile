FROM node:18-alpine AS builder 
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/node_modules /app/node_modules
COPY . .
RUN addgroup -S appgroup && adduser -S nodeuser -G appgroup
RUN chown -R nodeuser:appgroup /app
USER nodeuser
EXPOSE 3001
CMD [ "node", "server.js"]

