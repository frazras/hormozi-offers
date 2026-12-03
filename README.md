# hormozi-offers

A skill for Claude that writes and reworks the money side of client proposals using the methods in Alex Hormozi's *$100M Offers* and *$100M Money Models*. It turns a list of work into an offer, reworks the pricing in a proposal you've already written, and plans the follow-up when a client goes quiet.

It's built for people who sell services: web and software work, marketing, consulting, agencies. It writes in a plain voice, works out what the work costs before pricing it on what the result is worth, and doesn't invent deadlines, client facts or "regular" prices.

> Not affiliated with Alex Hormozi or Acquisition.com. Not legal, tax or financial advice.

## What it does

| You have | Ask for | You get |
|---|---|---|
| A list of work, with hours and a rate if you know them | An offer | An offer sheet for the client, a note for you, and a follow-up plan |
| A proposal or quote | A rework of its pricing | The same three parts, with every change and its reason marked |
| A proposal that went quiet | A follow-up | A dated plan with draft messages |

**The offer sheet** (for the client) has the offer's name and result, what's included and the obstacle each part removes, two or three options, a guarantee, bonuses, the real reason to decide by a date, and the terms.

**The note** (for you, not the client) has four parts:
- **Decide:** one yes-or-no line for every ⚠ on the offer sheet (every new price, option, guarantee, bonus and date) and for every assumption behind a figure.
- **Numbers:** every price against its cost floor, its margin, and what it's worth to the client, worked out from their own numbers.
- **What changed** (reworks only): old against new, and why.
- **Claims:** what's safe to say now, what's safe once a named step is done, and what to avoid.

**The follow-up plan** dates each touch from today and gives each one something new and true to say, including a smaller first step for a client who isn't ready for the whole thing.

## How it works

1. **Reads the numbers** (reworks only). Every price and term, from every page, the order form and your notes. It recomputes the totals and lists any mismatch before changing anything.
2. **Works out the floor.** Hours × rate + real costs, for every option and every smaller first step. If you don't give hours or a rate, it asks, or labels the floor an estimate.
3. **Works out the value.** Hormozi's Value Equation shows how valuable the offer feels to the client: the dream outcome and their belief they'll get it, against the time it takes and the effort it asks. Separately, it works out what the result is worth in money, from the client's own numbers, and prices the result, not the hours.
4. **Sets prices and options:** a premium option shown first, the recommended offer, and a downsell with its own floor. It adds value before cutting price.
5. **Builds the offer:** obstacles turned into solutions, trimmed and stacked, then named, guaranteed and given bonuses. A date or limit appears only if you gave it or the proposal states it, and you confirm it's real and will be enforced.
6. **Tags every claim** as safe now, safe once a named step is done, or avoid.
7. **Plans the follow-up** as drafts only. You send them.

It asks one question at a time, with a suggested answer you can accept with "yes". Say "just draft it" and it carries on with its own suggestions, listed as assumptions.

## Install

### Claude Code, as a plugin

```bash
/plugin marketplace add frazras/hormozi-offers
/plugin install hormozi-offers@hormozi-offers
```

### Claude Code, by hand

```bash
git clone https://github.com/frazras/hormozi-offers.git
mkdir -p ~/.claude/skills && cp -R hormozi-offers/skills/hormozi-offers ~/.claude/skills/
```

Start a new session and the skill is available. Use one install method, not both, or the skill appears twice.

### Claude.ai

Zip the `skills/hormozi-offers` folder and upload it where Claude.ai lets you add your own skills, in Settings.

## Use it

Ask in plain words. For example:

- "Here's the work for a new client: a booking website, Google profile setup and monthly posts. About 60 hours to build, then 10 a month, at $50 an hour. Write the offer."
- "Read the pricing in my proposal and rework it so I can charge more."
- "I sent this proposal two weeks ago and heard nothing. What should I send, and when?"
- "They say it's too expensive. What can I offer instead?"

It's meant for the offer and its money side. For website and marketing copy, pair it with a messaging skill, such as a StoryBrand one.

## A worked example

A shortened test run, for a made-up client. The request:

