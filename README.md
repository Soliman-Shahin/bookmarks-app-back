# Bookmarks App · API

REST API for a bookmarks manager, with users, bookmarks and tags under `/v1`.

Frontend: [bookmarks-app-front](https://github.com/Soliman-Shahin/bookmarks-app-front)

## Built with

Node.js · Express · TypeScript · MongoDB (Mongoose) · JWT

## Run locally

Create a `.env` file:

```bash
MONGO_URI=mongodb://localhost:27017/bookmarks
ACCESS_TOKEN_SECRET=change-me
PORT=3000
```

```bash
npm install
npm run dev      # http://localhost:3000
```
