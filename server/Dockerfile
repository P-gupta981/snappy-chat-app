FROM node:16

WORKDIR /app

COPY ./server/package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

ENTRYPOINT ["npm", "start"]
