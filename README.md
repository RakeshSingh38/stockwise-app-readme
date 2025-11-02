<div align="center">
  <br />

  <h3 align="center">Stock Wise — Real-Time Stock Tracking & AI-Powered Alerts</h3>

   <div align="center">
     A modern stock market tracking app with real-time alerts, AI-powered daily digests, and Telegram notifications. Built with Next.js, Better Auth, MongoDB, and Inngest.
    </div>
    <br />
</div>

> **🔒 PRIVATE PROJECT**
>
> This repository contains proprietary code. If you're interested in viewing the code, learning from it, or collaborating, please
>
> **[contact Rakesh Singh](mailto:rakesh@iamrakesh.codes)**.

<div align="center">
  <div>
    <img src="https://img.shields.io/badge/-Next.js-black?style=for-the-badge&logoColor=white&logo=next.js&color=black"/>
    <img src="https://img.shields.io/badge/-Better Auth-black?style=for-the-badge&logoColor=white&logo=betterauth&color=black"/>
<img src="https://img.shields.io/badge/-Shadcn-black?style=for-the-badge&logoColor=white&logo=shadcnui&color=black"/>
<img src="https://img.shields.io/badge/-Inngest-black?style=for-the-badge&logoColor=white&logo=inngest&color=black"/><br/>

<img src="https://img.shields.io/badge/-MongoDB-black?style=for-the-badge&logoColor=white&logo=mongodb&color=00A35C"/>
<img src="https://img.shields.io/badge/-CodeRabbit-black?style=for-the-badge&logoColor=white&logo=coderabbit&color=9146FF"/>
<img src="https://img.shields.io/badge/-TailwindCSS-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=38B2AC"/>
<img src="https://img.shields.io/badge/-TypeScript-black?style=for-the-badge&logoColor=white&logo=typescript&color=3178C6"/>

  </div>
</div>

## 📋 <a name="table">Table of Contents</a>

