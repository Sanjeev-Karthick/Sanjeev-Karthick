<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4" title="Play The Second Click · 4:14">
    <picture>
      <source media="(max-width: 680px)" srcset="./assets/The-Second-Click-mobile.webp">
      <img src="./assets/The-Second-Click.webp" width="100%" alt="Sanjeev Karthick · Backend engineering and applied AI. Watch The Second Click, a 4:14 short film about a lost signal, one-click checkout and the engineer behind it.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4"><strong>▶ Watch The Second Click · 4:14</strong></a> &nbsp; · &nbsp;
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=131.371">Backend</a> &nbsp; · &nbsp;
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=203.994">AI hackathon</a> &nbsp; · &nbsp;
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=221.033">Side projects</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/sanjeev-karthick/">LinkedIn ↗</a>
</p>

I’m **Sanjeev Karthick**. I build backend systems and AI tools. I spent 3+ years at **Samsung Electronics America** working on cart, checkout, catalog and customer identity for the [US online store](https://www.samsung.com/us/). My own projects explore how AI agents can find evidence in [private files](https://github.com/Sanjeev-Karthick/agent-bucket) and [financial reports](https://github.com/Sanjeev-Karthick/equity-research-assistant).

### She tapped once. The train went dark.

Maya [buys a Galaxy Z Fold8](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=41.05) on Friday. On Monday, she remembers the case. She [changes delivery to her hotel](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=55.948), checks the new total and taps Buy. The train enters a tunnel before the confirmation arrives. [What happens if her phone tries again?](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=81.13)

I led the design and development of **one-click checkout** over one quarter. We cut checkout time for returning shoppers by **30%**. The feature contributed **$6M+ in annual revenue**. [Watch the results](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=121.772) or [explore the design questions](./assets/Transcript.md#a-closer-look-at-the-design).

<sub>Independent portfolio film with fictional scenes and synthetic voices. &nbsp; <a href="./assets/Transcript.md">Transcript, credits and sources</a> &nbsp; · &nbsp; <a href="https://github.com/Sanjeev-Karthick/Sanjeev-Karthick/raw/bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4">Download MP4</a></sub>

<details>
<summary><strong>How does this compare with other stores?</strong></summary>

[Cornell researchers](https://news.cornell.edu/stories/2023/02/one-click-checkout-increases-spending-and-engagement) followed 977 customers at one Asian retailer. In the 15 months after adopting one-click shopping, they spent **28.5% more on average** than before. That finding is specific to that retailer and measures spending per shopper.

[Baymard’s 2024 research](https://baymard.com/research-articles/checkout-flow-average-form-fields) found an average of **11.3 fields** per checkout. How much a shopper has to enter can matter more than how many pages they visit.

In a [separate Stripe A/B test](https://stripe.com/gb/sessions/2024/a-look-under-stripes-hood-using-data-to-demystify-payments), businesses with many repeat customers saw an average **14% relative increase in returning-user conversion** when they offered Link. Stripe measured how often returning shoppers completed a purchase. My **30%** figure measures the reduction in checkout time at Samsung US.

</details>

## What I built at Samsung

| In the film | Engineering work | Outcome |
| :--- | :--- | :--- |
| [Cart creation](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=133.869) | I precomputed order IDs and made the cart service skip locked rows so concurrent requests could claim different IDs. | **80 ms faster** at 15,000 requests/min |
| [Place Order](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=151.443) | I ran fraud checks and independent calls in parallel, then joined their results before the order proceeded. | **7% higher throughput** at 7,000 requests/min |
| [Stock alerts](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=161.906) | I moved notifications to a background queue and cached frequently requested data. | **3× faster** processing |
| [Address checks](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=166.962) | I integrated a third-party validator to reduce false rejections of valid addresses. | **$450K+** annual revenue contribution |
| [Delivery](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=176.285) | I added a signature option to help reduce missing-package complaints. | Helped reduce **NPS detractors by 5%** |
| [Partner listings](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=181.604) | I combined Playwright and a language model to check product content on retail sites including Best Buy. | **10 hours saved per week** |
| [Pricing internship](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=195.041) | I built a multithreaded processor for Excel pricing and discount files larger than 2 GB. | **6 hours saved per week** |

## Applied AI

> **[AI Checkout Pilot ↗](https://www.linkedin.com/posts/activity-7387182033858600960-xOYV) · 2nd place among 50+ teams**  
> At Samsung’s 2025 US E-Commerce AI Hackathon, my team used RAG and MCP to guide shoppers through checkout and resolve minor cart issues automatically. [See the hackathon scene](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@bce714c3c2c9f7c582af8c2f179f75c486c88bc1/assets/Behind-One-Click.mp4#t=203.994).

<p align="center">
  <a href="https://github.com/Sanjeev-Karthick/agent-bucket"><img src="./assets/bucket-preview.webp" width="375" alt="Open Agent Bucket. Search S3 files through REST or MCP and trace matches to the source."></a>
  <a href="https://github.com/Sanjeev-Karthick/equity-research-assistant"><img src="./assets/equity-preview.webp" width="375" alt="Open Equity Research Assistant. Combine market data, filings and news into a research brief with sources."></a>
</p>

<details>
<summary><strong>Agent Bucket</strong> · Which file explains how to rotate access keys?</summary>

I built a search service for S3-compatible storage. It indexes passages in LanceDB and returns the source URI with each match. Agents can call the read-only `search_objects` tool through MCP. People can search from a web console or the REST API.

[Run the offline demo](https://github.com/Sanjeev-Karthick/agent-bucket#quickstart-offline-demo) · [Architecture](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/architecture.md) · [Why a single node?](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/adr/0001-single-node-first.md)

</details>

<details>
<summary><strong>Equity Research Assistant</strong> · How did Apple’s share price move last week, and what news came out?</summary>

I used Amazon Bedrock to coordinate agents that retrieve prices through Lambda, search news and filings, and combine the findings into a brief with sources. A session ID keeps follow-up questions in context.

[System diagram](https://github.com/Sanjeev-Karthick/equity-research-assistant#architecture) · [API examples](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/API.md) · [Agent roles](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/FEATURES.md)

</details>

## Tools I work with

**Services** &nbsp; TypeScript, Node.js, Java, Spring Boot, Python  
**Storage and messaging** &nbsp; PostgreSQL, CockroachDB, Redis, RabbitMQ  
**AI and infrastructure** &nbsp; Amazon Bedrock, OpenSearch, MCP, AWS, Docker, Playwright  
**Observability** &nbsp; New Relic, Grafana

---

**Sanjeev Karthick** · B.E. Computer Science and Engineering, College of Engineering, Guindy, Anna University

[Connect on LinkedIn](https://www.linkedin.com/in/sanjeev-karthick/) · [Explore my repositories](https://github.com/Sanjeev-Karthick?tab=repositories&type=public)

