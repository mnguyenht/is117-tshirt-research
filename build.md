# Standard Issue: Build A/B (IS117-007)

Step 3 of the T-shirt record. It builds both approaches from the [Plan](./plan) and tries the same purchase in each.

**Status, 2026-12-03:** AI draft. Both versions are live on GitHub Pages and passed the live order check. Provisional launch choice: A (the learner's). Still pending: the classmate test.

**Tracked in:** [Build A/B issue #16](https://github.com/mnguyenht/is117-brand-assignment/issues/16), with one issue per piece: [#11 version B](https://github.com/mnguyenht/is117-brand-assignment/issues/11) · [#12 fit guide](https://github.com/mnguyenht/is117-brand-assignment/issues/12) · [#13 guest checkout](https://github.com/mnguyenht/is117-brand-assignment/issues/13) · [#14 order history](https://github.com/mnguyenht/is117-brand-assignment/issues/14) · [#15 help page](https://github.com/mnguyenht/is117-brand-assignment/issues/15).

## The two versions

Both sell the same shirt at the same fictional $15 price, with the same headline, size choices, fit guide, help page and order code. They differ in page order and in where checkout happens.

| | A: One shelf | B: The receipt |
| --- | --- | --- |
| Live link | <https://mnguyenht.github.io/is117-brand-assignment/> | <https://mnguyenht.github.io/is117-brand-assignment/receipt.html> |
| Flow | Shop page (price, sizes, fit guide, bag) → Shipping → Review → Done | One page that reads as a receipt: shirt, price, size, fit guide, quantity, running total, shipping form, then the confirmation stamp |
| Order history | `order.html`, shared by both versions | Same page |

Source: [brand repo](https://github.com/mnguyenht/is117-brand-assignment), [pull request #17](https://github.com/mnguyenht/is117-brand-assignment/pull/17). Version A is the shop (`public/index.html` and the checkout pages). Version B is `public/receipt.html`. Both save orders with `public/js/local-orders.js`.

**Run it locally:** in the brand repo, run `npm ci` once, then in PowerShell `$env:STORE_OFFLINE="1"; npm run dev` and open the printed address. A is `/`, B is `/receipt.html`.

## Changed from the plan

- **Orders are saved in browser storage, not SQLite** (learner's choice, 2026-12-03, from the AI's recommendation). GitHub Pages only serves files and cannot run the SQLite server, and the Build check reloads the published page to find the order. The SQLite server moves to Deferred.
- **Guest checkout on the published versions.** The GitHub Pages copy runs as the offline demo: no sign-in, no email sent, orders kept in this browser only. The Vercel site keeps real accounts.

## Checks

Run by Claude (AI) in a local Chromium preview of the offline demo, 2026-12-03, with fake information (`Alex Demo`, `alex@example.test`). These are automated observations, not a classmate's.

| Version | Task | Expected | Actual |
| --- | --- | --- | --- |
| A | Add to bag with no size | "Please pick a shirt size."; bag stays at 0 | As expected |
| A | Size and quantity: M × 2 and XL × 1 | $45.00 in the bag, checkout and review | $45.00 in all three (XL was picked by mistake for L; same price) |
| A | Guest checkout with the email empty | Email named in the error; no order saved | "Please enter your email.", focus moves to Email, 0 orders saved |
| A | Full demo order, then reload | Reference and total; both in history after reload | Reference `92607301`, $45.00; listed in "Demo order history." after reload |
| B | Place order with no size | Error; nothing saved | "Please pick a shirt size.", 0 saved |
| B | Quantity 0, then 11 | Error; nothing saved | "Choose a quantity from 1 to 10." both times, 0 saved |
| B | Email `alex@example` | Error | "Please enter a valid email, like alex@example.test." |
| B | M × 2 with fake information, then reload | $30.00 and a reference; both in history after reload | Reference `806B64A2`, $30.00; listed in the shared order history after reload. The email was not saved |
| Both | `npm run check` | Format, lint, unit and browser tests pass | Passed: 44 of 44 unit and server tests, 66 of 66 browser tests in Chromium, including axe scans and a 375 px overflow check on every store page. Axe finds common accessibility problems; it is not a full accessibility review |

## Same purchase, both versions

Counted from the built flow, from landing to the confirmation, for one shirt in M. Typing the six shipping fields is the same in both and is not counted.

| | A: One shelf | B: The receipt |
| --- | --- | --- |
| Pages | 4: shop, shipping, review, done | 1 |
| Taps | 5: size, Add to demo bag, Check out, Continue to payment, Place demo order | 2: size, Place demo order |

Fewer taps do not prove B is easier: the classmate test below is the real check.

## Live order check

Run by Claude (AI) on the published GitHub Pages links on 2026-12-03, after [PR #17](https://github.com/mnguyenht/is117-brand-assignment/pull/17) merged, in one browser with fake information (`Alex Demo`, `alex@example.test`).

| Version | Order | Reference | Total | After reload |
| --- | --- | --- | --- | --- |
| A | M × 2 through shop, shipping, review | `EB879326` | $30.00 | Listed in "Demo order history." with the same reference and total. Review step: button on screen without scrolling, no card fields |
| B | M × 2 on the receipt page | `B2475391` | $30.00 | Listed in the same order history, next to A's order |

Opening B in the same browser showed A's order in its Order history link, so both versions read one history. Orders stay in this browser only: another device or cleared site data will not show them.

## Classmate test

Not done yet. A classmate tries buying the same shirt in both versions without coaching. Record where they hesitated in each.

## Change from the learner's own review

After trying the versions, the learner found that on A's review step the place-order button sat below the fold, so a shopper had to scroll to find it: "it's kind of misleading." The button and its "Nothing is charged" note now come first, under "Almost there.", with the order and address below. The line under the title changed from "Check your order, then place it below." to "Check your order, then place it." A new browser test checks the button is fully on screen without scrolling at 375 × 667 and 1280 × 720 with three sizes in the bag. It failed before the change (button bottom at 1151 px on a 667 px screen) and passes after. Tracked in [#16](https://github.com/mnguyenht/is117-brand-assignment/issues/16).

Two motion changes followed, both from the learner ("I think it looks kind of off"; the headline "is missing an animation"):

- **The box-opening intro is gone.** The kraft flaps that covered the first page of each visit no longer play.
- **The headline's label-tape wipe is visible.** It was hidden: on the first page by the box flaps, and on every page by a fade of the whole heading at the same moment. The heading no longer fades, so each strip of tape wipes in left to right on its own (120 ms delay, 280 ms). On B, the receipt card still rises in under the start of the wipe.

Two browser tests cover them, both seen failing first.

## Launch choice

**Provisional: A, One shelf** (learner's choice, 2026-12-03). Reason, learner's words: "A seems perfectly fine because we iterated on this a lot already." Chosen before the classmate test; the reason is about how far A has been refined, and how A serves Alex better than B is not stated yet. To revisit after the classmate test.

## AI use

Claude (an AI assistant) planned the build and reviewed every change. Codex (another AI coding agent) wrote the code from Claude's written spec. Claude checked Codex's work against the spec, the diff and the test runs. The audience, brand, price, approaches and the storage choice are the learner's decisions.
