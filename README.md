# Trip Split

A small shared expense splitter for one trip (Matthew, Summer, Kulwant), installable on iPhone from Safari.

- App: static files served by GitHub Pages (index.html, sw.js, manifest, icons).
- Data: an n8n webhook workflow ("Trip Split API") that stores entries in an n8n data table. The trip code is not in this repo; it travels in the invite link (`?k=`).
- Exchange rates: fawazahmed0 currency-api (free, daily), saved with each cost and editable.

Split rules: each cost is split equally among the people who took part. Matthew covers Summer's share, so the app shows Matthew ↔ Kulwant (household vs Kulwant) in £ and C$, and Matthew → Summer for what Summer has paid out.
