# Behind One Click

**Sanjeev Karthick** · Software engineer · [Samsung’s US online store](https://www.samsung.com/us/)

[Watch the film](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4) · [Back to profile](https://github.com/Sanjeev-Karthick)

Maya is a fictional shopper. The screens and product examples illustrate my work. A synthetic voice reads this first-person script.

## [00:00](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=0) Behind one click

*Maya pauses at her laptop.*

Why should Maya type her address twice? I’m Sanjeev Karthick. I led one-click checkout for Samsung’s US online store.

## [00:08](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=8) Friday • Buying the Fold

*Maya checks “Save address” and “Save card” separately before placing her order.*

On Friday, Maya buys a Galaxy Z Fold8 Ultra. She enters her address and card details. She chooses to save both for next time, then places her order.

## [00:20](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=20) Monday • Buying a case

*The saved details appear next to Edit links. Maya selects “Buy in one click” and sees the confirmation.*

On Monday, she’s back for a case. Here’s the part I built. Maya can review her saved address and card, change either one, or buy in one click. That’s it. Her order’s in. We cut checkout time by 30%.

## [00:34](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=34) Faster cart creation

*Cart A claims ID 1041. Cart B skips the locked row and claims ID 1042.*

But even opening a cart could mean waiting. Two carts could reach for the same order ID. I prepared IDs in advance and changed the locking logic. If one row was locked, the next cart skipped it. That saved 80 milliseconds per cart.

## [00:50](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=50) Parallel order checks

*The service call and fraud check start together. The order continues when both results arrive.*

At checkout, some checks ran one after another. I ran independent calls and fraud checks together, then waited for both results. The same API handled 7% more orders per minute.

## [01:03](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=63) Back-in-stock alerts

*A worker processes queued alerts and reuses the same cached product data.*

What if the case was sold out? I queued stock alerts and reused cached product data. That made processing three times faster.

## [01:11](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=71) Verifying product listings

*In this example the catalog says 256 GB and the partner listing says 512 GB. The mismatch is highlighted for review.*

And what if two stores listed different specs? I used Playwright to read the listings, and a language model to flag differences. That saved our team 10 hours a week.

## [01:21](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=81) One click

*Maya smiles as the film closes on Sanjeev Karthick’s name.*

For Maya, all that work comes down to one click.
