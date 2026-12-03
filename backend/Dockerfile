FROM node:latest

RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY . .
RUN npm install && npm run build

USER node

EXPOSE 4000
CMD ["node", "dist/server.js"]
