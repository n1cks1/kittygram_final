FROM node:24
WORKDIR /app

COPY package.json package.json
COPY package-lock.json package-lock.json

RUN npm ci

COPY . .
RUN npm run build

CMD ["sh", "-ec", "mkdir -p /static/frontend && cp -R /app/build/. /static/frontend/"]
