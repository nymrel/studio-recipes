---
name: discovery-preflight
description: "Check whether a public website can be discovered by search engines and assistants without confusing crawlability, indexing, or listing approval."
---

# Discovery Preflight

1. Follow the canonical public URL and compare HTTP status, redirect target, page canonical, and indexing directives. Fetch robots and the sitemap. Require a parseable sitemap instead of treating an HTML fallback with HTTP 200 as success.
2. Check the search crawler separately from train or user-initiated crawlers. Do not open restricted paths to fix discovery. Record the exact page and crawler behavior.
3. Record separately: crawl eligible, owner-console sitemap accepted, indexed evidence, and publicly verified listing or assistant citation. Use the owner console for decisions, not a single search query. Do not resubmit an already accepted unchanged sitemap.
4. Choose one real nonbrand need per destination. Improve useful originals, meaningful links and content over keyword stuffing. For eligible local sites, verify category, hours, and service area; request honest reviews neutrally, never condition benefits on sentiment.
5. Check the landing-page goal: qualified inquiry, actual booking, or confirmed purchase. Do not claim better results without a measured comparable window.

References: [Google sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap), [Google local ranking](https://support.google.com/business/answer/7091), [Bing submission](https://www.bing.com/webmasters/help/URL-Submission-62f2860b), [OpenAI crawlers](https://developers.openai.com/api/docs/bots).
