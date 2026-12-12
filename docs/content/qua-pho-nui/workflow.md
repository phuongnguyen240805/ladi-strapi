# Quà Phố Núi — editorial research and publishing workflow

## Runtime boundary
- Strapi is the editorial system of record.
- The crawler is a separate scheduled worker/job. It must not run arbitrary competitor scraping inside Strapi request handlers.
- The frontend consumes approved/published Strapi articles only.
- Initial rollout is manual-triggered and metadata-first. Add scheduled crawling only after robots.txt, terms, rate limits and legal review for each source.

## Pipeline
1. Discover source URLs and blog/category pages.
2. Fetch only public metadata: canonical URL, title, date, category, headings, short excerpt, language and crawl timestamp. Respect robots.txt, terms, rate limits and access controls.
3. Save a Research Source record and deduplicate by canonical URL.
4. Group topics into clusters; identify search intent and gaps. Competitor article text is not an input to paraphrase.
5. Create an editorial brief with audience, query intent, unique angle, outline, factual questions, evidence needed and product links.
6. Draft original content from verified primary sources, supplier documents and first-hand information. Cite references in the editorial record.
7. QA: factual evidence, food-label accuracy, health-claim screening, copyright/originality, SEO metadata, internal links and image rights.
8. Human editor approves; Strapi draft/publish is the final gate.

## Strapi content model
- `article`: existing collection type extended with `brandKey`, SEO fields, focus/secondary keywords, search intent, editorial status, fact-check status, source references, originality notes and internal link targets. Keep `draftAndPublish` enabled.
- `research-source`: source registry with brand key, source type, website/blog index URL, crawl policy, status, last checked time, notes and topic signals.
- Use `brandKey=qua-pho-nui` to scope records. Do not expose competitor research records to the public API.

## Editorial rules
- Never copy article bodies, distinctive phrasing, proprietary photos, illustrations or downloadable assets.
- Do not lightly rewrite a competitor's article. Build a fresh outline and add original explanation, local context, verified data or first-hand reporting.
- A source URL is a research citation, not permission to reuse its content.
- No health, therapeutic, organic, certification, origin or sustainability claims without product-specific evidence.
- Do not invent farm names, harvest dates, flowering seasons, processing methods, supplier stories, nutrition, shelf life, certifications or product availability.
- Mark unverified statements as questions/placeholders; do not publish until resolved.
- Do not auto-publish AI-generated drafts.

## Acceptance criteria
- Duplicate canonical URLs are rejected or merged.
- Every draft has a primary keyword, search intent, unique angle and source references.
- Every factual claim has an evidence source or is removed.
- SEO title <= 70 characters; meta description <= 160 characters.
- Article has descriptive H2/H3 structure, useful internal links and image alt text.
- Images are original, commissioned, licensed or supplied with documented permission.
- Public API returns published Quà Phố Núi content only; private research-source records stay private.
- Publishing requires human approval.
