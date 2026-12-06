FROM node:18-alpine
LABEL authors="zadiaz"

WORKDIR /code

COPY package.json package-lock.json ./
RUN npm ci

COPY tsconfig.json ./
COPY .eslintrc.json ./
COPY src ./src
COPY *.env ./


EXPOSE 5001

CMD ["npm", "run", "dev"]