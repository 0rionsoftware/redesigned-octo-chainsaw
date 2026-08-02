# AI Mobile SaaS — Business Plan

**Status:** working draft, v2
**Business name:** TBD
**Platforms:** iOS + Android
**Model:** Freemium trial → monthly / annual subscription

---

## 1. Executive summary

An AI-powered mobile assistant that solves **one** recurring problem in under 60 seconds.

The strategic bet is not "AI on mobile" — that market is already served by ChatGPT, Gemini, and the OS assistants. The bet is that for a **specific recurring job**, a purpose-built app with the right inputs (camera, voice), the right memory, and zero prompt-writing beats a general chatbot badly enough that people will pay monthly for it.

Two conclusions from the financial modelling in §6 shape everything else:

1. **Paid user acquisition is not viable at consumer subscription prices.** The maximum affordable cost-per-install is roughly £0.20; real paid install costs are £1.50–£6. Growth has to be organic and content-led, or the business model has to change.
2. **The gross margin is good and the margin lever is model routing, not price.** At sensible model selection, inference is 20–25% of net revenue. At careless model selection it is 40%+.

---

## 2. The decision that blocks everything else

**Pick one niche before writing any code.** Ten candidate ideas is not a plan — it is ten plans, and the tech stack, marketing, pricing, and compliance load all differ by niche.

The scoring below uses six criteria that actually predict subscription viability:

- **Recurrence** — how often the job genuinely recurs. Determines retention ceiling.
- **Willingness to pay** — is there existing evidence of people paying for this?
- **Camera/voice fit** — do the mobile-native inputs create a real advantage over a chatbot?
- **Incumbent risk** — can Apple, Google, or an entrenched app bundle this away?
- **Compliance load** — regulatory or platform-review burden.
- **Content fit** — can the value be demonstrated in a 30-second video?

| Niche | Recurrence | WTP | Camera/voice | Incumbent risk | Compliance | Verdict |
|---|---|---|---|---|---|---|
| Gym & nutrition coaching | Daily | **Proven £8–15/mo** | **Excellent** (photo food logging) | High (crowded) | Health-claim wording | **Best fit** |
| Meeting summaries | Weekday-daily | **High £15–30/mo** | Voice only | High (Otter, Granola, Fathom) | Recording-consent law | Strong WTP, weak mobile fit |
| Resume improvement | **One-and-done** | High per-use | Low | Medium | Low | Transactional — sell one-off, not a sub |
| Budgeting | Weekly | Moderate | Good (receipts) | High (banking apps) | **Heavy** (Open Banking, FCA) | Not for v1 |
| Study assistance | Termly bursts | Low (students) | Good (photo of problem) | High (Photomath, Gauth) | Minors + academic integrity | Risky |
| Language practice | Daily | Low–moderate | Voice | **Very high** (Duolingo) | Low | Avoid |
| Travel planning | 2–4×/year | Low per trip | Low | Very high (Google) | Low | Poor subscription fit |
| Email drafting | Daily | Moderate | None | **Very high** (bundled into Gmail/Outlook) | OAuth scope review | Avoid |
| Habit tracking | Daily | **Low** (free alternatives) | Low | High | Low | Avoid |
| Photo organisation | Passive | Low | N/A | **Very high** (Apple/Google, free) | Heavy privacy | Avoid |

### Recommendation

**AI nutrition and training coach with photo-based food logging, targeted at a specific population rather than "everyone."**

Reasoning: it is the only candidate that scores well on recurrence, proven willingness to pay, *and* camera-native advantage simultaneously. The photo-of-your-plate interaction is a genuine 60-second job that a text chatbot cannot do well, and it recurs 2–3× daily, which is the retention profile subscriptions need.

The obvious objection is that this category is crowded. That is correct, and it is why the wedge must be a **named population with a specific constraint**, not general calorie counting — for example people on GLP-1 medication managing protein intake, endurance athletes in a training block, or people managing IBS/FODMAP triggers. A narrow population makes the marketing content specific, the retention higher, and the price defensible.

**Runner-up:** the job-search/resume wedge, restructured as a one-off purchase (£19–29) plus an optional short subscription for active searches. It has real willingness to pay but the underlying need ends when the user gets a job — forcing it into a monthly subscription fights the customer's actual behaviour.

**Everything below is written to be niche-agnostic and applies whichever you pick.** Where the choice changes a number, it is flagged.

---

## 3. Target customer

