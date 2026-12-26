# Flower Mart API

A small REST API for a flower shop, built with Node.js, Express and MongoDB. It serves the product list and handles the cart.

This is my backend prototype. The full app was built with a team in [Flower_Mart](https://github.com/Disa44ay/Flower_Mart).

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/items` | List all flowers |
| GET | `/cart` | List the items in the cart |
| POST | `/cart/:id` | Add an item to the cart |
| DELETE | `/cart/:id` | Remove a cart entry |

Adding an item that is already in the cart returns an error, so the cart has no duplicates.

## Run it

1. Clone the repository, then run `cd server` and `npm install`.
2. Create `server/.env` with `MONGO_URI` set to your MongoDB connection string.
3. Run `node index.js`. The API starts on port 5000.

## Limits

- There is one shared cart, because the prototype has no user accounts.
- The `client` folder is a placeholder. The React interface is in the team repository.

## Tech

Node.js, Express, MongoDB, Mongoose
