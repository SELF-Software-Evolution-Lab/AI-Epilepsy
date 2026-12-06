FROM node:18-alpine
LABEL authors="zadiaz"

WORKDIR /root

COPY package.json package-lock.json ./
RUN npm ci

COPY public ./public
COPY src ./src
COPY .eslintrc.cjs ./
COPY index.html ./
COPY vite.config.js ./

EXPOSE 5173

CMD ["npm", "run", "dev"]