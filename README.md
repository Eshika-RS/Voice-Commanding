# Basket & Voice — Voice Command Shopping Assistant

link: https://boisterous-vacherin-2c0f1e.netlify.app/
A single-file voice-first shopping list app built for the assignment brief, with two
original features not asked for in the spec: **Pantry Pulse** and **Store Walk Route**.

## What makes this different from a typical submission

Most versions of this assignment stop at "recognize speech → add to a list → show a
category label." This one goes a step further in two ways:

1. **Pantry Pulse** — instead of vague "you bought this before" suggestions, every
   item carries a typical shelf-life (e.g. milk ≈ 5 days, rice ≈ 180 days). The app
   tracks when you last added each item and predicts a real countdown — "milk: 1 day
   left, 12%" — rendered as a depletion meter, not just a reminder chip.
2. **Store Walk Route** — the shopping list isn't just tagged by category, it's
   re-ordered into the sequence a real store is laid out in (produce → bakery →
   dairy → meat → frozen → pantry → beverages → household), shown as a numbered
   walking path so you never have to backtrack.

Everything else in the brief (NLP-lite command parsing, multilingual voice input,
substitutes, seasonal picks, voice-activated search with price/brand filters, add/
remove/quantity management, visual feedback, loading/listening states, mobile-first
UI) is implemented as specified.

## How it works

- **Voice input**: uses the browser's built-in `SpeechRecognition` API (Chrome/Edge).
  If the browser or environment doesn't support it (or mic permission is denied),
  the app falls back cleanly to a text input — same parser, same result.
- **Command parsing**: a lightweight rule-based parser (no external NLP service, so
  it works entirely offline and free) extracts intent (add/remove/find), item name,
  quantity, price ceiling, and brand from the transcript using keyword sets and
  regular expressions. Keyword sets exist for English, Hindi, Spanish, and French,
  so "add milk," "जोड़ो दूध," "añade leche," and "ajoute du lait" are all understood.
- **Categorization**: a lookup table of ~50 common grocery items maps each item to a
  category and an estimated shelf life, driving both the Store Route and Pantry Pulse
  features. Unrecognized items default to "Everything Else" so the app never breaks
  on unfamiliar input.
- **Substitutes**: items with a known substitute list (milk, butter, sugar, bread,
  beef, rice, eggs) show a "mark unavailable" toggle that reveals swap options.
- **Search**: a small mock product catalog (name, brand, price, category) is filtered
  by the same parser's price/brand extraction, so "toothpaste under $5" works from
  both voice and the search box.
- **Persistence**: the list, purchase history, and language choice are saved via the
  app's built-in key-value storage, so they survive a page reload.

## Running it

Open `voice-shopping-assistant.html` in Chrome or Edge (voice recognition needs a
Chromium-based browser and an HTTPS or localhost context — plain `file://` may block
mic access, in which case the text box still works fully). No build step, no
dependencies beyond two Google Fonts loaded via CDN.

## Deploying (for the "working application URL" deliverable)

Since it's a single static HTML file, the fastest free options are:

- **GitHub Pages**: push this file (as `index.html`) to a repo, enable Pages on the
  `main` branch — done in ~2 minutes.
- **Netlify Drop** (app.netlify.com/drop) or **Vercel**: drag-and-drop the file for
  an instant hosted URL, no account required for Netlify Drop.
- **Firebase Hosting**: `firebase init hosting` → `firebase deploy` if you want it
  under Google's infrastructure as the brief suggests.

## Write-up (≤200 words, for submission)

Basket & Voice is a voice-first shopping list built with vanilla HTML/CSS/JS and the
browser's native SpeechRecognition API — no paid services, fully client-side. A
rule-based parser extracts intent, item, quantity, price ceiling, and brand from
speech or typed text, with keyword sets in English, Hindi, Spanish, and French for
multilingual input. Beyond the core add/remove/search/categorize requirements, I
added two original features: Pantry Pulse, which models each item's typical shelf
life to predict actual days-until-empty (not just "you bought this before"), and
Store Walk Route, which reorders the list into the real physical sequence of a
grocery store so shopping trips don't require backtracking. Items map to categories
and decay rates through a lookup table; substitutes and in-season picks use small
curated dictionaries. State (list, history, language) persists across sessions. The
UI is mobile-first with a tap-to-speak orb, live transcript feedback, a parsed-intent
readout for transparency, and text-input fallback when voice access isn't available —
so the app degrades gracefully rather than breaking. Total build favors clarity and a
genuinely novel prediction feature over breadth of integrations.

## Known limitations

- Speech recognition quality depends on the browser's engine — accuracy for Hindi/
  French/Spanish voice input is generally lower than English in most browsers.
- The product catalog and substitute/seasonal lists are illustrative, not connected
  to a real inventory or pricing API.
- Number-word parsing ("three apples") is currently English-only; other languages
  rely on spoken digits.
