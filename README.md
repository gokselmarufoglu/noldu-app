# Noldu: AI-Powered Post-Purchase Assistant

Independent project, 2026 – present · Flutter (iOS/Android) + NestJS · In TestFlight beta

Noldu connects to your Gmail (read-only) and turns order, shipping, return and refund emails into one clean timeline per purchase. It shows item-level tracking numbers, return deadlines and spending analytics. It is built for the Turkish market and supports Trendyol and Amazon.com.tr today.

> The source code is private because the app is heading for release. I can walk through the code in an interview or share it with a reviewer on request.

<!-- IMAGE: 2–3 app screenshots or a short GIF (order list → order detail timeline → returns). Use the demo/showcase data, not real orders. -->

---

## How it works

```
Gmail (OAuth, read-only)
   │
   ▼
Pre-filter on sender + subject  ──► marketing / food / newsletters skipped
   │
   ▼
Classifier (order_created, order_shipped, order_delivered, return_*, refund_completed …)
   │
   ▼
Parser: regex first, then an LLM (Gemini) on the email body converted to Markdown
   │
   ▼
Merge guards ──► normalisation ──► PostgreSQL ──► REST API ──► Flutter app
```

| Layer | Tech |
|---|---|
| Mobile | Flutter, Provider, Material 3; Turkish and English; push alerts |
| Backend | NestJS, TypeScript, Prisma |
| Database | PostgreSQL |
| Auth | Google OAuth 2.0 (Gmail read-only scope), JWT |
| Parsing | Classifier → regex parser → Gemini, HTML converted to Markdown first |
| CI/CD | Codemagic → TestFlight |

## Design decisions

**No per-shop parsers.** Every merchant has its own email format. Instead of one parser per shop, I use a single generic prompt with general rules, for example how to tell a canonical order number from a tracking number. Adding a merchant shouldn't mean writing new code.

**Send the LLM Markdown, not plain text.** The order number is often hidden in a link URL behind a "View order" button. When the HTML is converted to Markdown, those links are kept, so the model can read the real order number.

**Don't trust the LLM blindly.** The extracted fields are checked against the source email. Merge guards protect stored data:
- A "shipped" or "delivered" email can update an order's status and tracking, but it can never overwrite the basket or price with empty values.
- A Trendyol email can never be written into an Amazon order, even if the order numbers happen to match.

**One identity per return.** A return produces several emails over days: started, sent back, received, refunded. Each return gets a stable key when it's first created, so all of those stages collapse into one return with one timeline.

**Multi-package orders.** Each item carries its own tracking number. The app groups an order into "Package 1 / Package 2" blocks, each with its own mini-timeline.

**Save the free-tier quota.** Obvious marketing emails are filtered on sender and subject before any LLM call. The filter never looks at the body, because real order emails often carry marketing footers.

## How I built it

I designed the product, the pipeline and its rules: classification, parsing, merge guards and return identity. I wrote the code with an AI coding agent (Claude Code). For each change I specified what it should do, reviewed the generated code, tested it against real order emails and debugged what broke.

## Security and privacy

- Gmail access is read-only.
- OAuth tokens are encrypted at rest (AES-256).
- The app never receives raw email content, only normalised order fields.
- Disconnecting Gmail deletes the stored tokens.

## Status

The iOS build ships to TestFlight through Codemagic. I am preparing it for public release.

---

**Göksel Marufoğlu** · [LinkedIn](https://www.linkedin.com/in/gokselmarufoglu) · [GitHub](https://github.com/gokselmarufoglu)
