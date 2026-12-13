# Perplexity: from answer engine to agent business

*How an AI search startup found its turning points, took its hits, and kept growing where it counts. A product case study, as of 13 December 2026.*

**Author:** Vinitkumar Prajapati · December 2026

## Files in this repository

- `Vinitkumar_Prajapati_Perplexity_AI_Case_Study.pdf`: the full case study as a designed PDF, with charts
- `Vinitkumar_Prajapati_Perplexity_Case_Study_Deck.pptx`: a magazine-style slide deck of the case study
- `README.md`: the case study in Markdown (this page)

How an AI search startup found its turning points, took its hits, and kept growing where it counts. A product case study, as of 13 December 2026.

## A note before you read

I use Perplexity most days, and one thing about it puzzled me. In late 2025 it looked like the startup most likely to take a bite out of Google. A year later its share of AI web traffic is smaller than it was then, yet its revenue has grown four to five times in 2026 and its CEO says it has passed a billion dollars a year in run-rate revenue. This case study is my attempt to explain how both can be true.

Every number about Perplexity here comes from a public source, with the date it refers to. Most of them are reported by the press or stated by the company, not audited, because Perplexity is private. Where I could not confirm something, I say so. The proposal at the end is my own idea and is marked as such.

## The short version

Perplexity started in December 2022 with a simple bet: people want answers, not ten blue links, and they will trust an AI answer if it shows its sources. That bet carried it to about 30 million monthly users and 780 million queries a month by mid-2025, and to a $20 billion valuation by September 2025.

Then the consumer race got harder. Google put AI answers into its own results, ChatGPT added search, and Perplexity's share of AI web traffic fell from 2.5% in October 2025 to 0.8% in October 2026, according to Similarweb. At the same time Perplexity made three moves that changed the business: it walked away from advertising, it launched an agent product called Computer with usage-based pricing, and it put its assistant inside phones and a browser. Revenue followed. Annualised revenue went from under $250 million at the start of 2026 to a reported $1 billion run rate in November 2026.

So the framing that Perplexity is "still in the game and quietly growing" holds for the business. It does not hold for consumer reach, which has shrunk. The rest of this study shows how that split happened.

## Where it started

Perplexity was founded in August 2022 by Aravind Srinivas, Denis Yarats, Johnny Ho and Andy Konwinski. Its first product, launched on 7 December 2022, a week after ChatGPT, was a search box that returned a written answer with numbered citations.

The problem it went after was real on both sides. Classic search gave you links and left the reading to you. Early chatbots gave you fluent answers with no way to check them, and they made things up. Perplexity combined the two: it ran a live web search, fed the top results to a language model, and asked the model to write an answer that pointed back to those pages. The technique is called retrieval-augmented generation. Perplexity did not invent it, but it was one of the first teams to turn it into a consumer product people used every day.

## Five AI turning points

### 1. Answers with citations (December 2022 to 2024)

The citations were the product. They gave users a reason to trust the answer and a way to check it, and they made Perplexity feel more like a research tool than a toy. A paid Pro plan at $20 a month let users pick stronger models from OpenAI and Anthropic and run deeper searches.

Perplexity reported two million unique visitors in February 2023. By April 2025 it had nearly 30 million monthly users, and in May 2025 it handled 780 million queries. By June it was answering about 30 million a day. Investors followed: the valuation went from $520 million in January 2024 to $9 billion in December 2024.

### 2. Owning more of the model stack (2025 to 2026)

An answer engine that rents every model from OpenAI or Anthropic pays their prices on every query. In February 2025 Perplexity launched Sonar, its own search model, and by late 2026 its quick answers ran on its own models post-trained on open-weight models from DeepSeek and GLM. Srinivas said in November 2026 that this saves about $100 million a year. He also put gross margin at about 56%, and said Anthropic's Opus still handles roughly 60 to 70% of the tokens in its agent product.

This matters because it shows the business choice behind the technology. Cheap, fast answers on in-house models protect the margin on the free and Pro tiers. Expensive frontier models are saved for the agent work customers pay more for.

### 3. Distribution through other people's products (2025 to 2026)