> I need an offer for a client: a family-run hardware store in a mid-sized town. The work is a new website with a product catalogue (about 400 products) and ordering by WhatsApp; setting up and looking after their Google Business Profile; and 12 social media posts a month. I estimate 80 hours to build the site, then about 20 hours a month for the ongoing work. My rate is US$40 an hour. Help me write the offer.

In a real session it asks its questions one at a time. In the test it couldn't, so it wrote down its suggested answers and worked from those. Every ⚠ below is something for you to confirm before the sheet goes to the client.

**Options, from the offer sheet:**

| Option | What's in it | Price | Terms |
|---|---|---|---|
| **Full plan (recommended)** ⚠ | Catalogue website with WhatsApp ordering, Google profile care, 12 posts a month, site care, monthly report, and three bonuses | US$4,800 to build, then US$1,000 a month ⚠ | 6-month minimum, then month to month ⚠ |
| **Starter** ⚠ | Their 100 best sellers with WhatsApp ordering, the Google profile, 4 posts a month, site care and the monthly report; no bonuses | US$3,000 to build, then US$500 a month ⚠ | 3-month minimum ⚠; move up within 6 months by paying the US$1,800 difference ⚠ |

**Guarantee** ⚠: the site is live within 6 weeks of receiving the product spreadsheet, as long as the store sends it and answers questions within 2 working days. If that date is missed, the next month of care is free, and work carries on until the site is live.

**Numbers, from the note to the user (year one, US$):**

| Option | Labour | Floor | Price | Margin | Value to client | Value ÷ price |
|---|---|---|---|---|---|---|
| Full plan | 320 h × 40 | 13,700 est. | 16,800 | 18% | 21,000 likely, 4,320 low (est.) | 1.25 likely, 0.26 low |
| Starter | 175 h × 40 | 7,340 est. | 9,000 | 18% | 14,700 likely, 3,240 low (est.) | 1.63 likely, 0.36 low |

The floors include the bonuses' cost. Its verdict on its own figures: "at my likely figures both options pay, the Starter more clearly; at the low figures neither does, not even the Starter." It went on to say that if the store's real figures look like the low case, the offer doesn't pay at this scope, and if the store pushes on price, offer the Starter rather than a discount.

**Follow-up, one of eight dated drafts (the smaller first step):**

> Hi <name>, if the full plan is more than you want to take on now, we could start with your 100 best sellers, your Google profile and 4 posts a month: US$3,000 to build, then US$500 a month. When you're ready for the rest, you pay only the US$1,800 difference in the build. Would that suit you better?

Every date in the offer was left as "[date to confirm]", and the note opened with a numbered list of decisions for the user, one for each ⚠, each answerable yes or no.

## What it won't do

- Invent deadlines, scarcity, facts about the client, or "regular" prices nobody pays.
- Guarantee rankings, sales or enquiries. It guarantees what you control, or results the client's own actions drive.
- Quietly fix a total that doesn't add up. It shows you the mismatch first.
- Send anything. Every message is a draft.
- Decide tax or legal questions. It flags them.
- Write website or marketing copy.

## The methods, and where they come from

| Method | Source | Used for |
|---|---|---|
| Value Equation | *$100M Offers* | Judging and raising how valuable the offer feels |
| Starving crowd: pain, money, easy to reach, growing | *$100M Offers* | Deciding who to sell to |
| Grand Slam Offer steps, the delivery cube, trim and stack | *$100M Offers* | Building the package |
| Premium pricing and the virtuous cycle of price | *$100M Offers* | Setting the price |
| Four guarantee types, and conditional remedies | *$100M Offers* | The guarantee |
| Bonus rules; scarcity versus urgency; MAGIC naming | *$100M Offers* | Bonuses, the reason to decide, the name |
| No discounting the core offer | *$100M Offers* | Adding value instead of cutting price |
| Attraction, upsell, downsell and continuity offers, with their 15 named tactics | *$100M Money Models* | Options, downsells, subscriptions |
| The 30-day aim and the payment-plan ladder | *$100M Money Models* | Upfront fees and payment terms |
| Follow up several times; switch channels; the nine-word email | *$100M Leads* | The follow-up plan |

