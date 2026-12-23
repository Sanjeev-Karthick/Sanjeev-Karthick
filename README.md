<h1 align="center">Sanjeev Karthick</h1>

<p align="center">
  <strong>Backend engineer &nbsp;·&nbsp; Applied AI</strong><br>
  <a href="https://www.linkedin.com/in/sanjeev-karthick/">LinkedIn</a> &nbsp; / &nbsp;
  <a href="https://github.com/Sanjeev-Karthick/agent-bucket">Agent Bucket</a> &nbsp; / &nbsp;
  <a href="https://github.com/Sanjeev-Karthick/equity-research-assistant">Equity Research Assistant</a>
</p>

I spent **3+ years at Samsung Electronics America** building cart, checkout, catalog and customer identity services for the [US online store](https://www.samsung.com/us/). Two questions shaped my work there. Why should a shopper type the same address twice? Why should two unrelated orders ever wait for each other?

<a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4" title="Play Again? · 1 minute 43 seconds">
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/again-small.webp">
    <img src="./assets/again.webp" width="100%" alt="Watch Again? A 1 minute 43 second film about one-click checkout, starring a returning shopper, a Galaxy Z Fold8 and a very persistent form.">
  </picture>
</a>

**Friday, a phone. Monday, the case.** Maya has already told the store where she lives. This time she has one hand free and very little patience.

I led the design and development of **one-click checkout** in **three months**. We cut checkout time for returning shoppers by **30%**. The feature contributed **$6M+ in annual revenue**.

[▶ Watch the film](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4) &nbsp; · &nbsp; [The first purchase](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4#t=35) &nbsp; · &nbsp; [The return visit](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4#t=49) &nbsp; · &nbsp; [What can go wrong?](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Again.mp4#t=59.6)

> **[Read the engineering story →](./Checkout.md)**  
> Why shoppers leave when a form forgets their work, what six research sources tell us about conversion, and how to handle a payment that might already have succeeded.

<a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Night-Shift.mp4" title="Play The Night Shift · 1 minute 58 seconds">
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/night-small.webp">
    <img src="./assets/night.webp" width="100%" alt="Watch The Night Shift. Two carts race for one order number in a clockwork city. A 1 minute 58 second film about backend engineering, automation and AI.">
  </picture>
</a>

**Two carts reach for order #418.** I changed how the cart service allocated order numbers so the second cart could take #419 and keep moving. Cart creation got **80 ms faster** at **15,000 requests a minute**.

[▶ Watch the film](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Night-Shift.mp4) &nbsp; · &nbsp; [The locked row](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Night-Shift.mp4#t=23) &nbsp; · &nbsp; [Parallel checks](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Night-Shift.mp4#t=32) &nbsp; · &nbsp; [AI hackathon](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Night-Shift.mp4#t=83) &nbsp; · &nbsp; [My projects](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Night-Shift.mp4#t=96.5)

<details>
<summary><strong>Inside the US store</strong> · Cart, orders, notifications and delivery</summary>

#### Why the second cart can move

I prepared a pool of order IDs in advance. When a transaction was already claiming an ID, another request could skip that locked row and claim an available one. This works because a new cart needs a unique number and can accept any available one. A request to update an existing order has to reach that exact order.

#### What has to finish before Place Order can proceed?

I ran fraud checks and independent service calls in parallel, then joined their results before proceeding. That let us spend less time waiting while keeping required checks in place. **Place Order throughput rose 7% at 7,000 requests per minute.**

#### After the customer leaves the page

- I moved in-stock alerts to a background queue and cached frequently used data. The worker processed notifications **3× faster**.
- I integrated a third-party address validator to reduce false rejections of valid addresses. The change contributed **$450K+ in annual revenue**.
- I added a delivery signature option to reduce missing-package complaints. It helped reduce **NPS detractors by 5%**.

</details>

<details>
<summary><strong>Behind the storefront</strong> · Pricing files and partner content</summary>

As an intern, I built a multithreaded processor for Excel pricing and discount files larger than 2 GB. It saved the team **6 hours each week**.

Later, I used Playwright to collect product content from partner sites including Best Buy and a language model to flag mismatches. Automating those checks saved **10 hours of manual verification each week**.

[Watch the tooling sequence](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Night-Shift.mp4#t=66)

</details>

## Can the cart help fix itself?

**[AI Checkout Pilot](https://www.linkedin.com/posts/activity-7387182033858600960-xOYV) · 2nd place among 50+ teams**  
At Samsung’s 2025 US E-Commerce AI Hackathon, my team built a helper that retrieved relevant checkout guidance and used MCP tools to resolve minor cart issues. [Watch the team’s story](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@4708d4f0d8cb0de7704b23c4074c887448e25b63/assets/Night-Shift.mp4#t=83).

## What I build independently

### [Agent Bucket ↗](https://github.com/Sanjeev-Karthick/agent-bucket)

*Which file contains the answer, and where exactly does it say that?* I built a search service that indexes passages from S3-compatible storage in LanceDB and returns the source URI with each match. People can search in the web console. Agents use the same index through a read-only MCP tool.

[Run the offline demo](https://github.com/Sanjeev-Karthick/agent-bucket#quickstart-offline-demo) · [Architecture](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/architecture.md) · [Why a single node?](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/adr/0001-single-node-first.md)

### [Equity Research Assistant ↗](https://github.com/Sanjeev-Karthick/equity-research-assistant)

*What happened to a stock last week, and what did the company actually report?* I used Amazon Bedrock to coordinate agents that retrieve prices, filings and news. They combine the findings in a brief with sources and retain context for follow-up questions.

[Architecture](https://github.com/Sanjeev-Karthick/equity-research-assistant#architecture) · [API examples](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/API.md) · [Agent roles](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/FEATURES.md)

---

**My toolkit** &nbsp; TypeScript, Node.js, Java, Spring Boot, Python, PostgreSQL, Redis, RabbitMQ, AWS, Docker, Playwright, Bedrock, MCP, New Relic and Grafana.

**B.E. Computer Science and Engineering** · College of Engineering, Guindy, Anna University

[Connect on LinkedIn](https://www.linkedin.com/in/sanjeev-karthick/) &nbsp; · &nbsp; [Explore my repositories](https://github.com/Sanjeev-Karthick?tab=repositories&type=public) &nbsp; · &nbsp; [Film transcripts and credits](./assets/Transcript.md)

<sub>Independent portfolio films with fictional scenes, illustrated interfaces and synthetic narration. Project outcomes are from my work. Industry research is linked separately in the <a href="./Checkout.md">case study</a>.</sub>
