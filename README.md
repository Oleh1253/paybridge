# Paybridge

Paybridge is a simple, fast, and powerful microservice for **Paynow, PayPal, and Stripe** payments.

Think of it as a box that handles payments. You can query transactions, create new ones, and get webhooks for status updates.

## Table of Contents

- #paybridge
- #supported-payment-methods
- #tech-stack
- #architecture
- #installation
  - #add-a-user
  - #get-a-token
  - #making-authenticated-requests

## Supported Payment Methods

1. **Paynow** ✅
2. **PayPal** ✅
3. **Stripe** ✅

## Tech Stack

1. **Hono**
2. **Kysely - ORM**
3. **Postgres - Database**
4. **Axios - Webhooks**

## Architecture

Paybridge uses a layered architecture.

![Papapi Architecture](public/images/architecture.png)

## Installation

### Step 1: Clone the Repository

```bash
$ git clone https://github.com/oleh1253/paybridge
```

### Step 2: Install Dependencies

```bash
$ cd paybridge
$ npm i
```

### Step 3: Configure Environment Variables

Configure your environment variables in `config/default.json` and `config/production.json`.

### Step 4: Run the Server

```bash
$ npm run dev
```

### Step 5: Start a Dev Database

```sh
$ wasp db start
```

If you installed Docker as root, run this before `wasp db start`:

```sh
$ su - your-username
```

## Add a User

Send a POST request to `/users` with the following data:

```json
{
  "name": "John Doe",
  "email": "johndoe@email.com",
  "password": "password"
}
```

## Get a Token

Send a POST request to `/authentication` with the following data:

```json
{
    "strategy": "password",
    "email": "johndoe@email.com",
    "password": "password"
}
```

## Making Authenticated Requests

Set the `Authorization` header to the token (accessToken) you got from `/authentication`:

```json
{
    "Authorization": "Bearer <token>"
}
```