<p align="center">
<picture>
  <source media="(max-width: 680px)" srcset="./assets/profile-compact.svg">
  <img width="752" src="./portfolio.svg" alt="Sanjeev Karthick, Software Engineer in backend systems and applied AI. 3+ years at Samsung. 30% less checkout time, 80 ms faster cart creation, 3× faster stock notification processing.">
</picture>
</p>

<p align="center">
  <a href="#projects"><strong>Projects</strong></a> &nbsp;·&nbsp;
  <a href="#engineering"><strong>Impact</strong></a> &nbsp;·&nbsp;
  <a href="#stack"><strong>Stack</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sanjeev-karthick/"><strong>LinkedIn</strong></a>
</p>

I’ve worked on [Samsung’s US online store](https://www.samsung.com/us/), where I led one-click checkout for returning shoppers. Our cart service handled up to **15,000 requests a minute**.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@7ff02d69ce95289e9df1136cf50f8874471d3ca0/assets/Samsung-US-Checkout-Reel.mp4">
    <picture>
      <source media="(max-width: 680px)" srcset="./assets/checkout-film-compact.webp">
      <img width="752" src="./assets/checkout-film.webp" alt="Watch the 26-second film. Follow a Galaxy S25 Ultra through one-click checkout on Samsung’s US online store, then see the engineering behind it.">
    </picture>
  </a><br>
  <sub>My recreation of the Samsung US checkout flow &nbsp;·&nbsp; <a href="https://github.com/Sanjeev-Karthick/Sanjeev-Karthick/raw/refs/heads/main/assets/Samsung-US-Checkout-Reel.mp4">Download MP4 (4.4 MB)</a></sub>
</p>

## Projects

<p align="center">
  <a href="https://github.com/Sanjeev-Karthick/agent-bucket"><img width="372" src="./assets/agent-bucket.svg" alt="Agent Bucket · Search S3 files with REST or MCP and trace matches to their source. FastAPI and LanceDB. Open repository."></a>
  <a href="https://github.com/Sanjeev-Karthick/equity-research-assistant"><img width="372" src="./assets/equity-research.svg" alt="Equity Research Assistant · Combine filings, market data and news into a research brief. Amazon Bedrock, Lambda and OpenSearch. Open repository."></a>
</p>

<details>
<summary><strong>Agent Bucket</strong> · How does a search work?</summary>

An operator syncs a bucket prefix. The service reads the files, splits them into passages and indexes them locally in LanceDB. The original files stay in S3.

An agent can then call the read-only MCP tool `search_objects`.

```json
{
  "request": {
    "query": "rotate access keys",
    "mode": "keyword",
    "limit": 3
  }
}
```

Each match includes the source URI, the passage and its score. The same search works through REST and the web console.

[Run the offline demo](https://github.com/Sanjeev-Karthick/agent-bucket#quickstart-offline-demo) · [Architecture](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/architecture.md) · [Why a single node?](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/adr/0001-single-node-first.md)

</details>

<details>
<summary><strong>Equity Research Assistant</strong> · How do the agents split the work?</summary>

*“How did Apple’s share price move last week, and what news came out?”*

A Bedrock supervisor routes this question to specialist agents.

- The **market data agent** requests price history through Lambda.
- The **news agent** searches the knowledge base and can look up recent coverage.
- The **summarizer** combines the findings into a brief with sources.

The `POST /research` response includes a `session_id` for follow-up questions.

[System diagram](https://github.com/Sanjeev-Karthick/equity-research-assistant#architecture) · [API examples](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/API.md) · [Agent roles](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/FEATURES.md)

</details>

## Engineering

<sub>Select an animation to jump to its scene in the film. Expand a result to see how I built it.</sub>

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@7ff02d69ce95289e9df1136cf50f8874471d3ca0/assets/Samsung-US-Checkout-Reel.mp4#t=2.5" title="See a one-click order"><img width="372" src="./assets/one-click-checkout.svg" alt="Play from 0:02. One-click checkout. A returning shopper selects Buy now for a Galaxy S25 Ultra and sees an order confirmation. Checkout time fell 30%."></a>
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@7ff02d69ce95289e9df1136cf50f8874471d3ca0/assets/Samsung-US-Checkout-Reel.mp4#t=8" title="See how carts skip a locked order ID"><img width="372" src="./assets/row-contention.svg" alt="Play from 0:08. Database row locks. Cart A claims one order ID. Cart B skips that locked row and claims the next available ID, saving 80 ms in cart creation."></a>
</p>

<details>
<summary><strong>30% less time</strong> · One-click checkout</summary>

I led the design and implementation of one-click checkout. Returning shoppers could place a repeat order in fewer steps, cutting checkout time by **30%**.

</details>

<details>
<summary><strong>80 ms saved</strong> · Row lock contention</summary>

At peak traffic, cart requests competed for order IDs. I precomputed IDs and used non-blocking row locks. When one request held a lock, another could claim a different ID immediately. Cart creation latency fell **80 ms (15%)**.

</details>

<details>
<summary><strong>7% more throughput</strong> · Parallel calls</summary>

<p align="center"><a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@7ff02d69ce95289e9df1136cf50f8874471d3ca0/assets/Samsung-US-Checkout-Reel.mp4#t=12" title="See order checks run in parallel"><img width="438" src="./assets/parallel-calls.svg" alt="Play from 0:12. Before, a service call and a fraud check ran in sequence. After, they run in parallel and join before the order proceeds."></a></p>

I ran independent service calls and fraud checks in parallel, then joined their results before continuing. At **7,000 requests per minute**, this increased Place Order API throughput by **7%**.

</details>

<details>
<summary><strong>3× faster processing</strong> · Stock alerts</summary>

<p align="center"><a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@7ff02d69ce95289e9df1136cf50f8874471d3ca0/assets/Samsung-US-Checkout-Reel.mp4#t=15.5" title="See the back-in-stock alert"><img width="438" src="./assets/stock-alerts.svg" alt="Play from 0:15. The Galaxy S25 Ultra returns to stock. Notification jobs enter a queue and reuse cached data to send alerts."></a></p>

I moved back-in-stock notification jobs to an asynchronous queue and cached frequent lookups. Reusing the same product data across jobs tripled processing speed.

</details>

<details>
<summary><strong>10 hrs/week saved</strong> · Product checks</summary>

<p align="center"><a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@7ff02d69ce95289e9df1136cf50f8874471d3ca0/assets/Samsung-US-Checkout-Reel.mp4#t=19" title="See a product listing check"><img width="438" src="./assets/content-checks.svg" alt="Play from 0:19. Illustrative comparison of two storage capacities. An LLM flags a mismatch between a catalog entry and a retailer listing."></a></p>

I used Playwright to collect product content from partner retailers, including Best Buy. Automating the checks with an LLM saved the operations team **10 hours a week**.

</details>

<p align="center">
<a href="https://www.linkedin.com/posts/activity-7387182033858600960-xOYV">
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/checkout-pilot-compact.svg">
    <img width="752" src="./assets/checkout-pilot.svg" alt="AI Checkout Pilot · 2nd place among 50+ teams at the Samsung US E-Commerce AI Hackathon 2025. See the LinkedIn post.">
  </picture>
</a>
</p>

My team and I used RAG and MCP to guide shoppers through checkout and automatically resolve minor cart issues.

## Stack

**Backend** &nbsp; `TypeScript` `Node.js` `Java` `Spring Boot` `Python`  
**Data & messaging** &nbsp; `PostgreSQL` `CockroachDB` `Redis` `RabbitMQ`  
**Applied AI** &nbsp; `Amazon Bedrock` `OpenSearch` `RAG` `MCP`  
**Infrastructure & tools** &nbsp; `AWS` `Docker` `New Relic` `Grafana` `Playwright`

---

<p align="center">
  <strong>College of Engineering, Guindy · Anna University</strong><br>
  <sub>B.E. in Computer Science and Engineering</sub>
</p>

<p align="center">
  <a href="https://github.com/Sanjeev-Karthick?tab=repositories&amp;type=public">All public repositories ↗</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sanjeev-karthick/">Connect on LinkedIn ↗</a>
</p>
