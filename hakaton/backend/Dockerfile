FROM node:20-alpine

WORKDIR /app

# Если есть package-lock.json – скопируй и его
COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

# Если в package.json:
# "scripts": { "start": "node src/server.js" }
CMD ["npm", "start"]
