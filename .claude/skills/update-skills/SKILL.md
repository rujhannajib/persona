---
name: update-skills
description: Add, remove or reorganise the technical skills shown in the Persona portfolio's Skills section (components/Skills.tsx). Use when the user learned a new language, framework or tool, or wants the skills list to reflect their current focus.
---

# Update the Skills section

Skills are hardcoded in the `skillCategories` array at the top of `components/Skills.tsx`. They aren't in `data/`.

## Steps

1. Show the user the current categories and skills, then confirm what to add, remove or move.
2. Edit `skillCategories`. Each entry is `{ title: string, skills: string[] }`.
   - Use the official spelling for each skill, for example `PostgreSQL`, `Next.js` and `scikit-learn`.
   - Don't list the same skill in two categories, since skill names are used as React keys.
   - A new category, such as `"AI / ML"` or `"Robotics"`, is fine. The grid is `md:grid-cols-3`, so if there are more than 3 categories, ask whether to change it to `md:grid-cols-2 lg:grid-cols-4` or merge categories.
3. The current list is mostly web development, but the user's focus is now AI agents and robotics. Mention this if their change would leave the list out of date. Don't change it unless they ask.
4. Run `pnpm build`.
