# Headly landing page

The landing page for Headly, your AI headhunter, together with the single screens it was built from. It finds the roles and drafts your answers. You approve. Headly applies.

## What is here

| Path | What it is |
| --- | --- |
| `index.html` | The full landing page. One page that scrolls screen by screen: landing, how it works, Headly in numbers, around the clock, what people say, sign-in, and an email sign-up with the footer. |
| `slides/index.html` | Every screen side by side. |
| `slides/landing/` | The landing screen, with the Apple sign-in as its second view. |
| `slides/numbers/` | Headly in numbers. |
| `slides/clock/` | Around the clock: one dial that moves through seven time zones. |
| `slides/reviews/` | What people say. |
| `slides/earlier/` | Two earlier versions of the clock. |
| `presentation/` | Source of the five-slide deck made from the same screens. |

## Run it

Every page is static HTML. Open one in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Good to know

- There is no build step. The only outside request is the Instrument Sans font from Google Fonts.
- The figures under "Headly in numbers" are simulated. Each starts at a fixed value and goes up on a timer. The real totals belong in `HEADLY_NUMBERS`, in `index.html` and in `slides/numbers/index.html`.
- The "Continue with Apple" button is not connected to a sign-in yet.
- The email sign-up posts to Headly's form on Formspree, set as `HEADLY_SIGNUP.endpoint` in `index.html`. Formspree emails each sign-up to the Headly inbox. The form sends two fields: `email`, and a fixed `_subject` for that email's subject line.
- If `endpoint` is empty, or the page runs in a viewer that blocks requests to other sites, the form still checks the address and shows its confirmation, but sends nothing and says so.
- Visitors who ask their system for reduced motion get the pages without the animations.
- The deck in `presentation/` is written for Claude's slide viewer. Its files are the source of the slides, not pages that run on their own.
