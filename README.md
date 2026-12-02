# Unipay / CrossBorderX

A full-stack multi-currency wallet and payment simulation built with React, TanStack Start, Supabase, and PostgreSQL.

Unipay demonstrates atomic balance updates, concurrent transaction control, idempotent submission, PIN authorization, multi-currency conversion, append-only ledger entries, row-level database security, transaction limits, and failure handling.

> This is a portfolio and learning project. Deposits, withdrawals, and exchange rates are simulated. It does not connect to real banks, payment gateways, or external exchange-rate providers.

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Request and Transaction Flow](#request-and-transaction-flow)
- [Database Schema](#database-schema)
- [Transaction RPC](#transaction-rpc)
- [Security Model](#security-model)
- [Frontend Structure](#frontend-structure)
- [Supabase Configuration](#supabase-configuration)
- [Local Development](#local-development)
- [Demo Accounts](#demo-accounts)
- [Available Scripts](#available-scripts)
- [Deployment](#deployment)
- [Known Limitations](#known-limitations)
- [Future Improvements](#future-improvements)
- [Author](#author)
- [License](#license)

## Features

### Wallet

- Independent balances for USD, INR, EUR, and GBP
- Automatic wallet creation for new users
- Total balance calculated in USD
- Per-currency wallet cards
- Simulated deposits and withdrawals
- Insufficient-balance validation
- Preferred recipient currency

### Payments

- Recipient lookup by email
- Sender and receiver validation
- Cross-currency transfers
- Locked exchange rates during payment confirmation
- Four-digit transaction PIN
- Idempotency keys for repeated requests
- Success, failure, and pending transaction states
- Transaction detail pages

### Transaction Protection

- PostgreSQL `FOR UPDATE` wallet locks
- Atomic PostgreSQL RPC execution
- Negative-balance prevention
- Maximum transaction limit
- Daily transfer limit
- PIN attempt counting and temporary lockout
- Supabase Row-Level Security
- Sender or receiver-only transaction visibility
- Ledger records for debits and credits

### User Interface

- Responsive dashboard
- Authentication and sign-up pages
- Quick login for demo accounts
- Filterable transaction history
- Transaction search and status filters
- Transaction analytics
- Simulated live exchange-rate changes
- Toast notifications and loading states
- Custom 404 and application error components

## Technology Stack

| Area | Technology |
|---|---|
| UI | React 19 |
| Routing | TanStack Router |
| Full-stack runtime | TanStack Start |
| Build tool | Vite 7 |
| Language | TypeScript and TSX |
| Styling | Tailwind CSS 4 |
| UI primitives | Radix UI / shadcn-style components |
| Authentication | Supabase Auth |
| Database | PostgreSQL through Supabase |
| Database security | PostgreSQL RLS and `SECURITY DEFINER` functions |
| Data access | Supabase JavaScript client |
| Deployment target | Cloudflare Workers through Wrangler |

### Notable Dependencies

- `@supabase/supabase-js`
- `@tanstack/react-router`
- `@tanstack/react-start`
- `@tanstack/react-query`
- `react-hook-form`
- `zod`
- `@hookform/resolvers`
- `recharts`
- `tailwindcss`
- Radix UI packages
- `lucide-react`

## Architecture

```text
Browser
  |
  | React UI and TanStack routes
  v
Supabase JavaScript Client
  |
  | Auth session and RPC calls
  v
Supabase Auth
  |
  | JWT / authenticated user ID
  v
PostgreSQL
  |
  | RLS policies
  | process_transaction RPC
  | FOR UPDATE wallet locking
  v
Profiles / Wallets / Transactions / Ledger
```

The application does not contain an Express server or REST `/api/*` routes. The main runtime flow is:

1. A React route collects the operation.
2. A service module calls Supabase Auth or PostgreSQL.
3. Supabase validates the user session.
4. PostgreSQL RLS policies or RPC functions control access.
5. Financial mutations execute inside `process_transaction`.
6. The frontend normalizes and renders the returned transaction.

### Source Layout

```text
src/
├── routes/
│   ├── __root.tsx                 Root providers and HTML shell
│   ├── index.tsx                  Landing page
│   ├── login.tsx                  Sign-up, sign-in, and demo login
│   ├── dashboard.tsx              Wallet overview
│   ├── send.tsx                   Cross-currency transfer flow
│   ├── deposit.tsx                Simulated deposit
│   ├── withdraw.tsx               Simulated withdrawal
│   ├── history.tsx                Filterable transaction history
│   ├── analytics.tsx              Transaction summaries
│   └── transaction.$id.tsx        Transaction detail page
├── components/
│   ├── AppShell.tsx               Application navigation
│   ├── RequireAuth.tsx            Authentication guard
│   ├── PinInput.tsx               Four-digit PIN input
│   └── ui/                        Reusable UI primitives
├── contexts/
│   ├── AuthContext.tsx            Supabase session/profile state
│   └── RatesContext.tsx           Simulated exchange-rate state
├── server/services/
│   ├── transactionService.ts      Transaction RPC and queries
│   └── walletService.ts           Wallet queries
├── integrations/supabase/
│   ├── client.ts                  Browser/SSR Supabase client
│   ├── client.server.ts           Service-role client
│   ├── auth-middleware.ts         Bearer JWT middleware
│   └── types.ts                   Generated database types
├── lib/
│   └── currency.ts                Currency definitions and conversions
├── router.tsx                     TanStack Router setup
├── routeTree.gen.ts               Generated route tree
└── styles.css                     Tailwind and global styles

supabase/
├── config.toml
└── migrations/
    ├── 20260426132018_*.sql       Core schema and RLS
    ├── 20260426132122_*.sql       PIN and transaction RPC
    └── 20260426132203_*.sql       Demo users and balances
```

## Request and Transaction Flow

### Authentication

1. `AuthContext` listens to Supabase authentication events.
2. `supabase.auth.getSession()` obtains the current session.
3. The user profile is loaded with `fetchMyProfile()`.
4. `RequireAuth` prevents unauthenticated access to wallet routes.
5. Protected routes load wallets and transactions through Supabase.

### Sending a Payment

1. The user enters a recipient email and amount.
2. `lookupUserByEmail()` finds the recipient profile.
3. The recipient’s preferred currency is read.
4. The frontend calculates the conversion from a client-side rate.
5. The user confirms the transfer.
6. The currently displayed rate is locked in component state.
7. The user enters a four-digit PIN.
8. `processTransaction()` calls the `process_transaction` PostgreSQL RPC.
9. The RPC verifies authentication, idempotency, PIN, limits, receiver, and wallet balances.
10. Sender and receiver wallets are locked and updated atomically.
11. Ledger entries are written and the transaction is marked successful.
12. The frontend navigates to `/transaction/$id`.

### Depositing

1. The user enters an amount and currency.
2. The frontend validates the amount and PIN.
3. `process_transaction` receives `DEPOSIT`.
4. The user’s selected wallet is credited.
5. A ledger credit entry is recorded.

### Withdrawing

1. The frontend loads the user’s wallets.
2. The selected balance is checked.
3. The PIN and amount are submitted.
4. `process_transaction` receives `WITHDRAW`.
5. The sender wallet is locked and debited.
6. A ledger debit entry is recorded.

## Database Schema

Currency and transaction values use PostgreSQL enums:

```sql
CREATE TYPE public.currency_code AS ENUM ('USD', 'INR', 'EUR', 'GBP');
CREATE TYPE public.txn_type AS ENUM ('SEND', 'DEPOSIT', 'WITHDRAW');
CREATE TYPE public.txn_status AS ENUM ('PENDING', 'SUCCESS', 'FAILED');
```

### `profiles`

Stores account identity and transaction policy:

- `id`
- `email`
- `full_name`
- `pin_hash`
- `preferred_currency`
- `pin_failed_attempts`
- `pin_locked_until`
- `daily_limit_usd`
- `max_txn_usd`
- `created_at`
- `updated_at`

Profiles are linked to `auth.users` with cascade deletion. A signup trigger creates a profile and initializes one wallet for each supported currency.

### `wallets`

Stores one balance for each user/currency combination:

- `id`
- `user_id`
- `currency`
- `balance`
- `created_at`
- `updated_at`

Constraints include a unique `(user_id, currency)` pair and a non-negative balance.

### `transactions`

Stores financial-operation metadata:

- `idempotency_key`
- `sender_id`
- `receiver_id`
- `type`
- `original_amount`
- `original_currency`
- `converted_amount`
- `converted_currency`
- `exchange_rate`
- `status`
- `failure_reason`
- `created_at`

The `idempotency_key` is unique, preventing duplicate successful processing for the same key.

### `ledger`

Stores append-only audit entries:

- `id`
- `user_id`
- `transaction_id`
- `debit_amount`
- `credit_amount`
- `currency`
- `balance_after`
- `created_at`

Every successful balance mutation is accompanied by a ledger entry showing the affected user, transaction, currency, amount, and resulting balance.

## Transaction RPC

The central financial operation is:

```sql
public.process_transaction(
  p_idempotency_key UUID,
  p_type public.txn_type,
  p_pin TEXT,
  p_original_amount NUMERIC,
  p_original_currency public.currency_code,
  p_exchange_rate NUMERIC,
  p_receiver_email TEXT DEFAULT NULL
)
```

It returns a row from the `transactions` table.

### Execution Steps

1. Verify that the request has an authenticated user.
2. Validate that the amount is positive.
3. Search for an existing idempotency key.
4. Return an existing successful transaction if found.
5. Verify the transaction PIN.
6. Read account limits.
7. Calculate an approximate USD-equivalent value.
8. Check the maximum transaction limit.
9. For SEND operations, check the successful daily transfer total.
10. Resolve the receiver and preferred currency.
11. Reject self-transfers.
12. Lock sender and receiver wallets with `FOR UPDATE`.
13. Check sender balance.
14. Insert or update the transaction row.
15. Debit or credit balances.
16. Create ledger entries.
17. Mark the transaction `SUCCESS`.

### Idempotency

The frontend creates a UUID idempotency key for each send attempt:

```sql
SELECT *
FROM public.transactions
WHERE idempotency_key = p_idempotency_key;
```

A repeated call with a successful key returns the existing transaction instead of performing another balance mutation. After a failure, the frontend generates a replacement key for the next attempt.

### Failure Handling

The RPC exception handler attempts to persist:

```sql
status = 'FAILED'
failure_reason = SQLERRM
```

PostgreSQL rolls back balance mutations raised by an exception. The frontend receives the database error message and displays it through Sonner.

## Security Model

### Supabase Authentication

Supabase Auth provides email/password sign-in, account registration, persistent browser sessions, session refresh, auth state subscriptions, and JWT-backed database authentication. The browser client persists sessions in local storage.

### PIN Security

PIN values are hashed using bcrypt through PostgreSQL `pgcrypto`.

`set_user_pin()`:

- Requires exactly four digits
- Generates a bcrypt hash
- Resets failed attempts
- Clears lock state

`verify_user_pin()`:

- Reads and locks the profile row
- Rejects attempts during an active lock
- Compares the supplied PIN with the hash
- Resets attempts on success
- Increments failed attempts on failure
- Locks the account for five minutes after five failures

### Row-Level Security

RLS is enabled on `profiles`, `wallets`, `transactions`, and `ledger`.

Core policies include:

- Users may update only their own profile.
- Users may read only their own wallet.
- Users may read transactions where they are the sender or receiver.
- Users may read only their own ledger entries.
- Authenticated users may read profiles for recipient lookup.

The RPC runs with `SECURITY DEFINER` while checking `auth.uid()` internally. Only authenticated users receive `EXECUTE` permissions for `set_user_pin` and `process_transaction`.

Never expose `SUPABASE_SERVICE_ROLE_KEY` to browser code or `VITE_*` variables.

## Frontend Structure

### Root Providers

`src/routes/__root.tsx` provides:

- `AuthProvider`
- `RatesProvider`
- Global Sonner toaster
- HTML document metadata
- Global stylesheet
- Root 404 component
- TanStack router outlet

### Authentication Context

`AuthContext` provides the current Supabase user, session, profile, loading state, profile refresh method, and sign-out method.

### Exchange-Rate Context

`RatesContext` maintains a client-side rate table.

| Currency | 1 USD equals |
|---|---:|
| USD | 1 |
| INR | 83.20 |
| EUR | 0.92 |
| GBP | 0.79 |

Every five seconds, non-USD rates drift by approximately ±0.5%. Conversions use:

```text
target per USD / source per USD
```

These are local demonstration values, not live market rates.

### Protected Routes

Routes requiring authentication use:

```tsx
<RequireAuth>
  <AppShell>
    {/* Page content */}
  </AppShell>
</RequireAuth>
```

`AppShell` provides shared navigation and layout.

## Supabase Configuration

Create a Supabase project and configure:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_PUBLISHABLE_KEY=your-publishable-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

### Applying Migrations

Using Supabase CLI:

```bash
supabase login
supabase link --project-ref <project-reference>
supabase db push
```

Alternatively, run the SQL files in `supabase/migrations/` in chronological filename order using the Supabase SQL Editor:

1. `20260426132018_969c9033-4218-4841-a5e6-a8a0999589d1.sql`
2. `20260426132122_c3d04b51-f299-458a-b3fb-814dbe9e0c40.sql`
3. `20260426132203_ef8f80be-714a-4818-b84d-0cecebe743d5.sql`

The final migration seeds demo users and balances and requires direct access to Supabase auth tables.

## Local Development

### Prerequisites

- Node.js 20 or newer
- npm
- A Supabase project
- Supabase environment variables

### Installation

```bash
git clone https://github.com/Ramkumar64/Unipay.git
cd Unipay
npm install
```

Create `.env` with the Supabase values described above, apply migrations, and run:

```bash
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`.

## Demo Accounts

| Account | Password | PIN | Preferred Currency |
|---|---|---|---|
| `alice@demo.com` | `demo1234` | `1234` | USD |
| `bob@demo.com` | `demo1234` | `1234` | EUR |
| `carol@demo.com` | `demo1234` | `1234` | USD |

### Seeded Balances

| Account | Currency | Balance |
|---|---|---:|
| Alice | USD | 5000 |
| Alice | INR | 200000 |
| Bob | EUR | 3000 |
| Bob | GBP | 1500 |
| Carol | USD | 1200 |
| Carol | INR | 50000 |
| Carol | EUR | 800 |

## Available Scripts

```bash
npm run dev       # Start the Vite development server
npm run build     # Create a production build
npm run build:dev # Create a development-mode build
npm run preview   # Preview the production build
npm run lint      # Run ESLint
npm run format    # Format files with Prettier
```

## Deployment

`wrangler.jsonc` configures a Cloudflare Worker:

```json
{
  "name": "tanstack-start-app",
  "compatibility_date": "2025-09-24",
  "compatibility_flags": ["nodejs_compat"],
  "main": "@tanstack/react-start/server-entry"
}
```

```bash
npm install
npm run build
npx wrangler deploy
```

Configure the Supabase environment variables in the Cloudflare runtime and permit the production domain in Supabase Authentication settings.

## Known Limitations

- Deposits and withdrawals are simulated.
- Exchange rates are randomized locally.
- The frontend uses JavaScript `number` values for money calculations.
- Daily limits are approximated from exchange rates.
- There is no external exchange-rate provider, payment gateway, bank, or KYC integration.
- There is no automated test suite.
- There is no Docker Compose setup.
- There is no queue or retry worker.
- There is no REST API matching the original README description.

## Future Improvements

- Integrate live exchange-rate providers
- Replace browser-simulated rates with server-authoritative rates
- Introduce integer minor units or decimal money types
- Add automated unit, integration, and RPC tests
- Add database migration test environments
- Add audit exports and signed ledger checkpoints
- Add bank/payment gateway adapters
- Add KYC and account verification
- Add role-based administration
- Add event streaming for ledger updates
- Add cancellation and refund flows
- Add request tracing and observability
- Add Docker and CI/CD configuration
- Add database backup and disaster-recovery procedures

## Author

**Ramkumar R**

Backend-focused Software Engineer

- Email: [ramaravind21135@gmail.com](mailto:ramaravind21135@gmail.com)
- GitHub: [https://github.com/Ramkumar64](https://github.com/Ramkumar64)

## License

Licensed under the [MIT License](LICENSE).
