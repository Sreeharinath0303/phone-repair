# Phone Repair Portal

A web application for booking repairs and following a device from service request to completion. Customers can track their requests, while technicians and administrators manage bookings, quotations and orders.

**React · Vite · Node.js · Express · MongoDB**

[Frontend](./frontend/) · [API entry point](./backend/server.js) · [Portfolio](https://github.com/Sreeharinath0303/sreeharinath0303.github.io)

## Follow a repair

| Stage | What happens | API areas |
| --- | --- | --- |
| Booking | A customer requests a repair and schedules service. | `/api/bookings`, `/api/customers` |
| Quotation | Staff prepare pricing and manage the repair order. | `/api/quotations`, `/api/orders` |
| Tracking | The customer checks the repair status and can leave feedback. | `/api/tracking`, `/api/feedback` |

## Local development

Use Node.js compatible with the [frontend dependencies](./frontend/package.json), npm and a development MongoDB database. From the repository root, install dependencies for the launcher and both applications.

```sh
npm install
npm --prefix backend install
npm --prefix frontend install
```

In `backend/.env`, set `MONGO_URI` to your development database connection string and `JWT_SECRET` to a unique local secret. Keep credentials out of version control. Set `CLIENT_URL` to the frontend origin if needed.

Run `npm run dev` from the root to start both processes. The default addresses are [the web app](http://localhost:3000) and [the API health check](http://localhost:5000/api/health). Use the ports printed in the terminal if either default is busy.

## Check a change

- Run `npm --prefix frontend run build` to produce the frontend bundle.
- With test data, create a booking and check that staff can find it.
- Change the repair status and verify that the customer sees the update after reloading.