A startup cannot outspend Google on marketing, so Perplexity went where users already were. The biggest test was India. In July 2025 Airtel offered its more than 360 million customers a free year of Perplexity Pro. In February 2026 Samsung built Perplexity into the Galaxy S26 with its own wake word, "Hey Plex", and hooks into Samsung Notes, Calendar and Gallery.

The Airtel deal shows both the power and the limit of this approach.

| India metric (Sensor Tower and Appfigures, via TechCrunch) | Figure | Period |
|---|---|---|
| Average monthly users before the offer | about 2.6 million | first half of 2025 |
| Monthly users | 8.9 million | July 2025 |
| Monthly users at peak | about 22 million | October 2025 |
| Monthly users after the offer closed | nearly 14 million | July 2026 |
| App downloads while the offer was open | about 56 million | July 2025 to January 2026 |
| Net mobile revenue in India | $34,000 a month, rising to $156,000 a month | January 2025 and July 2026 |

India kept five times the users it had before the deal, and paid revenue there more than quadrupled. But $156,000 a month is under $2 million a year, a rounding error next to a billion-dollar run rate. The deal bought reach and brand in a huge market. It did not, on its own, build a paying business.

### 4. The browser as the next search box (July 2025 onward)

On 9 July 2025 Perplexity launched Comet, a Chromium-based browser with an assistant that can read the page you are on and act across tabs. It opened to everyone for free on 2 October 2025 and reached Android on 20 November 2025. A month after launch, Perplexity made an unsolicited $34.5 billion offer for Google Chrome while a US court weighed remedies in Google's search antitrust case. Google kept Chrome, but the offer made the point loudly: whoever owns the browser owns the default.

Comet also carried Perplexity's answer to the publisher problem. Comet Plus, at $5 a month or included in Pro and Max, passes 80% of its revenue to publishers, from a pool Perplexity set at $42.5 million.

### 5. From answers to agents (February 2026)

Two decisions in February 2026 turned Perplexity from a search company into something closer to an AI work tool.

First, it walked away from advertising. It had tested sponsored follow-up questions in 2024 and phased them out in 2025. In February 2026 executives told the Financial Times they would not bring ads back, because "a user needs to believe this is the best possible answer, to keep using the product and be willing to pay for it." That came weeks after OpenAI started showing ads in ChatGPT.

Second, on 25 February 2026 it launched Perplexity Computer, an agent that takes a goal, splits it into tasks and routes them across 19 models for research, coding, documents and data work, sometimes running for hours. It started on the $200-a-month Max plan with usage-based pricing: monthly credits plus optional spending caps.

The revenue response was immediate. Annualised revenue was about $305 million before the pricing change and passed $450 million in March 2026, according to the Financial Times. It passed $750 million by August and $1 billion by mid-November, Srinivas told Semafor, while headcount grew only 10 to 20%, and its sales team grew from five reps at the start of the year to 20 or 30.

This is the turning point I find most important. The consumer answer engine built the brand and the audience. The agent product, priced on usage, is what made the company a large business.

## The numbers in one place

| Annualised revenue | Figure | Date | Source |
|---|---|---|---|
| Run rate | more than $150 million | August 2025 | company, via TechCrunch |
| Run rate | less than $250 million | start of 2026 | The Information, via Reuters |
| Run rate | more than $450 million | March 2026 | Financial Times |
| Run rate | more than $750 million | August 2026 | The Information, via Reuters |
| Run rate | $1 billion | 16 November 2026 | Aravind Srinivas to Semafor |

| Valuation | Figure | Date | Source |
|---|---|---|---|
| Series B | $520 million | January 2024 | TechCrunch |
| | about $1 billion | April 2024 | Bloomberg |
| | $3 billion | August 2024 | share registry data (Forge) |
| | $9 billion | December 2024 | Bloomberg |
| | $14 billion | June 2025 | press reports and Forge |
| Last confirmed round | $20 billion | September 2025 | The Information, via Reuters |
| Talks led by Nvidia | above $30 billion | August 2026 | The Information, via Reuters |