| | |
|---|---|
| Age | 18–45 |
| Trigger | A recurring task where they currently improvise, use a spreadsheet, or ask a chatbot and get generic answers |
| Usage | Opens the app 3+ times/week for one focused task |
| Payment context | Already pays for at least 1–2 consumer app subscriptions |

The buyer is someone who has already demonstrated they will pay for an app. First-time subscribers are the hardest cohort to convert and the fastest to churn.

---

## 4. Product

### 4.1 What ships in v1

The v1 scope should be brutally small. Everything below is what the "aha" moment needs and nothing else:

- The single core loop (input → AI result → saved) for the chosen job
- Camera input if the niche uses it, voice input if it does
- Saved history
- A paywall

### 4.2 What is explicitly deferred

The original feature list included cloud sync, cross-device continuity, workflow automation, personalised memory, push reminders, and smart behavioural suggestions. **None of these are why anyone subscribes**, and each is weeks of work. Build them only after paying users exist and ask for them.

The one exception: **push notifications for the recurring trigger** are worth building early in a daily-use niche, because they materially drive D7/D30 retention. In an episodic niche they are noise.

### 4.3 Premium tier design

The draft plan lists "faster responses" as a premium benefit. **Cut it.** Deliberately slowing free users is user-hostile, generates one-star reviews, and is hard to justify publicly. Better axes to differentiate on:

| Free | Premium |
|---|---|
| N interactions/day | Unlimited (with a fair-use ceiling — see §7.3) |
| Fast, cheaper model | Frontier model on hard requests |
| Last 7 days of history | Full history + export |
| No personalisation | Persistent preferences and memory |

**Drop ads.** For an app with a few thousand DAU, ad revenue is a few pounds a month, and ads actively degrade the "aha" moment that drives subscription. Every impression you show costs you conversion.

---

## 5. Technology

### 5.1 Stack

| Layer | Choice | Note |
|---|---|---|
| Frontend | **React Native + Expo** | Recommended over Flutter for time-to-market: managed camera, push, and IAP modules; larger hiring pool. Flutter is a defensible alternative if you want tighter rendering control. Pick one and stop revisiting it. |
| Backend | Supabase (Postgres + Edge Functions) | Good fit. Edge Functions are where AI calls happen. |
| Auth | Apple, Google, email | Apple Sign-In is **mandatory** if you offer any other third-party sign-in. |
| Payments | **RevenueCat** over StoreKit / Play Billing | Missing from the original plan and effectively non-negotiable — see below. |
| AI | Multi-provider with a routing layer | See §5.3. |
| Analytics | PostHog or Amplitude + RevenueCat events | Must join product events to revenue events. |

### 5.2 Three things the original stack plan gets wrong

**1. Never call model APIs from the client.** API keys in a mobile binary are trivially extractable — a decompiled IPA/APK will surrender them in minutes, and you will discover this via a five-figure invoice. All model calls go through a Supabase Edge Function that authenticates the user, checks their quota, and holds the key server-side.

**2. Do not hand-roll receipt validation.** Apple and Google receipt validation, subscription state, grace periods, billing retry, refunds, upgrades, and cross-platform entitlement are a genuinely nasty problem. RevenueCat solves it and is free below roughly $2.5k monthly tracked revenue, then ~1%. Building this yourself costs weeks and will produce subtle entitlement bugs that let users keep premium after cancelling.

**3. "OpenAI, Anthropic, Gemini depending on the task" needs to be an actual abstraction.** Define one internal interface for model calls and route behind it. This gives you provider failover, cost routing, and protection against a single provider's pricing or deprecation decisions.

### 5.3 Model routing — the margin lever

Cost per interaction, assuming ~1,500 input tokens (system prompt + user memory + short history) and ~500 output tokens, at current published rates:

| Model class | Per interaction | 200 interactions/mo | In GBP |
|---|---|---|---|
| Small/fast (e.g. Claude Haiku 4.5, $1/$5 per M tokens) | $0.0040 | $0.80 | ~£0.64 |
| Mid (e.g. Claude Sonnet 5, $3/$15) | $0.0120 | $2.40 | ~£1.92 |
| Frontier (e.g. Claude Opus 5, $5/$25) | $0.0200 | $4.00 | ~£3.20 |

Against net revenue of £8.49/subscriber/month (§6.1), running everything on a frontier model burns 38% of net revenue on inference. Running a routed mix burns 15–20%. **That difference is the business.**

