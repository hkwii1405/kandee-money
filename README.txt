KANDEE MONEY v4.0 SYNC
1. Upload the files inside this ZIP to a new PUBLIC GitHub repository (Free Pages), not the ZIP itself.
2. Settings > Pages > Deploy from a branch > main / (root) > Save.
3. Open the HTTPS Pages URL, sign in using your Supabase Authentication user.
4. Test with fake transactions on both devices. Sync polls every 15 seconds while idle and on return; manual refresh also available. Internet required for saving.
5. Delete test transactions and import your private JSON using the app, NEVER upload it to GitHub.
6. Set opening balances as of the start of the chosen day.
No bank connection, no public signup in app. Confirm signup and anonymous sign-in are disabled in Supabase. Requires existing kandee_data table and RLS policies. Public key is not secret; never include secret keys. Session stored in sessionStorage when available. Cloud data is not cached locally. JSON/CSV backups are not encrypted.
