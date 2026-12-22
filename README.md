# Restaurant Manager API

A TypeScript REST API that stores restaurants, customers and orders in PostgreSQL. Express routes handle HTTP requests and Prisma maps the records to database tables.

## Run locally

Use Node.js, npm and an empty PostgreSQL database. Set `DATABASE_URL` to its connection string in your local environment. Keep credentials out of Git.

The package runs a seed script on install. Skip that hook on the first install so Prisma can create the tables before any sample data is written.

```sh
npm install --ignore-scripts
npx prisma generate
npx prisma migrate deploy
npm run seed
npm run dev
```

Review [the schema](prisma/schema.prisma) before changing the data model. Use a separate database for experiments.

## Check the API

With the default port, try these read-only requests after starting the server.

```sh
curl http://localhost:3000/restaurant-manager/customers
curl http://localhost:3000/restaurant-manager/restaurants
```

To follow an order from creation to retrieval, inspect `POST /orders` and `GET /orders/:id` in [public-api.ts](src/routes/public-api.ts). Both routes use the same `/restaurant-manager` prefix.
