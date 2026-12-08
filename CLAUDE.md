# Fitness tracker

A single-file web app (`index.html`) served by GitHub Pages from `main`. Training,
food and bodyweight data live in the owner's Firestore account, not in this repo.

## Deploying: make every change live automatically

The owner's standing instruction (8 Dec 2026): **every finished change goes live
without asking.** After committing:

1. Bump `var BUILD = '...'` near the top of the script (format `YYYY-MM-DD-n`) on
   every deploy. Devices compare it with the served file to reload past the cache;
   without a bump, phones keep the old copy.
2. If the change touches the plan (`DEFAULT_PLAN`: sessions, sets, `weekPlan`), also
   bump `planVersion`, so the app offers "Load the new program". Alternates marked
   `carry:true` and `SEED_EQUIPMENT` machines reach the stored plan on their own and
   need only the BUILD bump.
3. Push the working branch, then fast-forward `main`:
   `git fetch origin main && git merge-base --is-ancestor FETCH_HEAD HEAD && git push origin HEAD:main`
   If `main` has moved on, merge it into the branch first, then push.
4. Tell the owner the build number and whether "Load the new program" is needed.

Before pushing, check the inline script parses (for example, run each `<script>`
body through `new Function` in Node) and, for plan changes, that every session
still fits `sessionCapMin` (65 minutes) on the app's own session clock.
