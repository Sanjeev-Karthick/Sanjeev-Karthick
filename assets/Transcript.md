# The Second Click

[Watch the film](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4) · [Sanjeev Karthick](https://github.com/Sanjeev-Karthick) · [Engineering notes](#a-closer-look-at-the-design)

Maya taps Buy just before a train enters a tunnel. Her phone loses its connection. An engineer in Chennai has spent a quarter working on the journey behind that tap.

This independent short dramatizes my portfolio. The customer, dialogue, screens, order values, train journey and event imagery are fictional. The engineer is an illustrated character with a scripted voice. The retry and repricing scenes explore design choices. They do not document a Samsung incident or disclose its internal implementation.

## [0:00 · The tunnel](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4)

*Rain streaks the window. A finger touches the screen.*

**Maya**  I tapped it once.

**Maya**  Then we hit the tunnel.

**Maya**  Did I just buy two?

## [0:09 · One quarter in Chennai](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=9.919)

**Narrator**  To answer Maya, we need to go back one quarter.

**Narrator**  And halfway around the world.

**Narrator**  Chennai. Sanjeev Karthick, software engineer.

**Narrator**  He spent over three years building Samsung’s US online store.

**Narrator**  He led a quarter-long project to take repeat checkout down to one click.

**Engineer**  The easy part? Drawing the button.

**Engineer**  The hard part is knowing when you can trust it.

**Engineer**  I had one quarter to get the whole journey right, from the first order to the next.

**Engineer**  What if she saved her card, but never agreed to save her address?

## [0:41 · Friday’s order](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=41.05)

**Maya**  Friday morning, I ordered a lavender Galaxy Z Fold8.

*Maya enables two independent settings on her first order.*

**Maya**  Save my address? Sure.

**Maya**  Save my payment method? That too.

## [0:50 · Monday’s change of address](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=50.213)

**Maya**  By Monday I’d packed the phone, the charger, the tickets…

**Maya**  And completely forgotten the case.

**Maya**  There’s my card. Wait. That’s my home address.

**Maya**  I need this at the hotel.

*The old quote expires. The button pauses while delivery and tax are recalculated.*

**Engineer**  Change one address, and the delivery options can change.

**Engineer**  So can the tax. Which total did she actually agree to?

**Engineer**  If the quote changes, pause. Show the new total before taking payment.

**Narrator**  That’s the catch with a shortcut. It still needs a way back.

*Maya reviews an express delivery quote for her hotel.*

**Maya**  Hotel. Tomorrow. Right price.

**Maya**  Buy.

## [1:21 · The missing reply](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=81.13)

*In a server corridor, runners represent requests. A retry carries the same key as the original attempt.*

**Narrator**  Now imagine the order goes through, but the reply never reaches the train.

**Engineer**  Two identical baskets could be two real purchases.

**Engineer**  It’s the attempt you have to recognize.

**Narrator**  One way to do it? Give that attempt a unique key.

**Narrator**  Keep the result. If the same request comes back, return the first order.

**Narrator**  A deliberate second purchase gets a new key.

**Maya**  Come on…

*The phone shows one confirmation for order 0418.*

**Maya**  One confirmation. One case.

## [1:47 · What a second is worth](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=107.496)

**Narrator**  There’s a reason retailers care about those seconds.

**Narrator**  At one Asian retailer, Cornell researchers followed 977 one-click shoppers.

**Narrator**  Their spending rose 28.5% on average after signing up.

**Narrator**  At Samsung US, Sanjeev’s team cut repeat checkout time by 30%.

**Narrator**  The feature contributed over six million dollars in annual revenue.

## [2:11 · A race for the lock](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=131.371)

**Narrator**  But Maya’s order was one of thousands.

**Narrator**  At peak, the cart service saw 15,000 requests a minute.

*Two carts compete for the same row. A second free ID gives the waiting cart another route.*

**Engineer**  Two carts reach for the same order ID. One gets the lock.

**Engineer**  Why make the other one wait?

**Narrator**  Sanjeev prepared IDs ahead of time and let carts skip locked rows.

**Narrator**  That shaved 80 milliseconds off cart creation.

**Narrator**  Then he ran fraud checks alongside independent service calls.

**Engineer**  Start them together. Wait for both.

**Narrator**  Seven percent more throughput at 7,000 requests a minute.

## [2:41 · Behind the store](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=161.906)

**Narrator**  For stock alerts, he queued the work and reused cached data. Three times faster.

**Narrator**  A perfectly good address could still get rejected.

**Narrator**  His address validation work contributed over $450,000 in annual revenue.

**Narrator**  He added a signature option for deliveries. Detractors fell five percent.

**Narrator**  Other clues were hiding in plain sight.

*An illustrative catalog comparison flags a mismatch between 256 GB and 512 GB.*

**Engineer**  Same model. Same color. Different storage.

**Narrator**  He paired Playwright with a language model to check partner listings, including Best Buy.

**Narrator**  Ten hours of manual work saved every week.

**Narrator**  He’d started as an intern, processing pricing files of over two gigabytes.

**Narrator**  Parallel workers saved the pricing team six hours a week.

## [3:23 · The hackathon](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=203.994)

**Narrator**  In 2025, a hackathon turned the question around.

**Engineer**  What if the cart could help fix itself?

**Narrator**  His team built AI Checkout Pilot.

**Narrator**  It retrieved guidance and called tools to resolve small cart problems.

*The team celebrates a runner-up finish.*

**Narrator**  More than fifty teams. Second place.

## [3:41 · Beyond Samsung](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=221.033)

**Narrator**  Beyond Samsung, Sanjeev kept following the evidence.

**Engineer**  An agent gives you an answer. Where did it come from?

**Narrator**  With Agent Bucket, he made files in object storage searchable, down to the original passage.

**Narrator**  In his Equity Research Assistant, separate agents chase prices, filings and news.

**Narrator**  A supervisor brings the evidence together in one brief.

*Back on the train, Maya checks her order.*

**Maya**  Found it.

**Maya**  Now, where did I put my ticket?

## [4:06 · Closing credits](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=246.545)

**Narrator**  Sanjeev Karthick. Backend systems and applied AI.

## A closer look at the design

The following examples explain engineering tradeoffs using Maya’s order. They illustrate general patterns and leave Samsung’s internal architecture private.

| What happens | Why it matters | One way to handle it |
| --- | --- | --- |
| Maya saves her address but skips the card. | A partial preference cannot complete the order on its own. | Keep the address and ask for a payment method. |
| She switches to another address. | Delivery options, tax or the final price could change. | Recalculate the total and let her review it before placing the order. |
| She clicks once and the response gets lost. | The server may already have created the order. | Give that purchase attempt a unique ID. A retry with the same ID and details should return the original outcome. An intentional second purchase gets a new ID. |

[Amazon Builders’ Library on safe retries](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) explains why matching a request ID is more reliable than guessing from two identical carts.

### What would I test?

- **Only one detail saved.** Offer the usual checkout path with the known field already filled. Leave the missing permission off.
- **Price changed in another tab.** Revalidate the quote at submission. If the total changed, ask for confirmation again.
- **Two requests in flight.** Claim the attempt key atomically for the signed-in customer. Reuse the same key when retrying the same purchase. Handle an in-progress request separately from one with a completed result.
- **A payment succeeded but the response timed out.** Reconcile the payment status before attempting another charge. A local database record alone cannot tell you what an external provider did.

The retry example and the cart performance work address different problems. An attempt key identifies repeated submissions of one purchase. A pool of precomputed order IDs lets unrelated carts make progress concurrently.

## Sources and measurement notes

- **Timeline and impact.** I led the feature over one quarter. The $6M+ figure is the annual revenue contribution I report for the feature. The 30% reduction concerns checkout time for returning shoppers. The $450K+ figure belongs to address validation. I keep the two revenue contributions separate because their attribution can overlap.
- [Cornell Chronicle, 2023](https://news.cornell.edu/stories/2023/02/one-click-checkout-increases-spending-and-engagement) describes a study of 977 people at one Asian retailer. Average spending rose 28.5% over the 15 months after enrollment relative to earlier spending. This is a separate study from the Samsung results.
- [Baymard Institute, June 2024](https://baymard.com/research-articles/checkout-flow-average-form-fields) measured 11.3 fields on average. The amount of information a shopper must handle can matter more than how many screens they visit.
- [Stripe Sessions, 2024](https://stripe.com/gb/sessions/2024/a-look-under-stripes-hood-using-data-to-demystify-payments) reported an average 14% relative lift in conversion among returning users in an A/B test of Link at businesses with many repeat customers. This measures the share of shoppers completing purchases.
- [Samsung Galaxy Z Fold8](https://www.samsung.com/in/smartphones/galaxy-z-fold8/) provided the product reference for this animation. The illustrated storefront represents the US shopping journey.

- [AI Checkout Pilot](https://www.linkedin.com/posts/activity-7387182033858600960-xOYV) was our team's runner-up submission at Samsung’s 2025 US E-Commerce AI Hackathon.
- [Agent Bucket](https://github.com/Sanjeev-Karthick/agent-bucket) and [Equity Research Assistant](https://github.com/Sanjeev-Karthick/equity-research-assistant) are my independent projects.

## Production credits

Original generated illustrations, animated interfaces, a synthesized score and three synthetic voices using Kokoro. Character close-ups use illustrated stills with camera movement, lighting and effects. The running and typing figures use skeletal motion capture.

Motion data from the [Carnegie Mellon University Graphics Lab Motion Capture Database](http://mocap.cs.cmu.edu/), supported by NSF grant 0196217. Clips 02_03 and 79_85 via the [BVH distribution](https://github.com/una-dinosauria/cmu-mocap), converted by Bruce Hahne.

This personal film is independent of Samsung and its retail partners.
