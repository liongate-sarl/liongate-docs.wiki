# SEO Guidelines

> [!NOTE]
> This page defines general SEO standards applicable to any web project, independent of framework or stack. Rules are written as principles and structure, not framework-specific code — adapt the implementation pattern to whatever templating/rendering system the project uses.

## Purpose

This page is the reference for how metadata, structured data, and general SEO should be implemented across any page or route. Use it when creating a new page/template or auditing an existing one. The goal is consistency and **maintainability**: rules should be defined once, driven by page data, and reused everywhere — not re-written by hand on every page.

---

## 1. Page Titles

- Format: `Page Name | Site Name`
- Length: 50–60 characters including the site name suffix
- Unique per page — never duplicate a title across two routes
- **Dynamic principle:** the title should be generated from a single page-metadata object (or CMS field) per route, not typed inline in markup. One title-formatting function takes `{ pageName, siteName }` and returns the final string — used everywhere, changed in one place.

> [!CAUTION]
> A static title set once at the top-level layout, with no per-page override, is the most common cause of duplicate titles in search results.

---

## 2. Meta Descriptions

| Rule              | Value                                                                            |
| ----------------- | -------------------------------------------------------------------------------- |
| Length            | 140–160 characters                                                               |
| Content           | Unique, page-specific summary — never boilerplate or reused                      |
| Keyword placement | Natural, near the start                                                          |
| Source            | Driven by page content/CMS data or translation resources, not hardcoded per page |

**Dynamic principle:** descriptions should be pulled from wherever the page's content already lives (CMS field, content model, i18n resource) rather than written directly into template code. This keeps content editors able to update SEO copy without a code change, and keeps every locale/variant of a page in sync structurally.

---

## 3. Heading Structure

- Exactly one `<h1>` per page, reflecting the page's title/topic
- Headings nest in strict order — no skipping levels (e.g. `<h2>` → `<h4>`)
- Headings represent content hierarchy, not visual size — style separately with CSS, never pick a heading level for its appearance
- Any section that would belong in a table of contents should be a real heading

---

## 4. Canonical URLs

- Every page sets an explicit canonical URL, even when self-referencing
- Canonicals are always **absolute**, not relative
- Paginated, filtered, or parameterized variants canonicalize back to the clean base URL unless that variant is intended to rank independently
- For multi-language sites, pair the canonical with language/region alternates (e.g. `hreflang`) so search engines understand the relationship between locale versions

**Dynamic principle:** canonical URLs should be derived automatically from the route/path structure (base domain + current route), not typed manually per page. One shared function builds the canonical for any route; pages don't set it by hand.

---

## 5. Open Graph Metadata

| Property         | Rule                                                          |
| ---------------- | ------------------------------------------------------------- |
| `og:title`       | Can match the page title, or a punchier variant               |
| `og:description` | Can match the meta description                                |
| `og:image`       | 1200×630px, absolute URL                                      |
| `og:url`         | Absolute canonical URL                                        |
| `og:type`        | `website` for standard pages, `article` for blog/news content |
| `og:locale`      | Matches the page's locale, if applicable                      |

**Dynamic principle:** Open Graph fields should default to the page's title/description/canonical (already computed per rules above) unless a page explicitly overrides one field — avoids re-declaring the same values three times per page.

---

## 6. Twitter Card Metadata

| Property                                | Rule                                          |
| --------------------------------------- | --------------------------------------------- |
| `twitter:card`                          | `summary_large_image` when an OG image exists |
| `twitter:title` / `twitter:description` | Reuse Open Graph values, not separate copy    |
| `twitter:image`                         | Reuse `og:image`                              |

**Dynamic principle:** Twitter Card tags are a straight derivation of Open Graph tags — implement as a pass-through, not hand-maintained duplicate fields.

---

## 7. Structured Data (JSON-LD)

Structured data should be rendered server-side (or at build time) as a `<script type="application/ld+json">` block, so it's present without requiring JavaScript execution.

