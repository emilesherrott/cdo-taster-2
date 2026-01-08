FROM node:latest
WORKDIR /app
COPY package*.json /app
RUN npm install
COPY . /app
ENV PORT=80
ENV DB_USER=postgres
ENV DB_PORT=5432
ENV DB_NAME=premier-league
ENV DB_PASSWORD=coyg
ENV DB_HOST=premier-league-db
EXPOSE 80
CMD ["node", "index.js"]