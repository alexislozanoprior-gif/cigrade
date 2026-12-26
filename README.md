<img src="images/logo.png" width="72" alt="CIgrade logo">

# CIgrade

**A security score API that fails the build when a public site scores too low.**

[Live demo](https://cigrade-demo.onrender.com) | [API docs](https://cigrade-demo.onrender.com/docs.html) | [Video](https://youtu.be/1wsPnDjlzw0) | [For sale: $1,300](https://indiemaker.com/listings/security-scoring-api-devops)

![CIgrade scoring example.com 46 out of 100 and failing the build](images/cigrade-1-landing.png)

A deploy can remove a security header while every functional test still passes. CIgrade checks the public URL after the deploy and returns a score from 0 to 100, a grade and a fix for every finding.

> This is a product showcase. The source code is private and is transferred to the buyer.

## Try the API

No email needed. The demo runs on free hosting, so the first request can take about a minute.

```sh
# 1. Get a temporary key
curl -X POST https://cigrade-demo.onrender.com/v1/accounts

# 2. Scan a public site
curl https://cigrade-demo.onrender.com/v1/scan \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com"}'
```

The key stops working when the demo restarts.

## What it does

- Checks headers, cookies, CORS, TLS, front-end libraries with known CVEs, outdated software and domain warning signs
- Includes a GitHub Action with a minimum score, a severity threshold and a job summary
- Runs background jobs and sends signed webhooks with retries
- Handles API keys, monthly quotas, rate limits and Stripe subscriptions
- Refuses to scan private networks, and repeats that check on every redirect

## For buyers

| | |
|---|---|
| Stage | Pre-revenue, no users yet |
| Plans in code | Free, $49 and $199 a month |
| Stack | Node 24, SQLite, no npm dependencies |
| Tests | 47 automated tests |
| Included | Source code, tests, documentation, Docker file, GitHub Action, command-line tool, demo and design |
| Not included | Domain name, users or revenue |

Stripe and email have never run against live accounts, and the Action has not yet run on GitHub. The scanning engine is shared with [Portillo](https://portillo-demo.onrender.com) and [HeaderLens](https://headerlens-8xl6.onrender.com), so a buyer of CIgrade alone receives a non-exclusive right to that engine.

**Questions or offers:** use the [listing on IndieMaker](https://indiemaker.com/listings/security-scoring-api-devops).

---

All rights reserved. The images and text in this repository are not open source.
