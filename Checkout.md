# Why did the store ask me twice?

[▶ Watch *Again?* · 1:43](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4) · [Back to my portfolio](./README.md) · [Read the film](./assets/Transcript.md#again)

**Sanjeev Karthick · One-click checkout · Samsung Electronics America**

On Friday, Maya buys a foldable phone. On Monday she comes back for the case. She remembers the store, the product and her apartment number. Why does the store seem to remember nothing about her?

I led the design and development of one-click checkout for the [Samsung US online store](https://www.samsung.com/us/) over **one quarter, or three months**. We reduced checkout time for returning shoppers by **30%**. The feature contributed **$6M+ in annual revenue**. The three months describe how long we spent building the product. The revenue figure covers a year.

Maya is fictional. The store that erases her card in the opening scene illustrates a finding from usability tests. It doesn't depict a specific Samsung bug. The designs below explain the problem using public patterns and invented examples. They omit private implementation details.

## Where typing costs a sale

[Watch the mistake at 0:11](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4#t=11)

Picture a shopper with one hand on the phone and a card in the other. She types the card number, puts the card back in her bag and presses Continue. The site flags a typo in the ZIP code. She fixes it. Now the card field is empty.

The cost of that typo is bigger than a keystroke.

1. **Retrieval.** An address may come from memory. A card number often means finding a physical card or opening another app.
2. **Transcription.** Switching between letters, digits and punctuation breaks the rhythm. A small screen can hide the field label or the error while the keyboard is up.
3. **Verification.** A shopper can recognize a saved address in seconds. Typing it requires checking each part, including an apartment number that an address suggestion might omit.
4. **Recovery.** An unrelated error can undo correct work. A shopper who just lost a card number has to decide whether another attempt is worth it.
5. **Interruption.** Every extra task leaves time for a call, a train stop or a second thought. It takes one gesture to close the tab. Completing the form may take dozens.

That final decision connects usability to conversion. If 100 shoppers start checkout and five more leave before payment, five fewer reach the point where they could buy. Some might have failed payment or left later anyway. Counting every abandoned form as a lost order would exaggerate the effect.

## What different studies actually measured

| Evidence | Finding | What it tells us |
| --- | --- | --- |
| [Baymard usability tests](https://baymard.com/research-articles/preserve-card-details-on-error) | Multiple participants quit after an unrelated validation error cleared a correctly entered 16-digit card number. | The researchers watched people abandon over re-entry. A usability test cannot tell us how often that happens across all stores. |
| [Baymard checkout benchmark](https://baymard.com/research-articles/checkout-flow-average-form-fields) | The 2024 average was **11.3 fields**. Baymard estimated most sites could manage with **8**. | Moving the same fields onto a single page can leave the workload intact. Count the decisions and entries a person has to make. |
| [Baymard US survey](https://baymard.com/blog/cart-abandonment-rate) | After setting aside people who were just browsing, **17%** cited a long or complicated checkout among their reasons for abandoning. | This includes several kinds of complexity. Costs and delivery speed matter too. It cannot establish the share of sales recoverable by reducing typing. |
| [Google Chrome, US forms](https://developer.chrome.com/blog/autofill-insights-2024) | Across thousands of address and payment forms and millions of page loads, autofill users spent about **35% less time** filling forms and abandoned them **75% less frequently** on average. Partial autofill counted. | This is an observational comparison. People comfortable using autofill may already finish more often. Submitting a form is only one step in buying something. |
| [Stripe Sessions, Link A/B test](https://stripe.com/gb/sessions/2024/a-look-under-stripes-hood-using-data-to-demystify-payments) | At businesses with many repeat shoppers, offering Link produced **14% higher returning-user conversion** on average versus the standard experience. | This is the closest direct evidence here for completed purchases. The test changed the whole Link experience, so it cannot isolate the effect of each keystroke. |
| [Cornell research at one Asian retailer](https://news.cornell.edu/stories/2023/02/one-click-checkout-increases-spending-and-engagement) | Among **977** one-click adopters, average spending rose **28.5%** in the 15 months after enrollment compared with earlier spending. | This measures longer-term spending at one retailer, which can change with order frequency and basket size. |

**A useful distinction.** In an illustrative store where 50 out of 100 returning shoppers buy, a 14% relative lift would mean 57 purchases, a gain of seven percentage points. Stripe's result describes its own test. Samsung's 30% figure measures time. Neither gives a universal revenue multiplier.

## Three months behind one tap

[Friday, 0:35](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4#t=35) · [Monday, 0:49](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4#t=49) · [When something changes, 0:59](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4#t=59.6)

Friday establishes permission. Maya opts to remember the delivery address and the payment method independently. Monday establishes intent. She sees the item, destination, masked payment method and current total together, with a way to edit them, before she chooses to buy.

The engineering question is **when is the shortcut safe to offer?** A reference design can answer it with a series of decisions. These are examples of how I would reason about the edge cases.

| Situation | What the shopper sees | What the service needs to do |
| --- | --- | --- |
| Only the address was saved | The destination is ready. Choose a payment method. | Respect both preferences independently. Support ordinary checkout when neither is saved. |
| A different person signed in on the same phone | Their own choices or a fresh checkout | Resolve references against the authenticated account. Recheck ownership at submission. |
| The payment method expired | Replace the card while keeping the address | Use a payment-provider reference and masked display details. Check usability and handle a required verification step. |
| The shopper moves from one city to another | A revised delivery promise and total | Re-evaluate shipping, tax and any location-dependent discounts. Ask the shopper to accept a changed amount. |
| The last case sells while the page is open | A clear stock message and a way back | Revalidate availability before commitment. Handle any payment authorization already in flight. |
| The network drops after Buy | A pending state, then one confirmation | Identify the original attempt, find its outcome and reconcile uncertainty before permitting a new charge. |

### The hardest failure looks like silence

Maya taps once. The server records order **#418**, but her phone never receives the answer. From the phone's point of view, this looks exactly like a request that never arrived. Disabling the button helps with double taps. It cannot tell the server what happened.

In a reference design, the client reuses a stable attempt ID when retrying the same purchase. The service ties it to the account and a fingerprint of the agreed cart, destination and amount. The service claims the ID atomically. A second request for the same attempt returns the recorded order or a pending status while work continues. A different payload under the same ID requires a fresh review.

Payment is a separate system. If it approves a charge just before the store loses its response, an order record alone may be incomplete. A payment reference and a way to query or reconcile the provider's result let the store recover without blindly charging again. A genuinely new purchase gets a new ID, even for an identical case.

Further reading on this pattern comes from the [AWS Builders’ Library on safe retries](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).

## How I would measure the business effect

The **$6M+ annual contribution** is the project outcome I report. I haven't published Samsung traffic, order values, experiment data or an attribution model here. The example below is a way to evaluate a comparable feature at another store.

- Assign eligible returning shoppers to the standard experience or the shortcut. Keep assignments stable across visits. Include everyone assigned, even people who never tap the shortcut.
- Measure completed purchases per assigned shopper over the same window. Track checkout starts, validation failures, corrections, payment attempts and confirmed orders to see where people leave. Record event types without raw field contents.
- Compare median and slow-end completion time alongside abandonment. Timing successful purchases alone can make a broken flow look faster if the slowest shoppers give up.
- Compare net revenue per assigned shopper after cancellations and refunds. Check duplicate charges, fraud, support contacts, wrong-address deliveries and payment failures before expanding.
- Separate mobile and desktop, browser autofill availability, and fully saved versus partially saved profiles. For a cleaner test of repeated typing, hold prices, delivery options and payment choices fixed and vary only whether eligible fields need to be re-entered.

**Illustrative arithmetic.** Suppose two equally sized groups each contain 10,000 eligible shoppers. One records 5,000 purchases and the other 5,150. The difference is 1.5 percentage points of conversion, or 3% relative. If net revenue averages $80 per order in both groups, the difference is $12,000 over the test window, or $1.20 per assigned shopper. A full-year estimate would need representative volume, seasonality and uncertainty bounds. These invented inputs have no role in the Samsung figure.

[▶ Return to Maya’s story](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4) · [▶ The Night Shift](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Night-Shift.mp4) · [Sanjeev Karthick](https://github.com/Sanjeev-Karthick)
