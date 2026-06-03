# Concept Register — Notion Database Schema

A reference schema and setup guide for building a shared language taxonomy in Notion, designed for joined-up public services.

The goal is to give teams a single, governed source of truth for terminology — resolving the inconsistency that occurs when Housing calls something "the main duty", Legal calls it "the full duty", and a digital system stores it as `HD_ACCEPTED`.

---

## What's in this repo

**`concept-register-notion-schema_2.html`** — A self-contained interactive reference document with five tabs:

| Tab | Contents |
|-----|----------|
| Database schema | Full property list with types, field notes, and required/optional/governance groupings |
| Example entry | A completed record for a contested cross-service concept (housing/social care boundary) |
| Related databases | How to link to a Review Log, Systems Register, and Service Areas database |
| Recommended views | Eight pre-configured Notion views with filters and sort orders |
| Setup guide | Step-by-step instructions for building the database from scratch |

Open the HTML file directly in a browser — no build step, no dependencies.

---

## Who this is for

Teams in public sector organisations who need to:

- Align terminology across service areas (Housing, Adult Social Care, Benefits, Children's Services, etc.)
- Manage legal/statutory terms alongside plain English equivalents for public-facing content
- Track which case management systems use which field names for the same concept
- Maintain a governed review cycle with documented disputes and ownership

---

## Schema overview

Each concept entry has three tiers of fields:

**Core** (required for every entry)
- `Concept ID` — primary key, format `CON-XXXX`
- `Concept definition` — plain English description of the real-world thing, not the word for it
- `Staff-facing term` — preferred term for internal systems and professional communication
- `Public-facing term` — plain language term validated for use in letters and web content
- `Confidence status` — `Agreed` | `Draft` | `Contested` | `Deprecated`

**Extended** (complete when known)
- Legal/statutory term with source reference
- Synonyms and variants, deprecated terms
- Service areas (multi-select)
- Systems using this term (with specific field names)
- Related concepts (self-referential relation)
- Welsh/other language equivalent
- Public term tested? (checkbox)

**Governance** (maintained over time)
- Concept owner (Person) + Owner role title (retained for staff turnover resilience)
- Disputes and notes
- Date added, Last reviewed, Next review due
- Review trigger (Scheduled | Legislative change | Policy update | etc.)
- Review notes (relation to Review Log database)

---

## Confidence status lifecycle

```
Draft → Agreed
      → Contested → Agreed
                  → Deprecated → (links to replacement concept)
```

- **Draft** — captured in a workshop, not yet reviewed. Do not use in systems.
- **Agreed** — board-approved. Safe to use in systems and public content.
- **Contested** — active dispute. Document positions and target resolution date in Disputes field.
- **Deprecated** — no longer in use. Retained for legacy resolution. Link to the replacing concept.

---

## Recommended review cadence

| Status | Review cycle |
|--------|-------------|
| Agreed | 12 months |
| Contested | 6 months |
| Any | Immediately on relevant legislative change |

Set Notion @mention reminders on the `Next review due` field to notify concept owners automatically.

---

## Related databases (optional but recommended)

The schema references three companion databases:

- **Review Log** — one record per formal review cycle, linked back to the concept
- **Systems Register** — database of case management systems with field-level mapping
- **Service Areas** — service-level ownership records for cross-service workshop use

These can be built incrementally. The schema works without them (using text fields as a fallback) but the relations unlock filtering by system during migrations and full audit trail without cluttering the main record.

---

## Setup

Follow the eight-step guide in the **Setup** tab of the HTML file. Key points:

1. Create as a full-page Notion database (not inline)
2. Set the Title property name to `Concept ID` — do not rename it later
3. Add core properties before extended/governance so the default view starts clean
4. Pre-populate the `Service areas` multi-select with your actual service names before anyone enters data
5. Lock the database schema once set up — only the editorial board administrator should modify it

---

## Licence

This schema is offered as a reference template. Adapt it freely for your organisation.
