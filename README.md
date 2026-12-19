# Military and Economy Informations — performance fix

This update reduces work performed immediately after opening the website.

## What changed
- Removed automatic stock and currency market-mover downloads from initial page load.
- Market movers now load only after the user opens the Stock Market tab. Login and session checks no longer start a second market-data download in the background.
- Removed automatic country-profile downloads from the dashboard. The country catalog and profile data load when the Country Profile or Country Comparison tab is opened.
- Country Profile and Country Comparison still load their data when their respective tabs are selected.
- Kept the existing account, session, database, stock search, chart, converter, and language code unchanged outside these loading changes.

## Deployment
Replace the project files in GitHub with the files in this ZIP and let Render deploy the commit. The start command remains `python app.py`.

If the site still appears stuck after deployment, check the Render service Logs for database connection errors, worker restarts, or upstream data-provider timeouts. This update prevents several expensive data requests from being launched together on the dashboard, but it cannot make an external data provider respond faster.

- Naprawiono formularz logowania i rejestracji: przełączanie trybu działa od początku, a ukryte pole potwierdzenia hasła nie blokuje logowania.
