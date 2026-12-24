# Castorax AI Blog Pack Template

Use this brief whenever a new blog pack is requested. The pack has one canonical website article and one LinkedIn adaptation. The website article is the source; LinkedIn should summarize and invite readers to it, rather than duplicate it.

## Request brief

Fill in the known fields. Write `Not supplied` when information is missing.

- Topic:
- Primary reader: (procurement, formulation, quality, distributor, farmer, etc.)
- Reader’s question or problem:
- Product / grade:
- Target market or location:
- Primary search phrase:
- Related phrases:
- Verified company facts:
- Verified product facts and source documents:
- Batch-specific details to exclude or mark for confirmation:
- Buyer action / CTA:
- Website internal links:
- Desired publishing date:
- Image or visual available:

## Accuracy rules

- Describe Simmi Enterprises as a supplier and trader, not a manufacturer.
- Do not invent a specification, certification, source, capacity, stock status, delivery promise, customer, export record, or market statistic.
- Treat product names and trade grades as labels that must be checked against the current supplier specification and lot documents.
- Clearly distinguish general industry information from facts about the offered material.
- Do not make medical, therapeutic, pesticide-performance, or environmental safety claims without reliable sources and appropriate context.
- If a needed fact is missing, mark it `[Confirm with Simmi Enterprises]` instead of guessing.
- Prefer original, useful explanations over repeated brand promotion and keyword repetition.

## Website article output

Generate the following fields:

1. **Slug:** short, lowercase, hyphen-separated URL path.
2. **SEO title:** specific to the page and readable in search results.
3. **Meta description:** concise summary of what the buyer will learn.
4. **H1:** one clear article heading.
5. **Opening answer:** answer the reader’s main question directly in the first paragraph.
6. **Article body:** use descriptive H2/H3 headings. Cover only what is useful for this topic. For product sourcing topics, consider:
   - what the product or grade is;
   - common market uses, with suitability caveats;
   - what can vary by source or batch;
   - which specification points and documents buyers should review;
   - practical questions to ask a supplier.
7. **FAQ:** 3–5 specific questions, answered briefly and accurately.
8. **Conclusion and CTA:** one helpful next step, normally a specification-based enquiry.
9. **Internal links:** relevant product, supply, and contact pages.
10. **Image alt text:** describe the actual image; do not stuff keywords.
11. **Sources:** list reliable sources for external facts. Prefer official standards bodies, government, universities, and primary technical sources. Never imply a source supports a claim it does not make.

The page must include a unique title, description, canonical URL, one H1, breadcrumb, date, and Article/BlogPosting structured data. It should be a standalone, crawlable page, not only an article injected into the blog page by JavaScript.

## LinkedIn adaptation output

Create a separate post for the company page:

- Open with a buyer-relevant question, observation, or practical issue.
- Share one useful insight from the article in natural language.
- Keep it factual and avoid unsupported superlatives or sales claims.
- End with a clear invitation to read the full article or discuss a supply requirement.
- Include the canonical website URL.
- Suggest up to 3 relevant hashtags.
- Do not paste the full website article into LinkedIn.

## Website listing card

For each new post, return a ready-to-paste HTML card. Add it inside the `<div class="blog-grid" id="blogGrid">` in `blog.html`. Set `href` to the new standalone article URL.

```html
<a class="blog-card" href="/blog/article-slug.html" aria-label="Read Article title">
  <div class="blog-image" aria-hidden="true">🌿</div>
  <div class="blog-content">
    <span class="blog-category">Category</span>
    <div class="blog-date"><time datetime="YYYY-MM-DD">Display date</time></div>
    <h3>Article title</h3>
    <p class="blog-excerpt">Short listing summary.</p>
    <span class="read-more">Read Article →</span>
  </div>
</a>
```

Older articles still use their existing query-based view. New articles should use standalone pages under `/blog/`, and their listing cards should link directly to those pages.

## Final review checklist

- Are all product and company claims traceable to supplied facts or listed sources?
- Are missing or batch-dependent values clearly marked?
- Does the article answer a real buyer question and add information beyond the product page?
- Is the LinkedIn version shorter and meaningfully adapted?
- Do the canonical URL, internal links, and listing record match?
- Has the article been reviewed by Simmi Enterprises before publication?


## Copy-and-paste prompt for any GPT account

Use the request brief and accuracy rules above, then ask the GPT to:

> Create a professional Castorax content pack using only the supplied brief and verified facts. Return four clearly separated deliverables: (1) a complete standalone HTML article for `/blog/<slug>.html`, with responsive styling consistent with the Castorax green and white website, one H1, unique SEO title and meta description, canonical URL, breadcrumb, publication date, Article structured data, internal product/supply links, and a quote CTA; (2) one ready-to-paste HTML card matching the listing pattern above, with `href` pointing to that article; (3) a LinkedIn company-page post that is shorter than the article, shares one practical takeaway, and links to the canonical article; (4) a source list for factual claims. Keep it readable and buyer-focused. Do not invent specifications, credentials, stock, delivery promises, customers, market numbers, or health and efficacy claims. Mark gaps as `[Confirm with Simmi Enterprises]`. Do not include instructions or commentary inside the HTML output.

This workflow does not depend on Custom GPTs, API access, or a particular ChatGPT account. A generated article can be reviewed before it is added to the website; the LinkedIn text can be posted manually from the company page.
