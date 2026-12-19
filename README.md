# Military and Economy Informations — stability fix

## What changed
- Corrected the visible project heading to **Military and Economy Informations**.
- Removed the unwanted alternate title "Military & Economy Intelligence".
- Removed automatic market-mover downloads from startup; market movers load only when the Stock Market tab is opened.
- Country catalog and country profiles load only when their tabs are opened.
- Country profiles now use a background task and return a responsive loading state if public data providers are slow. The page retries in the background instead of waiting indefinitely.
- Removed slow secondary CSV lookups from the country-profile critical path. Primary indicators continue to use World Bank public data.
- The currency selector uses its built-in currency catalogue immediately; exchange rates are still fetched when the user requests them.
- Kept the existing account, session, database, charts, converter, comparison and language features.

## Render deployment
1. Replace the files in the GitHub repository with the files from this ZIP.
2. Commit and push the changes.
3. Wait for Render to finish deploying.
4. Keep the existing `DATABASE_URL` environment variable unchanged if it points to the database containing your accounts.
5. The start command remains `python app.py`.

## Verification
Python compilation and JavaScript syntax checks passed. Local HTTP checks passed for the homepage, session endpoint, country catalogue and currency catalogue. Country data can return a loading response while the public data provider is slow; it is not a live Render deployment test.