**Dynamic principle:** don't hand-write a JSON-LD block per page. Define one schema-building function per schema _type_ (Organization, Breadcrumb, Article, Product, Service), each taking a plain data object and returning the schema. Pages supply data; the function supplies structure. This means adding a new page never means writing new JSON-LD by hand — it means passing that page's data into an existing builder.

### 7.1 Organization Schema

Rendered once, site-wide. Input: organization name, canonical site URL, logo URL, social profile URLs.

### 7.2 Breadcrumb Schema

Rendered on any page nested more than one level deep. Input: an ordered list of `{ name, url }` pairs derived directly from the page's route hierarchy.

### 7.3 Article Schema

Rendered on blog/news/editorial content. Input: title, description, image, publish/modified dates, author, publisher — all values that should already exist as the article's own content fields, not re-entered separately.

### 7.4 Product Schema

Rendered on product or pricing pages. Input: name, description, image, price, currency, availability — sourced from the product's existing data record.

### 7.5 Service Schema

Rendered on service description pages. Input: service name, description, canonical URL, area served — sourced from the page's own content model.

**General shape all five follow:**

```
schema = builder(type, pageData) → { "@context": "https://schema.org", "@type": type, ...mapped fields }
```

One builder, five type-specific field mappings, zero per-page hand-authored JSON.

> [!NOTE]
> A schema's `url` field must always match the page's canonical URL (Section 4) — mismatches between the two are a common validation error.

---

## 8. Validation Checklist (per page)

- [ ] Unique title, 50–60 characters, generated via the shared title format
- [ ] Unique meta description, 140–160 characters, sourced from content/CMS
- [ ] Single `<h1>`, headings nest without skipping levels
- [ ] Canonical URL present and absolute, derived from route
- [ ] Language/region alternates set, if the site is multilingual
- [ ] Open Graph tags present, derived from title/description/canonical
- [ ] Twitter Card tags present, derived from Open Graph
- [ ] Relevant JSON-LD schema(s) present, built from existing page data, validated with [Google's Rich Results Test](https://search.google.com/test/rich-results)

---

## 9. Site-Wide SEO Audit Checklist

Use this checklist for periodic audits across the whole site, as distinct from the per-page checklist in Section 8, which applies when building or reviewing a single page. An audit should be run across every route, not spot-checked on a few.

- [ ] **Audit all page title tags** — every route has a unique title, correct length (50–60 characters), and follows the `Page Name | Site Name` format
- [ ] **Review meta descriptions for all pages** — every route has a unique, non-boilerplate description within 140–160 characters
- [ ] **Check heading hierarchy (H1, H2, H3, etc.)** — one `<h1>` per page, no skipped levels, headings reflect real content structure rather than styling choices
- [ ] **Verify structured data markup (schema.org)** — each page renders the correct schema type(s) for its content, fields are populated (not placeholder/empty), and markup passes validation
- [ ] **Ensure keyword optimization** — primary keyword/topic for each page appears naturally in the title, description, and at least one heading, without stuffing
- [ ] **Check for duplicate meta tags** — no two routes share an identical title, description, or canonical URL; no page renders the same meta tag twice
- [ ] **Validate Open Graph and Twitter Card tags** — every shareable page has complete OG/Twitter tags, image URLs resolve and meet size requirements, and values stay consistent with the page's actual title/description

**Recommended cadence:** run this audit at each major release or on a fixed schedule (e.g. quarterly), and any time the site's routing, CMS, or metadata-generation logic changes. Findings should be logged as tickets rather than fixed silently, so recurring issues (e.g. a whole page type missing schema) surface as a pattern instead of one-off fixes.

---

## Ownership & Maintenance

Ownership for keeping this page current is **TBD**. When schema.org requirements change, or the SEO rules above change, update this page in the same change set as the implementation — this document should never describe a standard the codebase has already moved past.
