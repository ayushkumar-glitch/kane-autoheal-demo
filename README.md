# Kane AI auto-heal demo

A one-page shop where every element's locators change on **every page load**, so a recorded test has to self-heal on every run.

**Live:** https://ayushkumar-glitch.github.io/kane-autoheal-demo/

## What changes on each load

- `id`, `class`, `name` and the test attribute (`data-testid` / `data-test` / `data-qa` / `data-cy` / `data-automation-id`)
- Element tag: a button may be a `<button>`, `<input type="button">`, `<div role="button">` or `<a role="button">`
- An invisible character (word joiner / zero-width joiner / non-joiner) inside every word of every label, placeholder and button, at a new spot each load. The page still reads "Log in", but locators recorded by text, role + name, label or placeholder stop matching. (Playwright strips `\u200b` and `\u00ad` when matching, so those two are not used.)
- No fixed `aria-label`; each button gets a random ARIA role every load (`button` / `link` / `menuitem` / `tab` / none), independent of its tag
- Every CSS class name (`btn`, `field`, `panel`, `product`…) is renamed each load and the stylesheet is rewritten to match
- Username input type (`text` / `email` / `search`); the password field is sometimes a masked `type="text"` box, so `input[type=password]` breaks
- 1–3 hidden decoy inputs/buttons, so index XPaths like `(//input)[2]` shift
- The whole form moves on screen, so a click recorded by position misses
- Hidden characters also go into headings and product names (not into "Order confirmed")
- DOM depth (0–3 random wrapper elements), product order, button order, page alignment and accent colour

What you see never changes: the labels are always **Username** and **Password**, and the buttons are always **Log in**, **Add to cart**, **Cart (n)** and **Place order**. The heading **"Order confirmed"** is fixed too, so the final assertion always has a stable target.

Open **Auto-heal inspector** at the bottom of the page to see this load's locators next to the previous load's (struck through).

## URL options

| URL | Behaviour |
|---|---|
| `/` | New random variant on every load (use this for the demo) |
| `?stable` | Locators stay fixed (shows a normal run with nothing to heal) |
| `?seed=1234` | Replays one exact variant |

## Demo script in Kane AI

1. Author a test on `https://ayushkumar-glitch.github.io/kane-autoheal-demo/` with these steps:
   1. Enter `kane` in the Username field
   2. Enter `autoheal` in the Password field
   3. Click Log in
   4. Click Add to cart for Wireless Mouse
   5. Click the Cart button
   6. Click Place order
   7. Assert that "Order confirmed" is visible
2. Run the test again. The page loads a new variant, the recorded locators no longer match, and Kane AI heals each step. The run passes and the report shows the healed steps.
3. Optional contrast: author a second copy on `?stable`. Its reruns need no healing.

Demo login: **kane / autoheal**. A wrong password shows an error.
