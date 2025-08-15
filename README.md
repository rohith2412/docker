# docker

imaging the new nextjs project name is cell

```
FROM node:20-alpine 

WORKDIR /app

COPY package.json .
COPY package-lock.json .

RUN npm install

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["npm", "run", "start"]
```

for building it do ```docker build -t cell/build .```

and for running ```docker run -p 3000:3000 cell/build```