Three practical levers:

- **Route by difficulty.** Default to the cheap model; escalate only when the task warrants it. In most single-job apps, 70–80% of requests are routine.
- **Cache the system prompt.** Cached input tokens bill at roughly 10% of normal input rates. With a large stable system prompt and per-user memory prefix, this cuts input cost substantially. Keep the cacheable prefix byte-stable — no timestamps or per-request IDs inside it.
- **Budget images explicitly.** A single image can add 1,600–4,800 tokens. In a photo-centric niche this may exceed your text cost — model it separately, and downsample client-side unless full resolution genuinely improves accuracy.

Voice transcription pricing varies by provider and is usually the smallest line item, but get a real quote before assuming so.

### 5.4 Compliance checklist

Verify each against the current guidelines at submission time — these change.

- **In-app account deletion** is required by Apple. Not just "email us to delete."
- **Content moderation and a report mechanism** for AI-generated output. Thin AI wrappers get rejected under the minimum-functionality guideline; unmoderated generative output gets rejected under the objectionable-content guidelines.
- **Age rating** — declare AI chat capability accurately. Getting this wrong causes removal, not just rejection.
- **Payments must go through IAP** for digital subscriptions. No Stripe link-outs for the core subscription.
- **UK/EU GDPR** — privacy policy, lawful basis, data deletion, subject access. Confirm your model provider's data retention and training policy in writing (major providers do not train on API data by default, but confirm it).
- **Privacy nutrition labels** and ATT prompt if you use any attribution SDK.
- **Health-adjacent niches**: avoid diagnostic or treatment claims entirely. "Track and understand" not "treat" or "diagnose."

---

## 6. Financial model

### 6.1 What £11.99/month is actually worth

The original plan treats a £12 subscription as £12 of revenue. It is not. Two deductions apply before any money reaches you:

| Step | Monthly @ £11.99 | Annual @ £79.99 |
|---|---|---|
| Headline price (VAT-inclusive) | £11.99 | £79.99 |
| Less UK VAT @ 20% | £9.99 | £66.66 |
| Less store commission @ 15% | **£8.49** | **£56.66** (£4.72/mo equivalent) |
| *Sensitivity: at 30% commission* | *£6.99* | *£46.66* |

**Net revenue is 71% of the headline price.** A plan built on gross figures overstates revenue by 41%.

Two notes on the 15% assumption: Google Play applies 15% to the first $1M of annual earnings automatically. Apple's Small Business Program also gives 15% below $1M in proceeds, **but you must enrol — it is not automatic.** Do this before launch.

### 6.2 Rebuilding the worked example

The original assumptions were 20,000 downloads → 30% MAU → 5% conversion → £12 = £3,600 MRR.

The **aggregate** is more defensible than it looks: 30% × 5% = 1.5% of installs paying, which is a reasonable base case for a good freemium consumer app. The problems are in the intermediates:

- **30% MAU as a share of cumulative installs is optimistic by roughly 2–3×.** Consumer apps typically retain 8–15% of cumulative installs as monthly actives, declining as the install base ages.
- **£12 per subscriber is the gross figure**, worth £8.49 net.

So the *conversion* assumption survives and the *revenue per subscriber* assumption does not. Reframing on paid-per-install, which is the cleaner metric:

| Scenario | Install→paid | Subs @ 20k installs | Net revenue/mo | AI COGS | Contribution/mo¹ |
|---|---|---|---|---|---|
| Conservative | 1.0% | 200 | £1,698 | £420 | **£1,128** |
| Base | 1.5% | 300 | £2,547 | £630 | **£1,767** |
| Optimistic | 3.0% | 600 | £5,094 | £1,260 | **£3,684** |

¹ After ~£150/mo fixed costs (Supabase, RevenueCat, analytics, Apple $99/yr, Google $25 one-off, domain, email). Excludes marketing spend and your own time.

**The base case is £1,767/month of contribution, not £3,600 of revenue.** Still a real business — but roughly half the headline, and it takes 20,000 downloads to get there.

### 6.3 Gross margin

At base case: £8.49 net − £2.10 AI COGS = £6.39, a **75% gross margin**. That is healthy and is the reason this model works at all. It falls to ~62% if you route everything to a frontier model, and rises to ~88% with aggressive small-model routing.

### 6.4 LTV, churn, and the acquisition problem

