# China Platform Price Checks

This amends the shopping skill for Chinese platforms such as JD, Pinduoduo and Taobao, where the displayed price and stock depend on the delivery location, the seller type and which membership or coupon produced the number, and for judging discounted old stock against an offline price. The base skill supplies everything else.

## Set the delivery location before checking stock

- Carry the user's delivery city and district into the `browser.browse` brief and ask the browser task to set the site's delivery location to it before reading stock or delivery estimates. A city and district are enough for this. Send an exact address only when checkout needs it.

- Report stock as belonging to the location the page actually showed. When that location is not the user's, say so in the same message as the stock claim and recheck against the user's location before the user orders. Never present another city's in-stock size as available to the user.

## Separate price kinds and seller terms

- Name which price each number is, such as the list price, a store membership join price, a platform membership price, a coupon price or a limited-time price. A store join price is not a platform membership price, even when the account holds that membership and the page shows no separate membership price.

- State the condition attached to the number you recommend on, such as joining the store, meeting a coupon threshold or a countdown that ends the discount, and give the regular price beside a limited-time one. Say when the price was checked, since these numbers move within a day.

- Compare sellers on their terms as well as their price. Distinguish self-operated, official flagship, third-party and cross-border global purchase listings, and surface what the cheaper one costs in returns, since a global purchase listing may exclude no-reason returns and require ID clearance and tax handling.

## Compare across the platforms the user actually uses

- Check the other Chinese platforms the user buys from before naming a first choice, not only the one that is easiest to browse. A recommendation built on one platform can be undercut by a large margin on another.

- Treat a platform whose web version hides prices or offers no buy button as a price source the user completes in the app. Do not keep retrying its web login codes after repeated rejections, since that risks locking the account. Ask the user for an app screenshot or link when that platform's price would change the ranking.

- Verify a user-supplied screenshot against the exact model code, variant, seller, return terms and size before acting on it. When it verifies lower than your first choice, change the recommendation and say what changed it. Claim only the lowest price among the platforms actually checked, never a web-wide lowest.

- Confirm footwear sizes by inner length in centimetres when the brand uses fractional or foreign size labels or runs small, and check the seller's own size table against the official one, since third-party listings sometimes label the same item differently.

## Judge old stock by month and returns, not the year alone

- Treat a production year as incomplete evidence. Ask for the production month from the box label or listing, or a screenshot showing it, before giving a firm buy or skip call on discounted old stock such as footwear.

- Weigh the month with the seller type, authenticity marks, size availability and the return terms together. A deep discount only holds up when the user can inspect the item on arrival and return it if the materials have aged, so a no return old stock listing needs a much stronger reason than price alone.

- Compare the online price with the offline price as a trade, not only a gap. Name what the offline premium buys, such as a newer batch, trying the size on and local after sales, and check both prices against the budget the user set.

- Give a conditional answer when the month or return terms are unknown, and say which fact flips it. Avoid a hard calendar cutoff presented as fact, since storage conditions change how fast glue, foam and rubber age.

- Tell the user what to check inside the return window. For footwear that means the model code and production month on the box, membrane or material tags, flexing the toe for sole separation, pressing the midsole for hardness or brittleness, and checking outsole edges, with any failure going back before the window closes.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [JD](https://www.jd.com/) for price, stock and seller checks through `browser.browse`. Carry in the exact model and size, and verify the delivery location the page shows before trusting its stock.

## Alternatives for better results

- Search other platforms by the exact model code rather than the product title, since listing titles are keyword-stuffed and the same title can cover several variants at different prices.
