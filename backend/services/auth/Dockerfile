FROM node

WORKDIR /app

# root package.json
COPY package*.json ./
RUN npm install

# gateway package.json
COPY ./services/auth/package*.json ./services/auth/
RUN cd services/auth && npm install

#other all files
COPY services/auth ./services/auth
COPY shared ./shared

#main directory to run 
WORKDIR /app/services/auth

EXPOSE 8001

CMD ["npm","start"]