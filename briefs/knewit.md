# Knewit: test the web preview as a new user

Read AGENT_BRIEF.md first: its tools, rules and final report format all apply.
This file only tells you what the app is and what to look at.

## The app
Knewit (Korean, UI text in Korean) recommends cafes and places near the user,
based on places they visited and saved, and shows what friends like.
The site under test is the web preview in mock mode: no real backend, data is
fixed sample data. Login buttons (Kakao, Apple) succeed without a real
account. Map and secure storage use web stand-ins, so a plain map or none is expected.

## What to check
1. Login, terms and onboarding until the home tab.
2. The three tabs (home, places, my) and the screens they open: place detail,
   search, friends, invite, settings, subscription, visit records.
2b. Card linking end to end (mock demo account, not a real card): pick 신한카드,
   then ID `admin`, password `admin`, birth date `00000000`. After it connects,
   check the summary and sync screens and how the home tab changes with the card data.
3. Korean text: cut or overflowing labels, wrong line breaks, English left in the UI,
   placeholder text such as "TODO", "undefined", "NaN", raw keys.
4. Empty, error and loading states, and buttons that do nothing.
5. Back navigation: does back return where a user expects, never to a blank page.

## Out of scope (do not report)
- Missing real map tiles or location prompts (web stand-in).
- Anything about the browser itself, not the site.
- Dark mode: the app is light only by design.