Forge and Caplight list a Series F at a $30 billion valuation dated 2 November 2026. I could not find a company announcement or press report confirming that round closed, so I treat $20 billion as the last confirmed valuation and $30 billion as reported talks. Total funding raised is reported anywhere from $1.7 billion to much higher depending on whether that round is counted, so I leave it out.

| Usage | Figure | Date | Source |
|---|---|---|---|
| Monthly users | nearly 30 million | April 2025 | The Verge |
| Queries | 780 million a month | May 2025 | Srinivas, Bloomberg Tech Summit |
| Monthly users across search and agents | more than 100 million | April 2026 | Financial Times |
| Share of generative AI web traffic | 2.5% | October 2025 | Similarweb |
| Share of generative AI web traffic | 0.8% | October 2026 | Similarweb |
| Share of US AI app daily users | about 6%, then about 2% | October 2025, then March 2026 | Apptopia |

For scale against Google: Google said in March 2025 that it handles more than 5 trillion searches a year, about 417 billion a month. Perplexity's 780 million queries in May 2025 come to roughly 0.2% of that. The dates differ by two months, so treat this as an order of magnitude, not an exact share. Perplexity has not published a newer query count that I could find, and it has never shared a paid subscriber count or a Comet user count.

## The setbacks

### Publishers and the law

Perplexity's model depends on reading other people's work and summarising it, and publishers have pushed back hard. Forbes accused it of copying an investigation in June 2024, and Wired reported the same month that it ignored robots.txt, the file sites use to block crawlers. Cloudflare said in August 2025 that Perplexity used undeclared crawlers to get around blocks, which Perplexity called a publicity stunt.

| Case | Filed | Status as of December 2026 |
|---|---|---|
| Dow Jones and the New York Post | October 2024 | in discovery after the court denied Perplexity's jurisdiction motions in August 2025 |
| Yomiuri Shimbun, then Nikkei and Asahi (Japan) | August 2025 | no ruling reported |
| Reddit | October 2025 | no ruling reported |
| Amazon, over Comet shopping on Amazon accounts | November 2025 | preliminary injunction granted March 2026, reversed on appeal August 2026; some claims dismissed in a ruling reported 1 December 2026, others continue |
| New York Times | December 2025 | motion to dismiss parts of the complaint pending |
| Chicago Tribune | December 2025 | motion to dismiss pending |
| Consumer class action over Pro usage caps | November 2026 | filed, response awaited |

None of the copyright cases has reached a ruling on the merits, and no settlement has been made public. The Amazon case matters beyond Perplexity: the appeals court found that the users, not Perplexity, did the accessing through Comet, which is an early signal on how courts may treat AI agents that act for people.

### Accuracy

Citations make errors visible, which cuts both ways. A Columbia Journalism Review study in March 2025 found that eight AI search tools, taken together, answered more than 60% of its test questions about news articles incorrectly. Perplexity's free version did best of the group, but still got 37% wrong. For a product that now calls itself an accuracy business, that is the gap that matters most.

### Losing consumer share

The table above shows the hardest fact for Perplexity's original story. Its share of AI web traffic and app usage peaked around October 2025 and has fallen since, as Google rolled AI Overviews into 43% of searches and grew AI Mode to 279 million visits in May 2026 (Similarweb, via TechCrunch). Perplexity proved people wanted cited answers. Google then gave them cited answers inside the search box they already used.

### Costs and dependence

Running frontier models is expensive, and Perplexity still relies on Anthropic for most of its agent tokens. A 56% gross margin is healthy for an AI company but well below a typical software business. Its $750 million Azure deal in January 2026 shows how much compute it expects to need.

## Is it still in the game?

Yes, but in a different game from the one it started in.

As a Google challenger in consumer search, Perplexity has not broken through. It handles a fraction of a percent of Google's volume, and its share among AI tools is falling. As a business, it is growing fast, with revenue up four to five times in 2026, a lean team, and a stated plan to go public around 2028. The quiet growth I expected to find is real. It comes from people paying for agents to do work, not from more people searching.

## What I take from this as a product manager