Consumer subscription churn is high. Typical shape: ~55–65% of monthly subscribers renew at month 1, then ~85–90% per month after. That gives an effective average lifetime of about 5 months for monthly plans. Annual plans renew at roughly 40–50%, giving ~1.7 years.

| | Net/period | COGS | Effective lifetime | LTV |
|---|---|---|---|---|
| Monthly | £8.49/mo | £2.10/mo | 5 months | **£32** |
| Annual | £56.66/yr | £25/yr | 1.67 years | **£53** |
| Blended @ 40% annual mix | | | | **~£40** |

**This is where paid acquisition dies.** At a standard 3:1 LTV:CAC target, the maximum you can pay per *paying customer* is about £13. At 1.5% install→paid, that is a maximum **cost per install of £0.20**. Real paid install costs for consumer apps on iOS and Android run £1.50–£6.

Paid UA is therefore **8–30× too expensive at this price point.** This is not a tuning problem; it is structural. Three ways out, in order of realism:

1. **Grow organically.** Content-led acquisition (short-form video, ASO, communities) has no CPI, only time. This is the plan the original marketing section already implies — it is now the *load-bearing* plan, not one channel among several.
2. **Raise ARPU 3–5×.** A £30–50/month prosumer or B2B-adjacent product changes the arithmetic entirely. This is why "meeting summaries" scored well on WTP despite the weak mobile fit.
3. **Extend lifetime.** Push annual mix above 60%, or find a niche where the need genuinely persists for years. Annual mix is the cheapest lever available — see §7.

Treat any paid-acquisition test as an experiment with a hard £500 cap, and kill it unless install→paid comes in far above 1.5%.

### 6.5 Pricing recommendation

**Change the price.** £9.99–£19.99/month is priced like a professional tool; comparable single-purpose AI consumer apps sit at £4.99–£9.99/month. At £19.99 you will convert a small fraction of the users you would at £6.99, and total revenue will almost certainly be lower.

| Plan | Price | Rationale |
|---|---|---|
| Monthly | **£6.99** | Below the £10 psychological threshold; comparable to category norms |
| Annual | **£39.99** | 52% discount vs monthly — aggressive on purpose, because annual plans have ~2× the LTV and give you the cash up front |
| Trial | 3 days, hard paywall after onboarding | Generally outperforms a generous free tier for single-job utilities |

The wide annual discount is deliberate. Given §6.4, shifting mix toward annual is the single highest-leverage pricing decision available.

Run a price test once you have volume — but test £4.99 vs £6.99 vs £9.99, not £19.99.

---

## 7. Operational guardrails

### 7.1 Abuse and cost control

An unlimited premium tier with no ceiling is an open invoice. One automated or pathological user can generate hundreds of pounds of inference against a £6.99 subscription.

- Hard per-user daily and monthly token ceilings, enforced server-side, generous enough that no real user notices
- Anomaly alerting on per-user spend
- Rate limiting at the Edge Function layer
- A global daily spend circuit breaker that degrades to the cheap model rather than failing

### 7.2 Refunds

App store refunds are granted liberally and come straight out of net revenue. Track refund rate as a first-class metric; a spike usually means the paywall is misleading about what the free tier includes.

### 7.3 Fair use

"Unlimited" in marketing copy with a quiet ceiling in the terms is standard, but write the ceiling into the terms, put it at a level real users never hit, and degrade gracefully (slower / cheaper model) rather than hard-blocking.

---

## 8. Marketing

The channel list in the original plan is correct. What it needs is a hierarchy, because §6.4 makes organic acquisition the entire growth strategy rather than one option among several.

| Priority | Channel | Why |
|---|---|---|
| 1 | **Short-form video** (TikTok, Reels, Shorts) | Only channel that can plausibly deliver 20k installs at zero CPI. Requires sustained volume — 3–5 posts/week for months, not a launch burst. |
| 2 | **ASO** | Compounds, costs nothing, and half of installs will come from store search. Get the primary keyword into the title/subtitle. |
| 3 | **Niche communities** (Reddit, Discord, Facebook groups) | Highest-intent traffic and best conversion. Requires genuine participation, not link-dropping. |
| 4 | Micro-influencers in the niche | Only viable once you know your install→paid rate and can price a deal against it. |
| 5 | Paid UA | Experiment only, hard-capped. See §6.4. |

**The single most useful marketing artefact is a 30-second video of the problem being solved.** Not a feature tour — the actual before/after. If you cannot make that video compelling, the niche is wrong, and it is far cheaper to discover that now than after building.

