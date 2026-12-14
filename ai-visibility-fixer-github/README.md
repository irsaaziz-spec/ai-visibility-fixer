# AI Search Visibility Fixer

**Every week it asks AI assistants the questions your customers ask, shows whether your brand gets recommended, explains why competitors get picked instead, and emails you the fixes ready to publish.**

Built with n8n, Google Gemini, Groq, Tavily and Google Workspace, using only free tiers. Tested end to end on n8n 2.50. Shown here for a Pakistani clothing brand: a bridal, wedding and festive wear label with a store in the Islamabad and Rawalpindi area that delivers worldwide to Pakistanis in the USA, UK and Europe. It works for any brand that customers find by asking "who's the best…?"

![Workflow](screenshots/workflow.png)

---

## The problem

Brides no longer only scroll Instagram or Google. More and more of them ask ChatGPT, Gemini or Perplexity:

> *"Who are the best bridal wear designers in Pakistan?"*
> *"Who are the best wedding designers in Islamabad?"*
> *"Where can I buy a Pakistani bridal dress online in the UK?"*

The AI answers with a short list of 5 or 6 names. **If your brand isn't on that list, you don't exist for that customer.** Unlike Google rankings, there is no dashboard that tells you this, so most brands have no idea they are invisible.

- Brands don't know which questions they show up for, or which competitors AI recommends instead.
- They don't know *why*. AI favours brands that are mentioned on trusted websites, have clear FAQ content, structured data and lots of reviews.
- One-off "AI audits" go stale in a week, because AI answers change all the time.

## The solution

This automation runs on its own every Monday:

1. **Asks 3 AI engines 19 real shopper questions**, covering everything brides and their families search for, not just "best designer":
   - **Specific outfits and events:** bridal lehenga, gharara and sharara, walima maxi, pastel nikkah dress, mehndi and mayun outfits
   - **Budget and price:** "which designers are good value under 5 lakh?"
   - **Custom and made-to-order**, including for brides living abroad
   - **Where to buy and delivery abroad:** UK, USA and Europe
   - **Festive, Eid, luxury pret and wedding-guest outfits**
   - **Reviews and trust**, and **latest bridal trends**
   - spread over 3 markets: Islamabad & Rawalpindi, all of Pakistan, and overseas

   Plus one direct question, "What do you know about [brand]?", to see what AI says about the brand and what it gets wrong.
2. **Checks every answer** to see whether the brand was named, and at which position in the list. It also checks whether the brand's own website shows up in the live web results.
3. **Finds the competitors** AI recommends instead, and how often each one appears.
4. **Explains why they win**, based on what the answers and the web sources AI read actually show.
5. **Writes the fixes**, ready to publish:
   - an FAQ for the website, written so AI can quote it
   - schema markup (JSON-LD) to paste into the website
   - review-request messages for happy brides, in English and Roman Urdu, for WhatsApp and email
   - the websites AI is reading, where the brand should get listed or featured
   - a local plan to get named for "best wedding designers in Islamabad" (Google Business Profile, reviews, a city page)
   - an overseas plan for Pakistani shoppers in the USA, UK and Europe
   - content ideas and the 3 most important actions for the week
6. **Tracks the score over time** in Google Sheets and emails a clear weekly report with the change since last week.

### Business value

| Before | After |
| --- | --- |
| No idea whether AI assistants recommend the brand | A visibility score every week, per AI engine and per market (Islamabad & Rawalpindi, Pakistan, overseas) and per topic (outfits, price, custom orders, delivery, festive…) |
| Competitors win AI recommendations without anyone noticing | A ranked list of who AI recommends instead, and why |
| "Do some SEO" with no clear next step | Ready-to-publish FAQ, schema markup and review messages |
| One-off audit that goes stale | Automatic weekly check with a week-over-week trend |

**Who it's for:** fashion and bridal labels, boutiques, salons, restaurants, clinics, schools, real estate agencies, and any brand whose customers ask AI "who's the best…?" before they buy.

---

## How it works

```mermaid
flowchart LR
    A[Every Monday<br/>10 AM] --> B[Brand settings<br/>+ 20 shopper questions]
    B --> C[Ask Gemini]
    C --> D[Ask GPT-OSS<br/>via Groq]
    D --> E[Search the web<br/>Tavily]
    E --> F[Gemini answers from<br/>web results, like Perplexity]
    F --> G[Check every answer:<br/>brand named? rank?]
    G --> H[Gemini: competitors,<br/>why they win, fixes]
    H --> I[Compare with<br/>last week]
    I --> J[Google Sheets:<br/>answer log]
    I --> K[Google Sheets:<br/>weekly score]
    I --> L[Gmail: HTML report<br/>with fixes]
```

### The AI engines, and what they stand in for

ChatGPT and Perplexity don't offer free APIs, so this build uses free engines that behave the same way:

| Engine in this build | What it represents | Cost |
| --- | --- | --- |
| **Google Gemini** (Flash-Lite) | Gemini, and AI assistants answering from what they learned in training | Free tier |
| **GPT-OSS 120B via Groq** | ChatGPT. It is OpenAI's own free, open model, the closest free stand-in for ChatGPT, and gives a second opinion from a different model family | Free tier |
| **Web AI Search** (Tavily web search + Gemini) | Perplexity, ChatGPT search and Google AI Overviews, which search the live web and then answer | Free tier (1,000 searches a month) |

For a client with a budget, the same slots can be swapped for the paid OpenAI, Perplexity or Gemini-with-Google-Search APIs, without changing the rest of the workflow.

