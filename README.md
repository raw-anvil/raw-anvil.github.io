# Midnight Workshop

[English](https://raw-anvil.github.io/) · [日本語](https://raw-anvil.github.io/ja/) · [한국어](https://raw-anvil.github.io/ko/)

Publish Markdown in `_posts/` on main. Use a unique filename for each language, e.g. `2026-12-24-order-queue-en.md`, `2026-12-24-order-queue-ja.md`, `2026-12-24-order-queue-ko.md`. Set lang to en, ja or ko. Keep the same translation_key for all versions of one article. Translate the title and body yourself. Each board lists only its own language. Article links appear for available translations.

```markdown
---
layout: post
title: "Order queues"
lang: en
translation_key: order-queue
topic: backend
---

Your article goes here.
```

GitHub Pages builds the site and the combined Atom feed automatically. Use a date no later than today in Seoul.
Galmuri11 by quiple, SIL Open Font License 1.1 (assets/LICENSE.txt).

## Optional board subtitle

Add `subtitle: "What happens when two orders arrive at once?"` below the title in a post’s front matter. Each translation can have its own plain-text subtitle. The board displays it below the title and includes it in search. Omit it or leave it blank for a title-only row. This field leaves the article heading and SEO description unchanged.

## Topics

Add a free-form label such as `topic: Spring Boot` or `topic: 주문 처리` to a post. A single `category:` also works. Use the same label across translations to keep the filter selected when switching languages. Only published topics in the current language appear, most recently used first. The first five appear beside All. More reveals six at a time. Posts without a topic appear under All.
Space Grotesk by Florian Karsten, SIL Open Font License 1.1 (assets/space-license.txt).

## Search and sharing

Add a short, original `description` in the article language. Optional fields are `image` (public path), `image_alt` and `last_modified_at` (ISO 8601 date for substantive revisions). Keep one translation per language per translation_key. Link sources and explain what was actually tested. The site generates the sitemap, feed, llms.txt, JSON-LD, canonical and alternate URLs during deployment.
