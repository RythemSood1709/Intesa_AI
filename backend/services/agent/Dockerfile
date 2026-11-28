FROM node

WORKDIR /app

# root package.json
COPY package*.json ./
RUN npm install

# gateway package.json
COPY ./services/agent/package*.json ./services/agent/
RUN cd services/agent && npm install

#other all files
COPY services/agent ./services/agent
COPY shared ./shared

#main directory to run 
WORKDIR /app/services/agent

EXPOSE 8003

CMD ["npm","start"]