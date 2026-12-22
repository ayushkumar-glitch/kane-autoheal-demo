# kane-autoheal-demo

One-page demo shop for showing Kane AI auto-heal. Every load randomizes ids, classes, names, test attributes, element tags, DOM depth and order. Visible text is fixed by user request (2026-12-22): labels Username/Password, buttons "Log in", "Add to cart", "Cart (n)", "Place order", heading "Order confirmed". To still force healing, each load hides an invisible char (U+2060/U+200C/U+200D, not U+200B/U+00AD which Playwright strips) inside every word of labels/placeholders/buttons and drops aria-labels/roles, so recorded text/role/label locators break. README has the demo test steps.

- Live: https://ayushkumar-glitch.github.io/kane-autoheal-demo/ (GitHub Pages from `main`, root)
- Account: `ayushkumar-glitch` (LambdaTest work demo). Push with that account's token via an inline credential helper; the default helper logs in as the personal account.
- URL modes: `/` random each load, `?stable` fixed, `?seed=N` replay one variant.
- Check: drive the flow in headless Chrome over CDP on a few loads before pushing.

## Status
- Done: page built, pushed, Pages live, flow checked on the live URL (random + stable + wrong password).
- Pending (user): author the Kane AI test on the live URL and rerun it to show healing.

## Session log
- 2026-12-22: Created the repo and live page; verified the flow on the live site.
- 2026-12-22: Fixed all visible wording (button always "Log in"); only hidden locators vary now.
- 2026-12-22: Kane run did not heal: it recorded role=button name "Log in", which matched every load. Added per-load invisible chars + random roles; verified with playwright-core that role/text/label/placeholder locators find 0 on random loads and the flow still completes.
- 2026-12-22: User reported still no heal (no Kane code shared yet). Also randomized class names (stylesheet rewritten per load), input types, masked-text password, hidden decoys, form position, and hidden chars in headings/product names. Probed id/class/tag/position/type/index/role/text/label: all change across random loads; flow still completes.
- 2026-12-22: User saw Kane builds locators from role too; button role is now picked per load from button/link/menuitem/tab/none, independent of tag.