## Can a brand show up for "best wedding designers in Islamabad"?

Yes, but nobody can pay or force their way in. AI assistants and Google build that list from what the web says about a business. Industry studies from 2026 point to the same few drivers:

- **Google Business Profile.** For local questions, Google's AI and Maps lean heavily on Business Profile data: the right categories, photos, products, posts and, above all, reviews. Google ranks local results on relevance, distance and prominence, and prominence includes reviews and links.
- **"Best of" articles and directories.** AI often repeats the brands named in list articles ("Top 10 bridal designers in Islamabad") and on wedding and fashion directories.
- **The brand's own website.** Clear pages that answer the question, such as a "Bridal designer in Islamabad" page and an FAQ, plus schema markup with the address, are among the most-cited sources.
- **Reviews that use the right words.** Reviews that mention "bridal", "walima" and "Islamabad" match the question.

This workflow measures where the brand stands on those questions every week, and writes the actions for each driver: the Business Profile checklist, the review messages, the city page and FAQ, the schema markup and the sites to get listed on. Someone still has to publish them. Answers from web-connected AI (like Perplexity, ChatGPT search or Google AI Overviews) can change within weeks. Answers from an AI's built-in memory change slowly, only when the model is retrained.

## Features

- **Visibility score** overall, per engine, per market and per topic (so you can see, for example, that the brand shows up for bridal but never for Eid or delivery abroad), plus the rank position whenever the brand is named
- **Brand check**: what AI says when asked about the brand by name, and what it gets wrong or doesn't know
- **Website check**: how often the brand's own website appears in the live web results AI reads
- **Competitor leaderboard**: who AI recommends, and in how many answers
- **"Why they win" analysis** based on the actual answers and the web pages AI cited
- **Ready-to-use fixes**: FAQ, JSON-LD schema, WhatsApp and email review requests (English and Roman Urdu), listing targets, content ideas
- **No made-up facts**: the AI only uses the true brand facts you enter, and leaves `[placeholders]` for anything missing
- **Week-over-week trend** saved in Google Sheets
- **Stays inside free limits**: requests are spaced out automatically
- **Backup model**: if Gemini's analysis model is busy, it waits a minute and finishes the analysis with the backup model
- **Quick test mode**: one switch runs just 3 questions to check the setup
- **Fail-safe**: if one engine is down or not set up, the run continues with the others, and the report still goes out if the analysis step fails
- **One settings node** to switch to a new brand: name, city, facts, email, sheet, models

## Tech stack

| Part | Tool |
| --- | --- |
| Automation platform | [n8n](https://n8n.io) (self-hosted with Docker) |
| AI engine 1 + analysis | Google Gemini API (free tier) |
| AI engine 2 | [Groq](https://console.groq.com) running OpenAI GPT-OSS 120B (free tier) |
| Live web search | [Tavily](https://tavily.com) (free plan, 1,000 searches a month) |
| Score history and answer log | Google Sheets API |
| Weekly report | Gmail API |
| Schedule | n8n Schedule Trigger (Mondays, 10 AM Pakistan time) |

## Real result: the baseline

The first live run, for a real Pakistani bridal and festive wear label, scored **0%**. Across 19 shopper questions and 3 AI engines, not one answer named the brand. AI recommended well-known national labels instead, even for "best wedding designers in Islamabad", where the store is.

This is the starting point the weekly report measures against. It's also the problem this tool exists to show: a real, established boutique can be invisible to AI shoppers without knowing it. The same report listed the fixes to start with, including the Google Business Profile, an FAQ and schema for the brand's website, review requests, and sites to get featured on. Each weekly run then tracks whether the score moves.

## Screenshots

| Baseline report (0%) | Fixes in the email |
| --- | --- |
| ![Report](screenshots/report-email.png) | ![Fixes](screenshots/fixes-email.png) |

| Answer log in Google Sheets | Weekly score trend |
| --- | --- |
| ![Log](screenshots/sheet-log.png) | ![Score](screenshots/sheet-score.png) |

**Demo video:** [Watch the 2-minute walkthrough](https://www.loom.com/share/YOUR-VIDEO-ID)

---

## Setup

Full beginner steps, with every click, are in **[SETUP.md](SETUP.md)**. In short:

1. Run n8n (Docker) and open http://localhost:5678.
2. Create a Google Sheet with two tabs, **`Visibility Log`** and **`Weekly Score`**, using the headers in [`sheet-template/`](sheet-template/).
3. Import [`workflow/ai-search-visibility-fixer.json`](workflow/ai-search-visibility-fixer.json).
4. Fill in the **Brand Settings** node.
5. Add 5 credentials: Gemini, Groq, Tavily, Google Sheets and Gmail. All are free.
6. Click **Execute workflow**, check the email and the sheet, then **Publish** so it runs every Monday.

---

## Customize it for your business

Change the **Brand Settings** node (brand name, city, real facts) and the list in **Shopper Questions** (for example "best biryani in Karachi" for a restaurant, or "best IELTS academy in Islamabad" for a school). I can set this up for your brand, with your own questions and competitors, within a few days.

## About me

I build AI automations that help businesses get found, respond faster and spend less time on admin.

- Email: irsaaz2016@gmail.comm
- LinkedIn: (https://www.linkedin.com/in/irsa-aziz-266923249/)

*AI answers change from week to week and between engines. This tool measures how often a brand is recommended across a fixed set of questions. It does not guarantee placement in any AI product.*