---

## 9. User journey and the conversion model

1. Install (from a video showing the exact problem)
2. Onboarding: 3 screens maximum, collecting only what personalisation requires
3. **First value inside 60 seconds** — the user completes the core job before being asked for anything
4. Paywall, immediately after the aha moment, while perceived value is highest
5. 3-day trial → converts to paid
6. Retention driven by the recurring trigger (notification in daily-use niches)

The critical ordering decision: **value before paywall, but paywall before the second use.** Showing the paywall too early kills installs; letting users get 20 free uses kills conversion. One complete successful use, then ask.

---

## 10. Metrics

The original metric list is good. Additions marked **new**:

| Metric | Target (base case) |
|---|---|
| Install → signup | > 60% |
| Install → trial start | > 15% **(new)** |
| Trial → paid | > 30% **(new)** |
| Install → paid (the metric that matters) | > 1.5% **(new)** |
| D1 / D7 / D30 retention | 40% / 20% / 10% |
| Monthly churn (subscribers) | < 12% |
| Annual plan mix | > 40% **(new)** |
| **Net** MRR (post-VAT, post-commission) | Track this, not gross **(new)** |
| Blended LTV | > £40 |
| CAC | Effectively £0 (organic) |
| AI cost per active user | < £1.00 **(new)** |
| Contribution margin per subscriber | > £6 **(new)** |
| Refund rate | < 5% **(new)** |
| Paywall view → purchase | > 5% **(new)** |

Retention and conversion must be segmented by acquisition source from day one. Blended numbers hide which videos and which keywords actually produce payers.

---

## 11. 90-day plan

| Weeks | Goal | Gate to proceed |
|---|---|---|
| 1–2 | Pick the niche. 20 customer conversations. Landing page or pre-sell to test willingness to pay. | ≥ 5 people say they'd pay, unprompted |
| 3–4 | Prototype the single core loop. No auth, no sync, no paywall. | The 60-second job actually works |
| 5–8 | TestFlight with 50 users. Instrument the aha moment. Iterate. | D7 retention > 25% |
| 9–10 | Auth, RevenueCat, paywall, compliance items. Submit to both stores. | Approved |
| 11–12 | Ship 30 short-form videos. Measure install→paid by video. | Install→paid > 1% |

**Do not proceed past a failed gate by building more features.** A failed retention gate means the niche or the core loop is wrong, and cloud sync will not fix it.

---

## 12. Risks

| Risk | Severity | Mitigation |
|---|---|---|
| **Organic growth doesn't materialise** | **Critical** | This is the whole growth plan (§6.4). Test content-market fit in weeks 11–12, before heavy build investment. |
| Platform bundles the feature | High | Pick a niche with depth — persistent memory, domain data, workflow — that a generic assistant feature won't replicate |
| Store rejection (thin AI wrapper) | High | Build real product surface beyond a chat box; the camera/voice loop is the defence |
| Model provider price/deprecation change | Medium | Provider abstraction (§5.2); keep a configured fallback |
| Inference cost overrun | Medium | Routing, caching, hard per-user ceilings (§7.1) |
| Churn worse than modelled | Medium | Push annual mix; the recurring trigger notification is the main retention lever |
| Crowded category (nutrition) | Medium | Narrow population wedge, not general-purpose |
| Key-person risk if solo | Medium | Document infrastructure; avoid bespoke systems where a managed service exists |

---

## 13. Summary of changes from v1

| Area | v1 | v2 |
|---|---|---|
| Niche | Ten candidates | One recommended, with scoring |
| Revenue per sub | £12 | £8.49 net (VAT + commission modelled) |
| Base case | £3,600 MRR | £2,547 net revenue, £1,767 contribution |
| Price | £9.99–£19.99/mo | £6.99/mo, £39.99/yr |
| Acquisition | 6 channels listed equally | Organic-only; paid UA shown to be structurally unviable |
| AI cost | Not modelled | £0.64–£3.20/user/mo depending on routing |
| Payments | Apple IAP + Play Billing direct | RevenueCat |
| Security | Not addressed | Server-side proxy; no client-side API keys |
| Free tier | Ads + limited messages | No ads; 3-day trial + hard paywall |
| Premium perk | "Faster responses" | More usage, better model, memory, export |
| v1 scope | 7 core + 6 AI features | Core loop + history + paywall; rest deferred |
