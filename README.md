# Headly landing page

The landing page for Headly, your AI headhunter. It finds the roles and drafts your answers. You approve. Headly applies.

One static page that scrolls screen by screen:

1. Landing screen
2. How it works, in three steps
3. Headly in numbers
4. Around the clock, a dial that moves through seven time zones
5. What people say
6. Sign in, with the footer

## Files

- `index.html` holds the whole page: markup, styles and scripts.
- `apple-continue-white.png` is the artwork of the "Continue with Apple" button.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Good to know

- There is no build step. The only outside request is the Instrument Sans font from Google Fonts.
- The figures under "Headly in numbers" are simulated. Each starts at a fixed value and goes up on a timer. The real totals belong in `HEADLY_NUMBERS` in `index.html`.
- The "Continue with Apple" button is not connected to a sign-in yet.
- Visitors who ask their system for reduced motion get the page without the animations.
