---
name: design-taste-frontend
description: "Design, build or critique distinctive websites, landing pages, product pages, portfolios and web dashboards. Use for new frontend work, redesigns or generic AI-looking UI."
---

# Taste Skill (loader)

The full skill is large, so it is fetched only when needed, at a pinned commit.

```sh
d="$HOME/.cache/skills/taste-skill-bada7b7"
if [ ! -d "$d/.git" ]; then git init -q "$d" && git -C "$d" fetch -q --depth 1 https://github.com/Leonxlnx/taste-skill bada7b70eb0c0f0d59ebfeac5c3022d54646b0eb && git -C "$d" checkout -q FETCH_HEAD; fi
echo "$d"
```

Then read `<printed dir>/skills/taste-skill/SKILL.md` and follow it; `<skill>` in that file means `<printed dir>/skills/taste-skill`. Do not register the hooks in its frontmatter. If the fetch fails, say so and continue with the other design skills.
