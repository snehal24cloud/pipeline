FROM node:latest

WORKDIR /pipeline

copy . .

RUN npm install 

EXPOSE 3000

CMD [ "npm" ,"start" ]
