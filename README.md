# Κοινόχρηστα, explained

**Live app:** (https://koinoxrista2.vercel.app/)

Understand your Greek apartment building's common charges: what you pay, why it changed and what to ask the building manager.

![Screenshots](screenshots.png)

## Try the sample
Press **«Δες παράδειγμα»**, then **«Δες την ανάλυση»**. The data is invented.

## Features
- Photo reading (Gemini), typing, or one-line entry; you check every number
- Plain explanations, who usually pays, comparison with any saved month
- Manager questions, saving tips, term search
- Calendar, statistics, next-month range, spending limit, Wrapped
- Backup, restore and Excel-friendly export

## Turn on photo reading
1. Create an API key at https://aistudio.google.com and enable billing (Google requires paid use for users in Europe).
2. Set a budget or spend limit in Google, because anyone can use a public app.
3. In Vercel: Settings → Environment Variables → `GEMINI_API_KEY`, then redeploy.

The default model is `gemini-3.5-flash-lite` (change with `GEMINI_MODEL`). Sample and typing work without a key.

## Privacy and limits
Cover names and addresses before uploading. Photos are shrunk, sent to Google for reading and not stored by the app. Other data stays in your browser. No accounts. Who-pays information is general guidance; your lease comes first.
