# js-fs

A small Express and MongoDB CRUD API for subscribers. A learning demo.

## Running locally

Needs Node 24 and a MongoDB server.

```sh
cd server
npm ci
echo "DATABASE_URL=mongodb://127.0.0.1:27017/subscribers" > .env
npm run dev
```

`client/route.http` has sample requests.
