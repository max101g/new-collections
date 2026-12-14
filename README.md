# Sacco Cloud Field Collections Demo
React 18 + TypeScript + Vite. Node 20+ recommended.

```sh
npm install
npm run dev
```
Open the URL Vite prints (normally http://localhost:5173). `npm run build` creates a production bundle.

## Walkthrough
1. Start as Admin, click Log Collection, search KBD 116Y, enter KES 1,000 and optionally download the preliminary receipt. Save.
2. Inspect the SMS log. Switch to Records Officer and click Distribute on the new row.
3. Use example split (400 savings, 200 shares, 300 loan, 100 operations), or enter amounts/percentages. Fill assigns remaining funds. Review is blocked for incomplete/invalid allocations.
4. Review balances, tick authorization and post. Download final PDF, view ledger, return to list.
5. Request reversal as Records Officer, then switch to Admin and reverse. Reset demo restores initial data.

All records and SMS are simulated in browser memory; refreshing resets the demo. No live SACCO API, authentication, SMS gateway, printer integration or accounting journal is connected. PDF downloads are marked DEMO and can be printed using a PDF viewer. Role selector illustrates UI permissions, not security enforcement. All field entries belong to one simulated operator. Optional dual approval is not implemented. Invalid phone toggle simulates logging SMS failure only. Sidebar items outside Field Collections are decorative. Sample names and account labels follow the supplied mockup. Currency calculations use integer cents; loan repayment reduces outstanding balance. Production reversal would require backend validation and transactional journal reversal.

## V2: Restricted line operator
Use the Demo role selector to switch to Line Operator. Search KBD 116Y or SAV-000383, explicitly select the account, choose Cash or Deposit, enter an amount and save. Download the preliminary receipt, then switch to Records Officer to distribute the new pending entry using the original wizard. Return to Line Operator to see its updated status in My collections. The operator sees only entries created by the simulated Line Operator 01. The role selector is a demo convenience, not authentication. Deposit means a recorded payment, not a direct savings ledger posting. No real SMS or banking integration.

## V3: Independent module
Field Collections is a top-level sidebar item, separate from Loans. Existing operator and distribution workflows are unchanged.
