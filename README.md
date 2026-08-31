# Income Tax e-Filing prototype

Next.js 14 App Router + TypeScript + Tailwind + Prisma + SQLite.

## Run

```bash
npm install
npx prisma migrate deploy
npm run db:seed
npm run dev
```

The seed command resets the synthetic database and creates exactly one demo account:

**Demo name:** `Demo Taxpayer`  
**Demo PAN:** `ABCDE1234F`

Log in with those credentials to review pre-filled salary, savings interest, fixed-deposit interest, dividends, listed-equity capital gains, TDS, and advance-tax records. New accounts start empty. All data is synthetic.
