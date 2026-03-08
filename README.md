# DraftDesk

AI-powered document drafting tool for Indian Chartered Accountants (CAs) and Company Secretaries (CSs). Generates ready-to-use compliance document drafts based on structured inputs. Positioned as a **drafting aid**, not a compliance service or legal advice platform.

**Tagline**: "Built for output, not research."

---

## What It Does

CAs spend significant time drafting the same documents from scratch — GST notice replies, board resolutions, ROC filings. These documents follow a format set by statute. Only the facts change each time. DraftDesk automates the skeleton. The CA fills in the details, reviews the draft, and signs off.

---

## Target Users

- Indian Chartered Accountants (CAs) and Company Secretaries (CSs)
- Primary focus: solo practitioners and small firms (2–10 person practices)
- Geographic focus: tier 2/3 cities
- Viral loop: CAs share tools via WhatsApp groups

---

## Document Library

| Document | Status |
|----------|--------|
| GST Notice Reply | Available |
| Board Resolution | Available |
| ROC Filing Draft | Available |
| Audit Engagement Letter | Available |
| Management Representation Letter | Coming Soon |
| Client Communication Email | Coming Soon |

---

## Key Product Decisions

**Template-based generation** — Each document type has a locked skeleton. The AI only fills the variable parts (facts, dates, amounts, legal reasoning). Format is fixed, content is AI-generated. This ensures consistent output every time — critical for compliance professionals.

**Legal defensibility** — Disclaimer on every generated draft. DraftDesk is a tool, not an advisor. Same positioning as Tally or Zoho Books. The CA/CS is the licensed professional responsible for the final document.

**Pricing** — Free during beta. Target paid tier: ₹299–499/month post-beta.

---

## Design System

### Colour Palette — Midnight Teal
| Token | Value | Usage |
|-------|-------|-------|
| `--teal` | `#0D6E6E` | Primary brand, CTAs |
| `--teal-light` | `#1A9494` | Hover states, links |
| `--teal-muted` | `#E8F4F4` | Section backgrounds |
| `--teal-border` | `#B8DADA` | Borders, dividers |
| `--ink` | `#1A1A2E` | Body text, headings |
| `--ink-soft` | `#4A4A6A` | Secondary text |
| `--cream` | `#F7F3ED` | Page background |
| `--cream-dark` | `#EDE8E0` | Card backgrounds |
| `--gold` | `#C8973A` | Accent highlights |

### Typography
- Headings: **DM Serif Display**
- Body/UI: **DM Sans**

---

## Tech Stack

- **Frontend**: Single `index.html` file — no build step, no dependencies
- **Hosting**: Vercel (via this GitHub repo)
- **Email capture**: Google Form (to be wired)
- **AI (planned)**: Anthropic API — `claude-sonnet-4-20250514`, template-based generation

---

## Repo Structure

```
draftdesk/
├── index.html      # Landing page (single file, self-contained)
└── README.md
```

---

## Status

- [x] Product concept defined
- [x] Competitive landscape researched
- [x] Design palette decided
- [x] Landing page built and deployed
- [ ] Wire email capture to Google Form
- [ ] Share in CA WhatsApp groups / LinkedIn / r/IndiaFinance
- [ ] Collect beta signups, prioritise document types from checkbox responses
- [ ] Build template-based document generator
- [ ] Define and launch paid pricing tier

---

## Disclaimer

DraftDesk generates draft documents for review by a qualified professional. It is not a substitute for legal or compliance advice. The CA or CS using this tool is the licensed professional responsible for the final document.

---

## Resuming Work

When starting a new session, paste this file and say:
> "Read README.md. Let's continue. Next task is: [task from Status above]."
