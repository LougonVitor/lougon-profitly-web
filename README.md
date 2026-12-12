# 📊 Profitly Web

Web app for **Profitly**, an investment and personal finance platform focused on the Brazilian market (B3). It brings together portfolio tracking, asset analysis and budgeting in a single dashboard.

> ⚙️ Back-end: [lougon-profitly-api](https://github.com/LougonVitor/lougon-profitly-api) · 🌐 Landing page: [lougon.tech/profitly](https://lougon.tech/profitly)

---

## 📷 Preview

| Investment wallet | Stock analysis |
| --- | --- |
| ![Investment wallet](docs/images/inv-wallet.jpg) | ![Stock analysis](docs/images/inv-stock-analysis.jpg) |

| Stock comparator | Personal finance |
| --- | --- |
| ![Stock comparator](docs/images/inv-stock-comparator.jpg) | ![Personal finance](docs/images/fin-hero.jpg) |

| Expenses | Goals |
| --- | --- |
| ![Expenses](docs/images/fin-expenses.jpg) | ![Goals](docs/images/fin-goals.jpg) |

---

## ✨ Features

- **Dashboard:** market overview, ticker tape, Ibovespa and news.
- **Asset analysis:** dedicated pages for stocks, FIIs, listed funds, Tesouro Direto bonds and crypto, with charts, indicators, dividends and peer comparison.
- **Compare:** side-by-side comparison between assets.
- **Wallet:** multiple wallets, positions, entries, redemptions, fixed income and B3 statement import.
- **Finance:** income, expenses, budget limits and monthly history.
- **Google sign-in**, light/dark theme and **3 languages** (Portuguese, English and Spanish).

## 🗺️ Pages

| Route | Page |
| --- | --- |
| `/` | Dashboard |
| `/ticker/:symbol` | Asset analysis |
| `/comparar` | Compare assets |
| `/wallet` | Investment wallet (login required) |
| `/finance` | Personal finance (login required) |

## 📂 Project Structure

```
profitly-web/src/
├── components/   # Reusable UI: modals, tables, cards, charts, header
├── hooks/        # Data hooks (wallets, quotes, analysis per asset type)
├── i18n/         # Translations (pt, en, es) and theme context
├── lib/          # Axios client with JWT interceptor
├── pages/        # Dashboard, TickerAnalysis, Compare, Wallet, Finance
└── types/        # TypeScript models for API responses
```

## 🛠️ Tech Stack

- **React 19** ⚛️
- **TypeScript** 🔷
- **Vite** ⚡
- **React Router** 🧭
- **Recharts** 📈
- **Axios** 🔌
- **Google OAuth** (`@react-oauth/google`) 🔐

## 🚀 Running Locally

```sh
cd profitly-web
npm install
npm run dev
```

Create a `.env` file to point to the API:

```env
VITE_API_BASE_URL=http://localhost:8080
VITE_GOOGLE_CLIENT_ID=your-google-client-id
```

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the dev server at http://localhost:5173 |
| `npm run build` | Type-checks and builds for production |
| `npm run lint` | Runs ESLint |
| `npm run preview` | Serves the production build |

---

Made with ❤️ and **React** by [VitorLougon](https://github.com/LougonVitor)! 🚀