The first lesson is that the AI was never the moat. Retrieval-augmented answers were copied by Google and OpenAI within two years. What lasted was the brand for trustworthy answers and the habit it built among people who do research for a living, and those were the users willing to pay when Perplexity launched Computer.

The second is that pricing is a product decision. After heavy users moved to usage-based credits, annualised revenue rose by about half within weeks. It also created a new risk, which shows up in the class action over Pro usage caps: when limits are unclear, trust takes the hit.

The third is that distribution deals buy reach, not retention. The Airtel deal grew India's monthly users five times over, but more than a third of the peak users had gone by mid-2026, and India's revenue is still tiny. A deal like that needs a conversion plan from day one.

The fourth is that saying no can be a strategy. Dropping ads cost Perplexity a revenue line, but it gave the company a clear story against ChatGPT and Google, and it fits the users who now pay the bills.

## My proposal: Proof mode

Everything in this section is my own idea. None of it is a Perplexity plan, and the targets are mine, set for discussion.

### The problem

Perplexity's remaining edge in consumer search is trust, and its weakest number is accuracy. A cited answer can still be wrong if the model writes a sentence its source does not support. Users rarely click through to check. Publishers, meanwhile, see their work summarised with little traffic in return.

### The idea

Proof mode checks every sentence in an answer against the passage it cites before the answer is shown. A small verifier model scores whether the passage supports the sentence. Supported sentences show their citation as usual. Weakly supported sentences are rewritten, or shown with a plain note that the source only partly backs them. Tapping any citation opens the exact quoted passage, highlighted, with a one-tap link to the publisher's page.

I would make it the default for Pro and Enterprise, and for any query in health, finance, law or news, and offer it as a toggle on the free tier.

### Why it fits now

Perplexity has told the market it is in the accuracy business. Proof mode turns that claim into something a user can see on every answer. It also gives publishers a measurable benefit, quoted and linked traffic, which helps in licensing talks and in court. And because the verifier is small and runs on in-house models, it does not depend on a frontier model provider.

### How I would measure it

| Metric | Target after two quarters | Why it matters |
|---|---|---|
| Sentences fully supported by their cited source, on a fixed test set of 2,000 questions | 95% or higher | the core quality measure |
| Answers with at least one unsupported claim | cut by half from the measured baseline | what users actually notice |
| Citation click-through rate | up 25% | traffic to publishers |
| 90-day retention of new Pro subscribers | up 5 percentage points | whether trust turns into revenue |
| Added time before the answer appears | under 400 milliseconds at the median | guardrail on speed |
| Added cost per answer | under 8% | guardrail on margin |

### Risks

The verifier can be wrong too, so it needs its own test set and human review of a sample each week. Flagging weak sentences may make answers look less confident, which could lower satisfaction on the free tier, so that tier gets it as a toggle first. Showing exact quotes needs care under copyright law, so quote length should stay short and follow each publisher's terms.

### Rollout

I would start with an offline test on the 2,000-question set to set the baseline, then run a 5% test with Pro users on news and health questions, then extend to all Pro and Enterprise users once the speed and cost guardrails hold, and only then offer it on the free tier.

## Sources

Financial Times, reported by Proactive Investors on Yahoo Finance, 8 April 2026, and by MacRumors, 18 February 2026. The Information, reported by Reuters and TechStartups, 24 August 2026. Dealroom summary of Aravind Srinivas's interview with Semafor, 17 November 2026. TechCrunch: launch, 9 December 2022; Comet free, 2 October 2025; Airtel results, 18 August 2026; Google AI search data, 27 July 2026. Axios on Comet Plus, 26 August 2025. Business Today on Perplexity Computer, 26 February 2026. 9to5Google on the Galaxy S26, 22 February 2026. Benzinga on the Amazon ruling, 1 December 2026. Lawfold lawsuit tracker, updated 2 December 2026. Columbia Journalism Review, Tow Center study, 6 March 2025. Search Engine Land on Google's 5 trillion searches, March 2025. Similarweb and Apptopia figures as compiled by Rhinorank, updated 6 December 2026. Forge Global and Caplight share registry data, read 13 December 2026. Wikipedia entry on Perplexity AI, for the founding date and early funding history.
