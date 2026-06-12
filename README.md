# NixFeed — AI Newsletter Intelligence Platform

NixFeed turns a cluttered newsletter inbox into a single, clean intelligence briefing. Instead of opening ten newsletters and digging past ads and filler to find what matters, you get one synthesized report that pulls out the signal, including what multiple sources are saying about the same topic.

The core idea is **consensus extraction**: not just summarizing each newsletter, but reading across all of them to surface trends and agreement, while stripping ads, repeated links, and promotional filler.

In one sentence: users subscribe to newsletters with a unique NixFeed inbox address (`@mail.nixfeed.app`), and the app uses AI to produce a single condensed briefing that shows them only what matters.

I designed and built NixFeed end to end as a solo project, from problem definition through to a deployed, billable product.

**Live:** [nixfeed.app](https://nixfeed.app)

> **Note:** The source repository is private. This page is a project overview. A guided demo of the full app is available on request.

![NixFeed briefing](nixfeed-app-dashboard.png)

---

## The problem

People subscribe to far more newsletters, especially in finance and tech, than they can keep up with. The valuable content is real but buried: spread across separate emails, wrapped in promotional sections, and heavily overlapping from one source to the next. The result is a backlog people feel guilty about and eventually stop reading.

NixFeed does the reading for you. It removes the filler, finds where sources agree, and condenses everything into one briefing.

## How it works

1. **Ingestion (Mailgun store+notify).** Each user gets an `@mail.nixfeed.app` address to subscribe newsletters with. Mailgun stores incoming mail and sends a small JSON notification to an inbound webhook; the server then fetches the full body from Mailgun's storage API. (Store+notify is used instead of forwarding because forwarding the full body in the payload exceeds the host's proxy size limit on large newsletters.)
2. **Real-time inbox.** New mail lands in a split-pane reader and appears instantly via Supabase Realtime, no refresh needed. The reader defaults to the original email to build trust, with a toggle to the AI summary.
3. **Summarize.** A server route sends cleaned content to Gemini, which extracts the core insights, removes fluff, and returns a stats block (percentage of text removed, repetitions cut, ads removed, time saved).
4. **Synthesize.** A second route acts as a high-level analyst across all of a day's newsletters, finding trends and consensus rather than summarizing each in isolation. Users can steer it with a focus prompt (for example, "focus on AI hardware").
5. **Billing.** Free and Plus tiers are handled through Stripe checkout and webhooks, which update the user's tier automatically on payment and cancellation.

## Architecture

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 + TypeScript, Vite 6, Tailwind CSS 4 |
| Backend | Express.js (Node / TypeScript) |
| Database / Auth | Supabase (PostgreSQL, Realtime, passwordless OTP) |
| AI | Google Gemini (`gemini-2.5-flash`) |
| Email | Mailgun (inbound, store+notify) |
| Payments | Stripe (checkout + webhooks) |
| Hosting | Railway (auto-deploy from `main`) |

The AI routes stream responses back to the client over SSE. Summarize runs at a low temperature (0.1) for faithfulness; synthesize runs slightly higher (0.3) to draw connections across sources.

## Reliability and security

This is the part I'm most proud of, because a product that ingests email from the open internet and bills real money has to be defensive by default:

- **AI keys never reach the browser.** All Gemini calls are server-side only; the frontend talks to the Express API, which talks to Gemini.
- **No route trusts the client.** Auth middleware verifies the Supabase JWT on every protected route; no endpoint accepts a client-supplied user ID.
- **Atomic usage enforcement.** Daily limits are checked and incremented server-side, and credits are refunded automatically if an AI call fails after incrementing, so a failed request never costs the user a use.
- **Abuse guards.** Tiered rate limits across AI, billing, webhook, and demo routes, plus silent ingestion caps at the webhook level that return 200 so Mailgun doesn't retry.
- **Input sanitization.** Subject, body, and focus inputs are truncated before they ever reach a prompt.
- **Row-level security.** Supabase RLS ensures users only ever see their own data.

## Subscription tiers

| Feature | Free | Plus |
|---------|------|------|
| Daily briefings | 2/day | 5/day |
| Email summaries | 5/day | Unlimited |
| Tailored synthesis | — | ✓ |
| Ads / repetition removal | ✓ | ✓ |
| Multi-language support | — | ✓ |

## What I was responsible for

Everything. NixFeed was a solo build: defining the problem, designing the data flow and schema, building the React frontend and Express backend, integrating Gemini, wiring up Stripe billing and webhooks, building the Mailgun ingestion pipeline, and deploying it. No handoffs, no template.

## What I learned

- Getting multiple components and APIs to work together and flow properly was a big part of the build, more than any single piece was.
- Real-world email is messy. The size limits especially, large newsletters broke things and I had to work around them.
- I stripped filler out of the content before passing it to the model, which lowered token usage and made things faster and more efficient, since large content takes a while to process.

---

*Built by Jesse Como - [LinkedIn](https://www.linkedin.com/in/jessecomo/) - [GitHub](https://github.com/jessecomo)*
