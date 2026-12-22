# Behind One Click

**Sanjeev Karthick** · [Watch the animated podcast](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4) · [GitHub profile](https://github.com/Sanjeev-Karthick)

Lena and Maya are fictional characters voiced with speech synthesis. This episode illustrates my engineering work on [Samsung’s US online store](https://www.samsung.com/us/). The dialogue, sample screens, IDs and retailer listings are illustrative. The shopper’s comments are scripted.

[Sources and measurement notes](#sources-and-measurement-notes)

## [00:00](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=0) The forgotten case

*Lena and Maya sit across from each other in a recording studio.*

**Lena**  
Maya, you forgot something.

**Maya**  
Oh, the case! I bought the phone and forgot the case.

**Lena**  
So you had to do checkout all over again?

**Maya**  
That’s what I thought. Watch this.

## [00:10](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=9.55) Friday · Save by choice

*Maya selects two separate options to save her shipping address and payment method before placing her order.*

**Maya**  
Friday, I ordered the lavender Galaxy Z Fold8. I typed in my address and my card details. I chose to save the address, and the card. Then I placed my order.

## [00:21](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=20.638) Monday · One click

*The case checkout shows a saved address, a masked card and an Edit link beside each. Maya selects Buy in one click.*

**Lena**  
And on Monday?

**Maya**  
I found the case. Look, there’s my apartment number.

**Lena**  
Hang on. Can you still change where it goes?

**Maya**  
Yep. Right there. But I’m home this week, so… One click. Done.

## [00:32](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=32.17) Sanjeev’s role

*Sanjeev Karthick led design and development of one-click checkout for returning shoppers.*

**Lena**  
That’s the checkout Sanjeev Karthick led, from design through implementation. He built it for Samsung’s US online store.

**Maya**  
Why does saving a little typing matter?

## [00:42](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=41.987) What other sites measured

*Baymard measured an average of 11.3 fields. Stripe compared offering Link with its regular checkout in a separate test.*

**Lena**  
Baymard counted over eleven fields in the average checkout. And in a separate test across businesses with lots of repeat buyers, Stripe saw returning shoppers convert 14% more often when offered Link.

## [00:55](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=54.949) Samsung US results

*The two project metrics cover time spent checking out and annual revenue contribution.*

**Maya**  
Okay, what changed at Samsung?

**Lena**  
For returning shoppers, checkout took 30% less time. The feature contributed over six million dollars in annual revenue.

## [01:05](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=65.142) When saved details change

*These are general design questions. In the example, a retry of the same request resolves to the original order ID.*

**Maya**  
All that, just by remembering my card?

**Lena**  
Well, what if your card expires? Or the price changes? You need a way to fix the details before you pay. And if the connection drops, a retry shouldn’t create a second order.

**Maya**  
So, what’s happening behind that button?

## [01:20](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=80.049) Inside the backend

*The conversation cuts to animated system diagrams.*

**Lena**  
Let’s follow a request through Sanjeev’s backend work.

## [01:23](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=83.393) Cart creation

*Cart A holds a lock on order ID 481. Cart B skips the locked row and claims ID 482. Cart creation latency fell 15%.*

**Lena**  
First, the cart. Two requests reach for the same order ID. One holds the lock. The other waits. Sanjeev prepared IDs in advance so the second cart could skip the locked row. At 15,000 requests a minute, cart creation was 80 milliseconds faster.

## [01:40](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=99.75) Place Order API

*The service call and fraud check start together. The order waits for both responses. Peak traffic reached 7,000 requests per minute.*

**Lena**  
Next, placing the order. Watch the fraud check wait its turn. Sanjeev ran independent calls in parallel, then waited for both results. Same checks. Seven percent more throughput.

## [01:51](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=111.405) Stock alerts

*Background workers can reuse a product lookup for several alerts.*

**Lena**  
Stock alerts had a different problem. Repeated lookups. He queued the jobs and reused cached data. Processing tripled in speed.

## [02:00](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=119.714) Product checks

*The illustrated catalog lists 256 GB while the same SKU on a partner page says 512 GB. The mismatch goes to a reviewer.*

**Lena**  
And here’s a mismatch a shopper might miss. The same model, two different storage sizes. Sanjeev used Playwright to read retailer pages, and a language model to flag differences. That saved the team ten hours a week.

## [02:13](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=132.697) Back in the studio

*The phone is sitting on the studio table.*

**Lena**  
So, Maya. Did the case fit?

**Maya**  
Perfectly. Now, where did I put the phone?

## A closer look at the design

The following examples explain engineering tradeoffs using Maya’s order. They illustrate general patterns and leave Samsung’s internal architecture private.

| What happens | Why it matters | One way to handle it |
| --- | --- | --- |
| Maya saves her address but skips the card. | A partial preference cannot complete the order on its own. | Keep the address and ask for a payment method. |
| She switches to another address. | Delivery options, tax or the final price could change. | Recalculate the total and let her review it before placing the order. |
| She clicks once and the response gets lost. | The server may already have created the order. | Give that purchase attempt a unique ID. A retry with the same ID and details should return the original outcome. An intentional second purchase gets a new ID. |

[Amazon Builders’ Library on safe retries](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) explains why matching a request ID is more reliable than guessing from two identical carts.

## Sources and measurement notes

- [Baymard Institute, June 2024](https://baymard.com/research-articles/checkout-flow-average-form-fields) measured 11.3 fields on average. The amount of information a shopper must handle can matter more than how many screens they visit.
- [Stripe Sessions, 2024](https://stripe.com/gb/sessions/2024/a-look-under-stripes-hood-using-data-to-demystify-payments) reported an average 14% relative lift in conversion among returning users in an A/B test of Link at businesses with many repeat customers. This measures the share of shoppers completing purchases.
- **My Samsung US project** measured a different outcome. Checkout time for returning shoppers fell 30%. The feature contributed $6M+ in annual revenue. These figures come from my project experience and I report them separately from the industry studies.
- [Samsung Galaxy Z Fold8](https://www.samsung.com/in/smartphones/galaxy-z-fold8/) provided the product reference for this animation. The illustrated storefront represents the US shopping journey.
