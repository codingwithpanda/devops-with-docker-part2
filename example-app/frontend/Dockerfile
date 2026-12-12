FROM node:16-alpine

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm install

COPY . .

ENV REACT_APP_BACKEND_URL=http://localhost:8000/api

RUN npm run build && npm install -g serve

EXPOSE 5000

CMD ["serve", "-s", "-l", "5000", "build"]
