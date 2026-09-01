# 💸 Splittr

Splittr is a full-stack expense management application for recording shared expenses, splitting bills, tracking balances, managing groups, and settling outstanding amounts.

![Splittr Landing Page](https://github.com/user-attachments/assets/71ac804c-3178-452a-b04f-3c2d5068e6eb)

### 🔗 Live App

[gosplittr.vercel.app](https://gosplittr.vercel.app)

---

## Features

### Expense Management

- Create and manage personal and shared expenses.
- Select the user who paid for an expense.
- Add multiple participants to an expense.
- Categorise expenses and assign dates.
- Support multiple splitting methods:
  - Equal split
  - Percentage split
  - Exact amount split
- Validate that participant shares match the original expense amount.

### Balance Tracking

- Track how much you owe other users.
- Track how much other users owe you.
- Calculate net balances between users.
- Account for settlements when calculating outstanding balances.
- View person-wise outstanding amounts.

### Groups

- Create groups for trips, roommates, friends, teams, or other shared expenses.
- Add and manage group members.
- Assign group member roles such as admin and member.
- Create expenses associated with a group.
- View group-specific expenses and balances.
- Calculate who owes whom within a group.

### Settlements

- Record repayments between users.
- Support group and non-group settlements.
- Store settlement amount, date, note, payer, receiver, and related expenses.
- Automatically reflect settlements in outstanding balances.
- Prevent invalid settlements such as paying yourself or creating settlements without the required permissions.

### Dashboard & Analytics

- Total amount owed.
- Total amount to receive.
- Net balance.
- Person-wise balances.
- Year-to-date spending.
- Monthly spending breakdown.
- Group balances.
- Spending visualisations using charts.

### Authentication & Protected Routes

Authentication is handled through Clerk. Protected application routes include:

- `/dashboard`
- `/expenses`
- `/contacts`
- `/groups`
- `/personal`
- `/settlements`

Unauthenticated users attempting to access protected routes are redirected to sign in through Clerk middleware.

### Contacts & User Search

- Search users by name or email.
- Search uses Convex indexes for the relevant fields.
- The currently authenticated user is excluded from search results.
- Contacts can be used when selecting participants for expenses and groups.

### Automated Payment Reminders

Splittr uses Inngest for scheduled background jobs.

The payment reminder workflow:

1. Finds users with outstanding balances.
2. Retrieves their pending debts.
3. Builds a personalised HTML email.
4. Sends the reminder through Resend.
5. Records the success or failure of each email operation.

The current job is scheduled to run at **08:00 on the first day of every month**.

<img width="594" height="363" alt="Automated Payment Reminder" src="https://github.com/user-attachments/assets/15ffef72-5b04-4c8a-aea1-872f079789c0" />

### AI-Powered Spending Insights

Splittr generates monthly spending insights using Google Gemini.

The workflow:

1. Finds users with expense activity.
2. Retrieves their monthly expenses.
3. Calculates total spending and category-wise spending.
4. Sends the structured expense data to Gemini.
5. Generates insights covering monthly overview, top categories, unusual patterns, saving opportunities, and recommendations.
6. Sends the generated report to the user through Resend.

The current implementation uses `gemini-1.5-flash` and runs as a scheduled Inngest function.

<img width="1442" height="661" alt="AI Spending Insight - Section 1" src="https://github.com/user-attachments/assets/b099637e-13e2-48a3-ba03-2ad5f24feb8e" />

<img width="1549" height="456" alt="AI Spending Insight - Section 2" src="https://github.com/user-attachments/assets/66818257-08c6-4372-9c50-452635128d1a" />

---

## How Balance Calculation Works

Splittr calculates balances from expenses and settlements rather than simply displaying individual transactions.

For example:

```text
A owes B ₹500
B owes A ₹200

Net balance:
A owes B ₹300
```

For groups, the application builds a pair-wise ledger from expense obligations and settlements and nets opposite obligations between the same users.

This allows the application to display the remaining amount that actually needs to be settled instead of showing every historical transaction independently.

---

## Architecture

```text
                         ┌──────────────────────┐
                         │      Next.js UI       │
                         │ React + App Router    │
                         └──────────┬───────────┘
                                    │
                              Clerk Auth
                                    │
                         ┌──────────▼───────────┐
                         │    Next.js Server     │
                         │ Middleware / Routes   │
                         └──────────┬───────────┘
                                    │
                           Convex Queries /
                           Mutations / Actions
                                    │
             ┌──────────────────────┼─────────────────────┐
             │                      │                     │
      ┌──────▼──────┐       ┌──────▼──────┐       ┌──────▼──────┐
      │   Convex    │       │   Inngest   │       │   Resend    │
      │  Database   │       │  Workflows  │       │   Email     │
      └─────────────┘       └──────┬──────┘       └─────────────┘
                                   │
                              ┌────▼────┐
                              │ Gemini  │
                              │   AI    │
                              └─────────┘
```

### Application Flow

```text
User Action
    │
    ▼
Next.js / React UI
    │
    ▼
Convex Query or Mutation
    │
    ├── Authenticate user
    ├── Check permissions
    ├── Validate input
    ├── Apply business logic
    └── Read / write data
    │
    ▼
Convex Database
    │
    ▼
Reactive UI update
```

Scheduled workflows run independently:

```text
Inngest Cron
     │
     ├── Payment Reminders
     │       └── Convex → Resend
     │
     └── Spending Insights
             └── Convex → Gemini → Resend
```

---

## Data Model

The Convex schema contains four main tables.

### Users

Stores the application-level user associated with a Clerk identity.

```text
users
├── name
├── email
├── tokenIdentifier
└── imageUrl
```

Indexes are provided for searching users by name and email.

### Expenses

```text
expenses
├── description
├── amount
├── category
├── date
├── paidByUserId
├── splitType
├── splits[]
├── groupId
└── createdBy
```

Each split contains:

```text
split
├── userId
├── amount
└── paid
```

### Groups

```text
groups
├── name
├── description
├── createdBy
└── members[]
      ├── userId
      ├── role
      └── joinedAt
```

### Settlements

```text
settlements
├── amount
├── note
├── date
├── paidByUserId
├── receivedByUserId
├── groupId
├── relatedExpenseIds[]
└── createdBy
```

---

## Validation & Access Control

Business rules are enforced in the Convex data layer rather than relying only on frontend validation.

Examples include:

- Expense split totals must match the original expense amount within a small rounding tolerance.
- Group expenses require the authenticated user to be a member of the group.
- Group operations verify membership and permissions.
- A settlement cannot have the same payer and receiver.
- Settlement creation verifies that the authenticated user is involved in the settlement.
- Group settlements verify group membership.
- Expense mutations verify that the requester has permission to modify the expense.
- User search excludes the current user.

---

## Tech Stack

### Frontend

| Technology | Usage |
|---|---|
| Next.js | React framework and App Router |
| React | User interface |
| Tailwind CSS | Styling |
| shadcn/ui + Radix UI | UI components |
| React Hook Form | Form handling |
| Zod | Validation |
| Recharts | Charts and analytics |
| Lucide React | Icons |
| date-fns | Date utilities |

### Backend & Data

| Technology | Usage |
|---|---|
| Convex | Database, queries, mutations, and actions |
| Clerk | Authentication and identity management |
| Inngest | Scheduled/background workflows |

### External Services

| Service | Usage |
|---|---|
| Google Gemini | Monthly spending analysis |
| Resend | Transactional and automated emails |
| Vercel | Deployment |

---

## Project Structure

```text
splitr/
├── app/
│   ├── (auth)/
│   │   └── ...                  # Authentication pages
│   ├── (main)/
│   │   ├── contacts/            # Contacts and group creation
│   │   ├── dashboard/           # Dashboard and analytics
│   │   ├── expenses/            # Expense management
│   │   ├── groups/              # Group management and balances
│   │   ├── person/              # Person-to-person balances
│   │   └── settlements/          # Settlement management
│   ├── api/
│   │   └── inngest/             # Inngest endpoint
│   ├── layout.js
│   └── page.js                  # Landing page
│
├── convex/
│   ├── schema.js                # Database schema and indexes
│   ├── users.js                 # User queries and mutations
│   ├── expenses.js              # Expense operations
│   ├── groups.js                # Groups and ledger calculations
│   ├── settlements.js           # Settlement operations
│   ├── dashboard.js             # Dashboard aggregations
│   ├── inngest.js               # Data used by background jobs
│   ├── email.js                 # Email action
│   └── seed.js                  # Seed data
│
├── lib/
│   ├── inngest/
│   │   ├── client.js
│   │   ├── payment-reminders.js
│   │   └── spending-insights.js
│   ├── expense-categories.js
│   └── utils.js
│
├── middleware.js                # Clerk route protection
├── package.json
└── README.md
```

---

## Scheduled Workflows

### Payment Reminders

File: `lib/inngest/payment-reminders.js`

Schedule:

```text
0 8 1 * *
```

The workflow retrieves users with outstanding debts from Convex and sends personalised payment reminders through Resend.

### Spending Insights

File: `lib/inngest/spending-insights.js`

Schedule:

```text
0 8 1 * *
```

The workflow retrieves monthly expense data, prepares category and total-spending information, sends it to Gemini, and emails the generated analysis through Resend.

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm
- Convex project
- Clerk application
- Resend account
- Google Gemini API key
- Inngest configuration for scheduled workflows

### 1. Clone the repository

```bash
git clone https://github.com/konarksharma2001/splitr.git
cd splitr
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create `.env.local` and configure the required services.

```env
NEXT_PUBLIC_CONVEX_URL=your_convex_url
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
RESEND_API_KEY=your_resend_api_key
GEMINI_API_KEY=your_gemini_api_key
```

Configure any additional Clerk, Convex, and Inngest variables required by your deployment.

> Do not commit API keys, private credentials, or other secrets to the repository.

### 4. Start the development server

```bash
npm run dev
```

### 5. Build for production

```bash
npm run build
npm start
```

### 6. Run linting

```bash
npm run lint
```

---

## Deployment

The application is deployed using Vercel.

Live application:

[https://gosplittr.vercel.app](https://gosplittr.vercel.app)

Production deployment requires the corresponding Convex, Clerk, Inngest, Resend, and Gemini environment variables to be configured in the hosting environment.

---

## Screenshots

### Landing Page

![Splittr Landing Page](https://github.com/user-attachments/assets/71ac804c-3178-452a-b04f-3c2d5068e6eb)

### Automated Payment Reminder

<img width="594" height="363" alt="Automated Payment Reminder" src="https://github.com/user-attachments/assets/15ffef72-5b04-4c8a-aea1-872f079789c0" />

### AI Spending Insights

<img width="1442" height="661" alt="AI Spending Insight - Section 1" src="https://github.com/user-attachments/assets/b099637e-13e2-48a3-ba03-2ad5f24feb8e" />

<img width="1549" height="456" alt="AI Spending Insight - Section 2" src="https://github.com/user-attachments/assets/66818257-08c6-4372-9c50-452635128d1a" />

---

## Author

**Konark Sharma**

[GitHub](https://github.com/konarksharma2001)
