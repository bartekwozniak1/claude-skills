---
name: landing-pages
description: "Build product and SEO landing pages that look designed for their topic, prove the product with its real UI, and survive search-engine scale. Distilled from shipping 100+ landing pages for a B2B SaaS. Covers keyword research before building, embedding the real product instead of screenshots or videos, copy rules, layouts that never repeat, verified proof content, on-page tools built from production code, static delivery, build checks and running several agents in parallel. Use when you build, redesign or review a landing page, a niche/SEO page, a template page or a series of them. Triggers: landing page, LP, SEO page, niche pages, hero, sales page, template page, 'make it look less generic', 'it looks vibe coded'."
---

# Landing pages that look designed, prove the product and rank

These rules come from shipping more than 100 landing pages: one main page, niche pages for specific problems, and template pages. Every rule here exists because a page broke it once and the owner rejected it.

The goal: a visitor lands from search, sees the **real product** solve **their problem** within seconds, trusts what they read, and signs up. A page that only looks nice fails. A page that ranks but looks like a template also fails.

---

## 1. Research before you build

**Measure demand first. Do not trust the phrase the founder likes.**

- Pull real monthly volumes from a keyword tool before you pick topics. Intuition about phrases is usually wrong.
- Phrases like "AI for X", "best AI tool for X" and "X generator" usually have close to zero searches. Traffic sits on **problem phrases** (the name of the issue, the rule, the form) and on **"<document> template"** phrases.
- So the page targets the problem phrase. "AI" is the differentiator in the title, not the keyword.
  - Title pattern: `<problem or document> – <what you get> <year> | <Brand>`, at most about 70 characters.
- Use cost-per-click as a signal of who searches. A high CPC usually means professionals with budget. A low CPC often means private individuals.
- Mine search-engine autocomplete and "People also ask" for the FAQ and the secondary sections.
- **Only build a page where the product really has the feature.** Write down the topics you skipped and why ("feature missing", "data not loaded yet"). A page that promises a missing feature costs more trust than it earns traffic.

Output of this step: a topic list with the main phrase, secondary phrases, volume, intent and the product feature that answers it.

---

## 2. Show the real product, not pictures of it

**Embed the real UI. Do not use screenshots, stock images or rendered videos.**

- Record the real product screens as DOM (HTML + CSS snapshots per step) and replay them on the page, slightly faster than real time. Text stays sharp, it scrolls and it reads as the product, not as a recording.
- Run the recording against a **mock backend**, with zero calls to paid model APIs. Write the answers and documents for the demo yourself, in the session, and save them as fixtures.
- Use the demo account with realistic but fictional data. Never use a real customer's data.
- Start the demo at the moment that matters. Skip setup steps, loading states and anything that "takes time without showing value".
- Split long, dense sections into **scroll steps**: one step is visible at a time, and the page scrolls through them.
- To embed a single component (one card, one panel, one document page), embed only that element from the recording at the right step, not the whole app frame.
- Interactive charts beat chart images: a point on the chart opens the item behind it.

Do not put captions on the demo such as "real view, sped up" or "sample data". They add nothing and break the view.

---

## 3. Copy rules

**Write what the customer gets, not how it works inside.**

- Do not reveal the mechanism: no models, pipelines, "the code calculates", "our index", "these links are in our database". Competitors read landing pages too.
- The subject of a sentence is the product or the result ("The answer shows…", "<Brand> gives you…"), not "the assistant" or "the AI".
- Keep feature descriptions general. The demo carries the specific case. Do not repeat case details (a specific sign number, a specific client) in the description text.
- Headings state facts. No aphorisms and no clever slogans ("Lawyers should think about the case, not search for the citation" was rejected).
- Ban phrases that sound generated: "word for word", "in one click", "without jargon", "seamless", "powerful", "game-changing", "ask the way your client tells it".
- The first sentence of any demo answer answers the question. It never starts with "Briefly," or "In short,".
- Compare honestly. If competitors' general chatbots have web search, do not claim they "answer from training memory". Name your real advantage instead.
- Use plain, factual microcopy: "Legal status as of 25 Nov 2026. The full text is in the library."

---

## 4. Layout: designed for the topic, never a template

**No basic card grids. No two cards side by side with a quote.**

- Design every content section for the page's theme. Examples of layouts that passed review: a timeline of official journal covers, soil layers for a land-law topic, question on the left and the source page on the right with the key sentence highlighted, a stamped sheet, numbers as giant numerals, a spine with branches.
- **Layouts never repeat** on one page or across pages in the same series. Keep a layout dictionary per page and check it when you build the next page.
- Every page gets one **big-title band** (a full-width section with a huge statement or number). Each band looks different, so none becomes wallpaper.
- Keep the brand palette. Use a theme colour only when it fits the topic naturally. Reject colours that carry the wrong meaning (for example red for a criminal-law page).
- Dark bands need real contrast: light cards on dark, never semi-transparent dark cards that blend in.
- Visualisations need structure: axes, lanes, time. Loose nodes with random lines look "vibe coded" and get rejected.
- Not every feature goes on every page. Pick the two or three that answer this topic.
- Long how-to content goes near the end, before the list of related pages, not in the middle of the sales story.
- Navigation for steps: a line with a number. Pills with numbers were rejected.

---

## 5. Proof: content that ranks and builds trust

**Every claim is checkable, and you check it before publishing.**

