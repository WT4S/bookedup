# BookedUp

The public sign-up page for BookedUp, a booking app for hair stylists built on Google Sheets.

Live page: https://solwatk3.github.io/bookedup

## What is in this repo
- `index.html` - the whole page (one file, no code to install or run)
- `welcome.html` - setup steps, shown right after a stylist starts a trial
- `license.html` and `privacy.html` - the License Agreement and Privacy Policy
- one folder per stylist short link (for example `styles-by-bookedup/`), each with a tiny forwarding page

This repo is public on purpose. It holds **only** the page. The app code, the stylist list, and all notes live in a separate private repo.

## How to update the page
1. Edit `index.html`
2. `git add index.html && git commit -m "Update page" && git push`
3. GitHub Pages refreshes the live page in about a minute

## Short links
Each stylist can get a short link like `wt4s.github.io/styles-by-bookedup`. Each one is a folder here with one tiny page that forwards to her real booking link.

Make or change one from the private stylist-booking repo with `new-stylist <short-name> <her /exec link> "<Business Name>"`, then commit and push this repo.

## Things to know
- The **Start free trial** buttons use the Stripe link in `TRIAL_LINK`, at the bottom of `index.html`
- The clean template's /copy link is on `welcome.html` (**Get my copy**). If the template ever changes, update it there
- The price is in `index.html`, `welcome.html`, `license.html`, and Stripe. Change all of them together
- Questions go to solwatk3@gmail.com (the Email Solomon button)
