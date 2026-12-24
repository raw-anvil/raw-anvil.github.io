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

## Topics

Set `topic:` to one of `backend`, `commerce`, `automation`, `ai`, or `tools`. Use the same key for each translation. Labels come from `_data/topics.yml`. Link directly to a filtered board with a URL like `/ko/#backend`.
