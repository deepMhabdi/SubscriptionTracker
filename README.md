# 📬 Subscription Tracker

A Node.js mini project that helps manage user subscriptions and send timely reminders using MongoDB, Express, and Upstash serverless workflows. It integrates **Arcjet** for enhanced request inspection and security.

---

## 🚀 Features

- 🔐 **Authentication & Authorization** – Secure signup/login with JWT and hashed passwords
- 💾 **MongoDB Integration** – Persistent subscription data and user records
- 📦 **Modular API Routes** – Clean REST API structure (Users, Auth, Subscription, Workflow)
- 📡 **Upstash Workflows** – Serverless reminders using Upstash Scheduler & Edge Functions
- 🛡 **Arcjet Middleware** – Intelligent request protection and rate limiting
- 📧 **Email Notifications** – Sends reminder emails before subscription ends

---

## 📁 Project Structure

```
SubscriptionTracker/
├── app.js                      # Main app entry
├── config/                     # Environment variable configs
├── controllers/                # Business logic
├── middlewares/               # Custom middleware (e.g., Arcjet)
├── models/                     # Mongoose schemas
├── routes/                     # API routing
├── services/                   # Email + Upstash handlers
├── utils/                      # Utility functions
└── workflow/                   # Serverless Upstash logic
```

---

## 📦 Tech Stack

| Tech           | Description |
|----------------|-------------|
| **Node.js**    | Runtime for JS server |
| **Express**    | Web framework |
| **MongoDB + Mongoose** | Database & ODM |
| **JWT**        | Auth tokens |
| **Bcrypt.js**  | Password hashing |
| **Nodemailer** | Send reminder emails |
| **Arcjet**     | Request inspection & protection |
| **Upstash**    | Serverless workflows with Redis and Cron Jobs |

---

## 🔍 What is Arcjet?

[Arcjet](https://arcjet.com/) is a request inspection tool that helps protect web APIs from abuse and misuse by rate-limiting or blocking suspicious traffic. You used:

```js
import arcjetMiddleware from './middlewares/arcjet.middleware.js';
app.use(arcjetMiddleware);
```

This integrates Arcjet’s inspection to monitor and limit abusive requests (DDoS, bots, etc.).

---

## ☁️ What is Upstash?

[Upstash](https://upstash.com/) is a serverless Redis and Kafka provider. In your project, it's used for **scheduled reminders** via the `@upstash/workflow` package.

You defined scheduled jobs that:
- Automatically trigger before a subscription expires (7, 5, 2, and 1 day before)
- Send out email notifications using Nodemailer

Sample Upstash handler:

```js
import { serve } from '@upstash/workflow/express'
...
export const sendReminders = serve(async (context) => {
    const { subscriptionId } = context.requestPayload;
    ...
});
```

---

## 📦 Setup Instructions

### 1. Clone the Repo

```bash
git clone https://github.com/your-username/subscription-tracker.git
cd subscription-tracker
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Variables

Create a `.env` file in `/config` or root with the following variables:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
EMAIL_USER=your_email@example.com
EMAIL_PASS=your_password
```

### 4. Run in Development

```bash
npm run dev
```

---

## 🔄 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/auth/register` | Register user |
| `POST` | `/api/v1/auth/login`    | Login user |
| `GET`  | `/api/v1/users/profile` | Get user profile |
| `POST` | `/api/v1/subscription/create` | Create a subscription |
| `GET`  | `/api/v1/subscription/` | Get subscriptions |
| `POST` | `/api/v1/workflows/reminder` | Trigger reminders |

---

## 📧 Subscription Reminder Flow

- Subscriptions have expiry dates.
- On creation, Upstash schedules multiple reminder jobs via Cron.
- On each reminder date, an Upstash workflow triggers an email to the user.

---

## ✨ Future Improvements

- Add a frontend dashboard
- Admin panel for monitoring subscriptions
- Multi-language support for reminder emails
- Retry mechanism for failed jobs

---

## 🧑‍💻 Author

**Deep Mhabdi**  
Web Developer | AI Learner | Open Source Enthusiast
