FROM node

WORKDIR /app

# root package.json
COPY package*.json ./
RUN npm install

# gateway package.json
COPY ./services/billing/package*.json ./services/billing/
RUN cd services/billing && npm install

#other all files
COPY services/billing ./services/billing
COPY shared ./shared

#main directory to run 
WORKDIR /app/services/billing

EXPOSE 8004

CMD ["npm","start"]