---
name: add-experience
description: Add or update a work or education entry in the Persona portfolio's experience timeline (data/timeline.ts), shown in the About section. Use when the user has a new job, internship, role, promotion or degree, or wants to edit or end an existing one.
---

# Add an experience to the timeline

The timeline lives in `data/timeline.ts` and is rendered by `components/About.tsx` in array order, newest first.

## 1. Gather the details

Ask for anything missing:
- Organisation (`title`), for example `"DHL IT Services"`
- Role, for example `"Associate Software Engineer Analyst"`
- Period, for example `"Oct 2026 - Present"`, `"Jul 2026 - Oct 2026"` or `"Summer 2025"`
- One or two sentences on what they did or achieved. Keep it concrete and in past tense for finished roles. Don't invent metrics or claims.
- Type: `"work"` or `"education"`

## 2. Edit `data/timeline.ts`

- Insert the new entry at the **top** of the `timeline` array, unless it's older than existing entries. In that case, place it in date order.
- Icon: `Briefcase` for work, `GraduationCap` for education. Both are already imported from `lucide-react`. If you need another icon, add it to the import.
- If the new role replaces a current one, change that entry's `"... - Present"` to an end date. Ask for the date if you don't know it.

```ts
  {
    type: "work",
    icon: Briefcase,
    title: "Company",
    role: "Role",
    period: "Mon YYYY - Present",
    description: "What you did, in one or two sentences.",
  },
```

## 3. Check related content

- The intro paragraph in `components/About.tsx` names the current job, for example "Associate Software Engineer Analyst at DHL". If the current role changed, ask whether to update it.
- `components/Hero.tsx` may also mention the role. Check it and ask before you change it.
- If the user wants to write about the experience, offer the `add-blog-post` skill. The MARA internship has both a timeline entry and a post.

## 4. Verify

Run `pnpm build`.
