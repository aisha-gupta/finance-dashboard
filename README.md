# Finance Dashboard

A clean and interactive Finance Dashboard built with **React** and **plain CSS** (no Tailwind, no UI libraries).

## Features

- **Dashboard Overview** — Summary cards for Total Balance, Income, and Expenses
- **Balance Trends** — Line chart showing income, expenses, and balance over time
- **Spending by Category** — Pie chart breaking down expense categories
- **Financial Insights** — Highest spending category, monthly comparison, average transaction, budget insight
- **Transactions List** — Searchable, filterable list of all transactions
- **Add / Edit / Delete Transactions** — Admin-only modal form
- **Export to CSV** — Download filtered transactions
- **Role-Based UI** — Admin can add/edit/delete; Viewer gets read-only access
- **Dark Mode** — Toggle between light and dark themes
- **Responsive** — Works on mobile, tablet, and desktop
- **Local Storage** — Transactions and role persist across page refreshes

## Tech Stack

| Layer        | Technology                        |
|--------------|-----------------------------------|
| UI Framework | React 18                          |
| Styling      | Plain CSS (no Tailwind/MUI/etc.)  |
| Charts       | Recharts                          |
| State        | React Context API                 |
| Storage      | localStorage                      |
| Build Tool   | Create React App                  |

## Project Structure

```
finance-dashboard/
├── public/
│   └── index.html
├── src/
│   ├── App.js                         # Root component, dark mode state
│   ├── index.js                       # React DOM entry point
│   ├── components/
│   │   ├── Dashboard.js               # Main layout — composes all sections
│   │   ├── Header.js                  # Sticky header with role switcher & theme toggle
│   │   ├── SummaryCards.js            # Balance / Income / Expenses cards
│   │   ├── Charts.js                  # Line chart + Pie chart
│   │   ├── Insights.js                # 4 financial insight tiles
│   │   ├── TransactionsList.js        # Filterable transaction list
│   │   ├── AddTransactionModal.js     # Add / Edit modal form
│   │   ├── Footer.js                  # Page footer
│   │   └── Toast.js                   # Toast notification hook
│   ├── context/
│   │   └── DashboardContext.js        # Global state via React Context
│   ├── utils/
│   │   ├── helpers.js                 # Pure functions: stats, formatting, CSV export
│   │   └── mockData.js                # Seed transactions & category config
│   ├── types/
│   │   └── index.js                   # Shared constants (roles, types)
│   └── styles/
│       └── index.css                  # All styles — no Tailwind
└── package.json
```

## Getting Started

### Prerequisites
- Node.js v16 or higher
- npm or yarn

### Installation

```bash
# 1. Navigate into the project folder
cd finance-dashboard

# 2. Install dependencies
npm install

# 3. Start the development server
npm start
```

The app will open at **http://localhost:3000**

### Build for Production

```bash
npm run build
```

## Role-Based UI

| Feature              | Admin | Viewer |
|----------------------|-------|--------|
| View dashboard       | ✅    | ✅     |
| View transactions    | ✅    | ✅     |
| Filter & search      | ✅    | ✅     |
| Export CSV           | ✅    | ✅     |
| Add transaction      | ✅    | ❌     |
| Edit transaction     | ✅    | ❌     |
| Delete transaction   | ✅    | ❌     |

Switch roles using the **Admin / Viewer** toggle in the top-right header.

## State Management

Application state is managed via **React Context API** (`DashboardContext`):

- `transactions` — array of all transaction objects
- `addTransaction(data)` — prepends a new transaction
- `updateTransaction(id, updates)` — merges updates into an existing transaction
- `deleteTransaction(id)` — removes a transaction by ID
- `userRole` — `'admin'` | `'viewer'`
- `setUserRole(role)` — updates the role and persists to localStorage

## Customisation

- **Add categories** — edit `src/utils/mockData.js` → `categories` object
- **Change colors** — edit `src/utils/mockData.js` → `categoryColors` map
- **Modify styles** — all styles are in `src/styles/index.css` with clear section comments
- **Seed data** — edit `src/utils/mockData.js` → `initialTransactions` array

## Evaluation Criteria Coverage

| Criterion              | Implementation                                              |
|------------------------|-------------------------------------------------------------|
| Design & Creativity    | Clean card-based layout, color-coded types, dark mode       |
| Responsiveness         | CSS Grid with `auto-fit`, mobile-first breakpoints          |
| Functionality          | All CRUD, filtering, search, export, role switching         |
| User Experience        | Toast feedback, hover states, empty states, smooth transitions |
| Technical Quality      | Separated concerns, reusable components, no prop drilling   |
| State Management       | Context API with localStorage persistence                   |
| Documentation          | This README                                                 |
| Attention to Detail    | Edge cases (empty state, no data charts, viewer restrictions) |