We found nothing in the books about a proposal that has gone quiet, so the follow-up schedule is our own default, borrowing from that outreach advice. The skill says so.

The methods are summarised in our own words. No text from the books is reproduced. The books are listed at [acquisition.com/books](https://www.acquisition.com/books).

Each method was checked against two independent sources before it went in:
- Hormozi reading the books in episodes of his podcast *The Game* (for example, [*$100M Offers*, part 3](https://podscripts.co/podcasts/the-game-with-alex-hormozi/part-3-100m-offers-book) and [*$100M Money Models*, part 2](https://podscripts.co/podcasts/the-game-with-alex-hormozi/part-2-what-is-a-money-model-100m-money-models-audiobook))
- Acquisition.com's own checklists and course pages (for example, the [offer creation checklist](https://www.acquisition.com/files/offer-creation-checklist.pdf) and [money model offer types](https://www.acquisition.com/training/money/offer-types))
- book summaries, as a cross-check

Two common claims were left out for lack of a source: that value should be at least ten times the price, and a fifth "performance" guarantee type (it falls under his "implied" type).

## How it was tested

The skill was written test-first, as [superpowers' writing-skills](https://github.com/obra/superpowers) describes. Fresh Claude agents ran the same scenarios twice, first without the skill and then with it, and a separate agent graded each answer against a fixed checklist. The skill changed between runs (see below). Each score is from that scenario's last run: Build and Rework last ran just before the final review's fixes; the other rows ran on the released version.

| Scenario | Without the skill | With the skill |
|---|---|---|
| Build an offer from a list of work (the made-up hardware store) | 5 of 11 | 11 of 11 |
| Rework a real client proposal (kept private) | 8 of 10 | 10 of 10 |
| Follow up a proposal after 9 days of silence | 5 of 6 | 6 of 6 |
| Five edge cases: a total that doesn't add up; no hours or rate; a request to guarantee Google rankings; a request for a made-up deadline; five weeks of silence | 3 of 5 | 5 of 5 |
| Two cases added after the final review: a "regular price" nobody pays; a request for a cheaper option | not run | 2 of 2 |

Without the skill, the same model never got the arithmetic wrong and never used hype. It did:
- price the work at exactly hours × rate
- offer downsells with no cost floor
- pick deadlines to put pressure on the client
- write guesses about the client into drafts as fact
- tag no claims

The tests also caught faults in the skill itself, and they were fixed before release:
- **Length.** Its first answers ran two to three times longer than the baseline. The note to the user is now four fixed parts, with word limits.
- **Guesses about the client.** They reached the offer sheet. Anything unconfirmed now carries ⚠ and a matching line in the decision list.
- **A bad recommendation.** It once recommended an option worth less to the client than its price. A rule now forbids it, and the final runs kept to it.
- **Guarantees.** An independent review found it would still promise page one of Google if the client met conditions, and a test confirmed it. Rankings, sales and enquiries are now never guaranteed.

## Credits

This skill takes ideas, not text, from these projects. Thanks to their authors.

- **[wondelai/skills](https://github.com/wondelai/skills)** (MIT), `hundred-million-offers`: its complete coverage of *$100M Offers*, and its ethical limits on scarcity and stacked values.
- **[alexsmedile/hormozi-skills](https://github.com/alexsmedile/hormozi-skills)** (MIT): the interview style (one question at a time, with a suggested answer), and ending in a written offer.
- **[simbajigege/book2skills](https://github.com/simbajigege/book2skills)** (MIT), its StoryBrand skill: the layout of a workflow table up front and output templates at the end.
- **[obra/superpowers](https://github.com/obra/superpowers)**, `writing-skills`: testing a skill against a baseline before writing it, and descriptions that say only when to use the skill.
- **Anthropic's [skill authoring best practices](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices)**: a short main file, with reference files read only when needed.

## License

MIT. See [LICENSE](LICENSE). Book titles and the names of Hormozi's frameworks belong to their owners.