1. ✨ [Introduction](#introduction)
2. ⚙️ [Tech Stack](#tech-stack)
3. 🔋 [Features](#features)
4. 🚀 [Key Workflows](#workflows)
5. 🤸 [Quick Start](#quick-start)
6. 📸 [Screenshots](#screenshots)
7. 🚀 [Deployment](#deployment)

## 🚨 About This Project

Stock Wise is a production-ready stock market tracking application that combines
real-time financial data with AI-powered insights and automated notifications.
Whether you're a day trader, long-term investor, or financial analyst, Stock
Wise helps you make data-driven decisions with intelligent alerts, daily market
summaries, and comprehensive portfolio management.

**Live Features:**

-   ✅ Google OAuth authentication
-   ✅ Real-time stock data from Finnhub & Indian market APIs
-   ✅ AI-powered daily market digests with Gemini
-   ✅ Telegram & email alerts for price targets
-   ✅ Automated background jobs with Inngest (every 5 minutes)
-   ✅ MongoDB persistence with Mongoose
-   ✅ Production deployment on Vercel

## <a name="introduction">✨ Introduction</a>

**Stock Wise** is a modern, full-featured stock market tracking platform built
with cutting-edge technologies. It enables users to:

-   📊 **Track real-time stock prices** with interactive charts
-   🔔 **Set intelligent alerts** (price targets, percentage changes)
-   📧 **Receive daily AI-powered market summaries** via email
-   📱 **Get Telegram notifications** for price alerts
-   📈 **Manage watchlists and portfolios** with ease
-   🔐 **Secure authentication** with Google OAuth
-   ⚡ **Automated background jobs** running 24/7 on Inngest

This is a **production-ready** application deployed on Vercel with real
databases, APIs, and scheduled workflows. Perfect for developers who want to
learn full-stack development or build their own financial tracking platform.

## <a name="tech-stack">⚙️ Tech Stack</a>

-   **[Better Auth](https://www.better-auth.com/)** — Modern authentication with
    Google OAuth, email/password login, session management, and secure
    cookie-based authentication.

-   **[Inngest](https://www.inngest.com/)** — Serverless event-driven workflows
    for reliable background jobs. Powers daily 12 PM market digests and 5-minute
    price alert checks.

-   **[Finnhub API](https://finnhub.io/)** — Real-time stock market data,
    company news, quotes, and financial metrics for US & international stocks.

-   **[Indian Stock APIs](https://rapidapi.com/SoftwareBySharma/api/stock-market-data)**
    — Real-time data for Indian stocks (NSE/BSE) including price, volume, and
    market data.

-   **[MongoDB](https://www.mongodb.com/)** — NoSQL database for storing users,
    alerts, watchlists, and holdings with Mongoose ODM.

-   **[Gemini AI](https://ai.google.dev/)** — Google's AI model used to generate
    personalized market summaries and news digests via Inngest.

-   **[Inbound.new](https://inbound.new/)** — Email delivery service for sending
    market digests, price alerts, and notifications.

-   **[Telegram Bot API](https://core.telegram.org/bots/api)** — Send real-time
    price alerts and notifications directly to Telegram.

-   **[Next.js 15](https://nextjs.org/)** — React framework with App Router,
    Server Components, and built-in API routes.

-   **[Shadcn/ui](https://ui.shadcn.com/)** — Beautiful, accessible React
    components built on Radix UI and Tailwind CSS.

-   **[TailwindCSS](https://tailwindcss.com/)** — Utility-first CSS framework
    for rapid, responsive UI development.

-   **[TypeScript](https://www.typescriptlang.org/)** — Type-safe JavaScript for
    scalable, maintainable code.

## <a name="features">🔋 Features</a>

### � Dashboard & Tracking

-   **Real-time Stock Dashboard** — View live prices, market trends, and
    performance metrics
-   **Interactive Charts** — Line and candlestick charts with historical data
-   **Watchlist Management** — Create custom watchlists and track favorite
    stocks
-   **Portfolio Tracking** — Monitor holdings, average cost, and gains/losses
-   **Search & Filter** — Quick search across thousands of stocks

### 🔔 Intelligent Alerts

-   **Price Target Alerts** — Get notified when stocks hit specific price levels
-   **Percentage Change Alerts** — Alert on significant daily movements
-   **Multi-Channel Notifications** — Email + Telegram alerts
-   **Customizable Triggers** — Above/below thresholds with auto-disable on
    trigger

### 🤖 AI-Powered Intelligence

-   **Daily Market Digests** — AI-summarized news delivered via email every
    morning at 12 PM
-   **Personalized Summaries** — Digests include only stocks from your watchlist
-   **Market Insights** — Company data, PE ratios, market cap, and analyst
    ratings
-   **Fallback to General News** — If watchlist is empty, get general market
    news

### 🔐 Authentication & Security

-   **Google OAuth** — One-click sign-in with Google
-   **Email/Password Login** — Traditional authentication with secure hashing
-   **Session Management** — Cookie-based sessions with Better Auth
-   **Protected Routes** — Only authenticated users can access features

### ⚡ Automation & Workflows

-   **Inngest Cron Jobs** — Scheduled background tasks running on Inngest cloud
-   **Price Alert Checker** — Runs every 5 minutes to check alert conditions
-   **Daily Digest Sender** — Runs every day at 12 PM UTC
-   **Email Delivery** — Via Inbound.new API with HTML templates
-   **Telegram Notifications** — Real-time alerts to your Telegram chat

### 📱 Multi-Platform Support

-   **Responsive Web UI** — Works on desktop, tablet, and mobile
-   **Dark Mode** — Beautiful dark theme for easy night viewing
-   **Telegram Bot** — Access alerts directly in your Telegram account
-   **Email Summaries** — Daily market summaries in your inbox

### 💾 Data Management

-   **MongoDB Database** — Persistent storage for users, alerts, watchlists
-   **User Profiles** — Store preferences, investment goals, risk tolerance
-   **Alert History** — Track all alerts and their trigger history
-   **Audit Logging** — Track all user actions and system events

## <a name="workflows">🚀 Key Workflows</a>

### 1️⃣ Daily Market Digest (Automated)

```
Every Day at 12 PM UTC:
┌─────────────────────────────────────────────────────┐
│ 1. Inngest cron job triggers                        │
│ 2. Fetch all app users from MongoDB                 │
│ 3. Get user's watchlist stocks                      │
│ 4. Fetch news from Finnhub API                      │
│ 5. AI summarizes with Gemini (6 articles max)       │
│ 6. Email sent via Inbound.new API                   │
│ 7. User receives beautiful HTML email digest        │
└─────────────────────────────────────────────────────┘
Result: "📈 Market News Summary Today" email
```

### 2️⃣ Price Alert Checking (Every 5 Minutes)

```
Every 5 Minutes:
┌─────────────────────────────────────────────────────┐
│ 1. Inngest fetches all active alerts                │
│ 2. Group alerts by symbol (optimize API calls)      │
│ 3. Fetch current prices from Finnhub                │
│ 4. Check each alert condition (above/below)         │
│ 5. If triggered:                                    │
│    a. Send email via Inbound.new                    │
│    b. Send Telegram notification                    │
│ 6. Mark alert as triggered                          │
└─────────────────────────────────────────────────────┘
Result: User gets instant notification
```

### 3️⃣ User Sign-Up Flow

```
User Signs Up:
┌─────────────────────────────────────────────────────┐
│ 1. Google OAuth callback → Better Auth              │
│ 2. Create user in MongoDB                           │
│ 3. Trigger "app/user.created" Inngest event         │
│ 4. AI generates personalized welcome message        │
│ 5. Inbound.new sends welcome email                  │
│ 6. User redirected to dashboard                     │
└─────────────────────────────────────────────────────┘
Result: Welcome email with AI-generated intro
```

### 4️⃣ Alert Creation Flow

```
User Creates Alert:
┌─────────────────────────────────────────────────────┐
│ 1. User enters: Symbol, Type, Target Price          │
│ 2. Optional: Add Telegram Chat ID                   │
│ 3. Alert saved in MongoDB                           │
│ 4. User sees "Alert created" toast                  │
│ 5. Every 5 min: Background job checks condition     │
│ 6. When triggered: Email + Telegram sent            │
└─────────────────────────────────────────────────────┘
Result: Multi-channel alert notifications
```

## <a name="quick-start">📚 Quick Start</a>

Follow these steps to set up the project locally on your machine.

**Prerequisites**

Make sure you have the following installed on your machine:

-   [Git](https://git-scm.com/)
-   [Node.js](https://nodejs.org/en)
-   [npm](https://www.npmjs.com/) (Node Package Manager)

**Cloning the Repository**

```bash
git clone https://github.com/rakeshsingh38/stockwise-app.git
cd stockwise-app
```

**Installation**

Install the project dependencies using npm:

```bash
npm install
```

**Set Up Environment Variables**

Create a new file named `.env.local` in the root of your project:

```bash
# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/yourDB_name?retryWrites=true&w=majority

# Better Auth (Authentication)
BETTER_AUTH_SECRET=your-secret-key-here
BETTER_AUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-client-secret

# Inngest (Background Jobs)
INNGEST_API_KEY=signkey-prod-xxxxx
INNGEST_EVENT_KEY=your-event-key

# AI (Gemini for Market Summaries)
GEMINI_API_KEY=your-gemini-api-key

# Email Delivery (Inbound.new)
INBOUND_API_KEY=your-inbound-api-key
INBOUND_FROM_EMAIL=noreply@yourdomain.com

# Stock Data (Finnhub API)
NEXT_PUBLIC_FINNHUB_API_KEY=your-finnhub-key
FINNHUB_API_KEY=your-finnhub-key

# Indian Stock Data (Optional)
INDIAN_API_KEY=your-indian-api-key

# Telegram Bot (Optional)
TELEGRAM_BOT_TOKEN=your-telegram-bot-token
```

**How to Get API Keys:**

1. **MongoDB** —
   [Create Atlas Cluster](https://www.mongodb.com/products/platform/atlas-database)
2. **Google OAuth** — [Google Cloud Console](https://console.cloud.google.com/)
3. **Finnhub** — [Finnhub.io](https://finnhub.io/)
4. **Inngest** — [Inngest.com](https://www.inngest.com/)
5. **Gemini AI** — [Google AI Studio](https://aistudio.google.com/)
6. **Inbound.new** — [Inbound.new](https://inbound.new/)
7. **Telegram** — [@BotFather](https://t.me/botfather) on Telegram

**Running the Project Locally**

Open **two terminal windows**:

**Terminal 1 — Start the Next.js Dev Server:**

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

**Terminal 2 — Start Inngest Dev Server (for background jobs):**

```bash
npx inngest-cli@latest dev
```

This allows you to:

-   Test background jobs locally
-   See real-time job execution
-   Monitor alert triggers and email sends

**Testing the App Locally**

1. Go to [http://localhost:3000](http://localhost:3000)
2. Click "Sign in with Google"
3. Create a watchlist and add stocks
4. Create a price alert
5. Check Telegram/email for notifications

**Test Email Digest Locally**

Run the standalone digest test script:

```bash
npm run test:digest:standalone
```

## <a name="deployment">🚀 Deployment to Vercel</a>

**Stock Wise is production-ready and deployed on Vercel!** Here's how to deploy:

### Prerequisites for Deployment

-   All environment variables configured (see `.env.local` section)
-   Inngest API keys (for background jobs)
-   MongoDB Atlas cluster (cloud database)

### Step 1: Push to GitHub

```bash
git add .
git commit -m "Add Stock Wise app"
git push origin main
```

### Step 2: Connect to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Select your GitHub repository
4. Select `Next.js` as framework

### Step 3: Add Environment Variables

In Vercel Dashboard → Settings → Environment Variables, add all variables from
`.env.local`:

```
MONGODB_URI
BETTER_AUTH_SECRET
BETTER_AUTH_URL
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
INNGEST_API_KEY
INNGEST_EVENT_KEY
GEMINI_API_KEY
INBOUND_API_KEY
INBOUND_FROM_EMAIL
NEXT_PUBLIC_FINNHUB_API_KEY
FINNHUB_API_KEY
INDIAN_API_KEY
TELEGRAM_BOT_TOKEN
NEXT_PUBLIC_BETTER_AUTH_URL (set to your Vercel URL)
```

### Step 4: Deploy

```bash
vercel --prod
```

### Step 5: Verify Deployment

-   ✅ Check [https://your-app.vercel.app](https://your-app.vercel.app)
-   ✅ Test Google OAuth sign-in
-   ✅ Monitor Inngest dashboard for background jobs
-   ✅ Check for daily email digests at 12 PM UTC

**Important Notes:**

-   Inngest needs `INNGEST_EVENT_KEY` to discover your functions
-   Email domain must be verified in Inbound.new
-   Google redirect URI must include
    `https://your-app.vercel.app/api/auth/callback/google`

---

## <a name="screenshots">📸 Screenshots</a>

### Dashboard

-   Real-time stock prices and charts
-   Watchlist management
-   Portfolio overview

### Alerts

-   Create price target alerts
-   Multi-channel notifications
-   Alert history and management

### Settings

-   Telegram connection setup
-   User preferences
-   Profile management

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 💬 Support

For issues, questions, or feature requests, please:

1. Check existing GitHub issues
2. Create a new issue with detailed description
3. Include error logs and screenshots

---

## 📊 Project Statistics

| Metric                | Count                                             |
| --------------------- | ------------------------------------------------- |
| **Pages**             | 8+ (Dashboard, Portfolio, Alerts, Settings, etc.) |
| **API Endpoints**     | 15+ (Auth, Alerts, Watchlist, Analytics)          |
| **Database Models**   | 5 (User, Alert, Watchlist, Holding, Session)      |
| **Inngest Functions** | 3 (Sign-up email, Daily digest, Price alerts)     |
| **Background Jobs**   | 2 (Daily @ 12 PM, Every 5 minutes)                |
| **Supported APIs**    | 4 (Finnhub, Indian API, Telegram, Inbound)        |
| **AI Models**         | Gemini 2.5 Flash Lite                             |
| **Deployment**        | Vercel (Serverless)                               |

---

**Made with ❤️ by [Rakesh Singh](https://iamrakesh.codes) |
[Email](mailto:rakesh@iamrakesh.codes) |
[LinkedIn](https://linkedin.com/in/rakeshsingh61)**
