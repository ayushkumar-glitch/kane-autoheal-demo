# Kane AI auto-heal demo

A one-page shop where every element's locators change on **every page load**, so a recorded test has to self-heal on every run.

**Live:** https://ayushkumar-glitch.github.io/kane-autoheal-demo/

## What changes on each load

- `id`, `class`, `name` and the test attribute (`data-testid` / `data-test` / `data-qa` / `data-cy` / `data-automation-id`)
- Element tag: a button may be a `<button>`, `<input type="button">`, `<div role="button">` or `<a role="button">`
- Visible text, with the same meaning in different words: "Sign in" / "Log in" / "Login", "Add to cart" / "Add to bag", "Place order" / "Checkout" / "Confirm order"
- Field labels and placeholders ("Username" / "Login ID" / "Username or email")
- DOM depth (0–3 random wrapper elements), product order, button order, page alignment and accent colour

The confirmation heading **"Order confirmed"** never changes, so the final assertion always has a stable target.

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
   3. Click Sign in
   4. Click Add to cart for Wireless Mouse
   5. Click the Cart button
   6. Click Place order
   7. Assert that "Order confirmed" is visible
2. Run the test again. The page loads a new variant, the recorded locators no longer match, and Kane AI heals each step. The run passes and the report shows the healed steps.
3. Optional contrast: author a second copy on `?stable`. Its reruns need no healing.

Demo login: **kane / autoheal**. A wrong password shows an error.
