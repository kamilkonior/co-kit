---
title: co-dev
description: Stay sane working with coding agents.
---

# Stay sane working with coding agents.

Working with an agent on real software shouldn't bury you in plausible output dumps, erode your grip on the codebase, or turn engineering into sifting through changes you barely recognize. Demos optimize for spectacle; real engineering still leaves you accountable for what ships.

**`co-dev`** turns the agent back into genuine leverage — one mode at a time, switching only when you agree — so the agent does the legwork while your understanding, confidence, and craft grow with the work.

```bash
npx skills add kamilkonior/co-kit --skill co-dev
```

Works with Claude Code, Codex, Antigravity, Cursor, and any agent supporting `SKILL.md`. No extra runtime.

## Articles

{% assign ordered_posts = site.posts | reverse %}
<ul class="post-list">
{% for post in ordered_posts %}
  <li>
    <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span>
    {% if post.description %}
      <p class="post-desc">{{ post.description }}</p>
    {% endif %}
  </li>
{% endfor %}
</ul>

Looking for the full command reference? See the **[co-dev guide](co-dev.html)** or browse the source on **[GitHub](https://github.com/kamilkonior/co-kit)**.
