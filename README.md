# Home ledger

A household expense tracker for the family: income, expenses by category, savings, debts, and a monthly summary.

- `index.html` is the whole app (no build step). Vercel serves this folder as a static site.
- `apps-script/Code.gs` is pasted into a Google Sheet (Extensions > Apps Script). It saves the app's data into that Sheet.
- The Sheet's "Home ledger" menu creates the private links for the app owner and the view-only link.
- No keys or personal data are stored in this repository.
