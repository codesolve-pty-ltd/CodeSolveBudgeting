# CodeSolveBudgeting

A budgeting web app that does the manual work for you. Drop in an FNB bank statement (PDF, CSV or OFX). The app reads it, sorts every transaction into a category and updates your monthly budget.

## How it works

- **Everything runs in the browser.** Statements are read on your device and stored in the browser's own database (IndexedDB). Nothing is uploaded, and there is no server or AI service to pay for.
- **Reading files** (`src/lib/parsers/`): OFX and CSV are read directly. PDFs are read with pdf.js and parsed around FNB's statement layout ("05 Jan · description · amount · balance", where "Cr" marks money in). The running balance is used to double-check every amount's sign.
- **Sorting transactions** (`src/lib/categorise.ts`), in this order:
  1. Rules you made
  2. Rules learned from your corrections. Fix one transaction and every other one from that shop follows.
  3. Similarity to shops you already sorted
  4. A built-in list of common South African merchants (Checkers, Engen, Vodacom, Discovery…)
- **Budgeting** (`src/components/BudgetView.tsx`): envelope-style, like YNAB.
  - Income goes into "Left to assign", and you give every rand a category.
  - Each category shows Assigned, Spent and Available. Unspent money rolls over to the next month.
  - "Auto-fill from past spending" sets the budget for you.

## Development

```
npm install
npm run dev      # http://localhost:5173
npm test         # parser and categoriser tests
npm run build    # static site in dist/, can be hosted free (GitHub Pages, Netlify, Cloudflare Pages)
```

## Firebase (hosting, sign-in, database)

The app runs without Firebase: no sign-in, and data stays in the browser. Add the Firebase config to turn on sign-in.

The live app is the **`codesolve-budget`** site in the shared **`codesolve`** Firebase project: https://codesolve-budget.web.app. That project also runs other CodeSolve apps, so this app keeps its data in its own named Firestore database, **`co-fi-budgeting-db`**.

**Set up a machine to run or deploy it**

1. Copy `.env.example` to `.env.local` and fill it in from **Firebase console → `codesolve` project → Project settings → General → Your apps → Web app**. Set `VITE_FIREBASE_DATABASE_ID=co-fi-budgeting-db`.
2. Deploy the website:

```sh
npx firebase-tools login
npx firebase-tools deploy --only hosting
```

`firebase.json` targets the `codesolve-budget` site and deploys **only the website**. It deliberately leaves out Firestore, so a deploy can never replace the security rules of the other apps in the `codesolve` project.

**Database security rules**

The rules this app needs are in `firestore.rules`: each person can read only their own profile, and each household's data can be read only by its members. A project owner applies them to the `co-fi-budgeting-db` database by hand, in **Firestore → co-fi-budgeting-db → Rules**. They are not deployed from this repo.
