FROM node

WORKDIR /app

# root package.json
COPY package*.json ./
RUN npm install

# gateway package.json
COPY ./services/chat/package*.json ./services/chat/
RUN cd services/chat && npm install

#other all files
COPY services/chat ./services/chat
COPY shared ./shared

#main directory to run 
WORKDIR /app/services/chat

EXPOSE 8002

CMD ["npm","start"]