- Show a real artifact the product produces: the finished document, the spreadsheet, the filled form. For template pages, put the full template text on the page as HTML. It is the SEO content.
- Quote the key rule or source verbatim, with a link to the source, opening in a **new tab**.
- Add two or three verbatim quotes from authoritative sources (for example court rulings) with links to their public pages. Check that the quote is the source's own view, not its summary of someone else's.
- Take facts from the source system, never from model memory. Rules change. A date or threshold from memory will be wrong eventually.
- Verify every citation, identifier, number and link against the database or the live source **before** you publish. A link checker uses GET with a browser User-Agent, because HEAD requests often fail falsely.
- FAQ answers real questions (from autocomplete and "People also ask") and ships with FAQ structured data (JSON-LD).
- Add breadcrumbs and links to related pages inside the published set.
- List the numbers that will age (rates, exchange rates, yearly limits) in one place, so that a refresh is one rebuild.

---

## 6. On-page tools from production code

- A calculator or checker on the page uses the **same module as the product**, bundled for the browser (for example with esbuild). Do not rewrite the logic for the landing page. Two implementations drift apart.
- Bundle only the module you need, not the whole registry.
- Rates and tables go into a JSON file next to the bundle. A new rate means a rebuild. Write that in the page's README.
- Live public data (for example an official exchange-rate API) can load at runtime when the API is free and stable.

---

## 7. Delivery at search-engine scale

**Serve static files. Never hit a function or a database per page view.**

- Public pages for bots are static HTML on a CDN. A page rendered on request by a serverless function with database calls looks cheap and is not: in one night, crawlers walked about 109,000 pages, peaking at about 11 requests per second, until the hosting credits ran out.
- Never expose a long tail of `noindex` pages. Bots crawl them anyway. Link only inside the published set. Return a static 404 for everything else.
- Release large sets in batches through the sitemap. Do not delete the build directory before the search console has read the sitemap.
- A URL slug, once published, never changes.

---

## 8. Build and check

Build pages from data, not by hand:

- One builder per series, with one folder per page (copy, layout choice, demo script, sources) and a shared kit (navigation, pricing, FAQ, footer, styles, player).
- The builder fails or warns on: unbalanced `<div>` tags (one extra closing tag once disabled the pricing scripts), broken links, quotes that do not match the source, and a repeated layout.

Checks before publishing:

- **Mobile:** no horizontal scroll at phone width. Rotated decorative elements (`::before` and `::after`) push the page sideways, so clip them (`overflow-x: clip` on the section). Wide elements such as document pages need explicit scaling and `overflow: hidden`.
- **Entrance animations:** animate `transform`, not `opacity: 0 → 1`. Opacity animations leave elements invisible in screenshots and in some crawlers.
- **Embedded frames:** give the stage a fixed `aspect-ratio`, otherwise an empty gap appears below the demo.
- **Lazy content in recordings:** wait for the last element (the final line, the lazy block) before you capture a step, or the recording shows a fallback.
- Look at every page rendered, on desktop and on a phone, before you call it done.

---

## 9. Producing many pages in parallel

- Split the series into batches of about 15–17 pages. Give each agent or session one batch.
- Each agent works in its **own worktree** with its own builder, its own output folder, its own copy of the recorder and its own ports. Shared helpers are copied, not edited in place, so that two agents never write to the same file.
- Shared files (sitemap, redirects) get each batch's lines appended as one block at the end, after a rebase.
- Commit locally until the owner has reviewed. Then publish.
- Pass the owner's feedback from one batch to all other running batches immediately. Feedback on batch 1 is a rule for batch 2.

---

## 10. Review loop with the owner

- For the main page, offer two or three variants per section (A/B/C) on one preview page with `noindex`. The owner picks per section. Record the picks in a file, so that the final build is reproducible.
- Write every piece of feedback down as a rule with its date (a "decisions" file). Rejections matter as much as approvals: record what was rejected and why.
- Expect the owner to change their mind between page types. A rule for niche pages can differ from a rule for the main page. Note the scope of each rule.

---

## Checklist before publishing

**Research**
- [ ] The main phrase has measured search volume. "AI for X" is not the keyword.
- [ ] The product really has the feature this page promises.

**Product proof**
- [ ] The demo is the real UI, recorded on a mock backend, with no paid model calls.
- [ ] The demo starts where the value starts, without setup or waiting.
- [ ] No captions about the demo itself.

**Copy**
- [ ] No mechanism, no "assistant", no case details in descriptions.
- [ ] No generated-sounding phrases and no slogans in headings.
- [ ] Demo answers do not start with "Briefly".
- [ ] Comparisons are honest.

**Layout**
- [ ] No plain card grid, no two quote cards side by side.
- [ ] Layouts do not repeat on the page or across the series.
- [ ] One big-title band, different from the other pages.
- [ ] Dark sections have contrast. Visualisations have axes or lanes.

**Proof content**
- [ ] Every citation, number and link verified against the source before publishing.
- [ ] Key source quoted verbatim, with a link that opens in a new tab.
- [ ] FAQ with JSON-LD, breadcrumbs, related links inside the published set.
- [ ] Ageing numbers listed for the next refresh.

**Delivery and checks**
- [ ] Static HTML, no function or database per view, no `noindex` long tail.
- [ ] No horizontal scroll on a phone. No opacity-only animations.
- [ ] Builder checks pass (tags, links, quotes, layouts).
- [ ] Rendered and viewed on desktop and phone.
