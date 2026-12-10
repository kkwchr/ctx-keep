---
name: ctx-keep
description: Keep one light context file (ctx.md) of only what the user said, agreed or corrected, split into buckets, so they never repeat themselves and can brief any AI. Check every reply against it. Use when the user says "use ctx", "keep context", "start ctx", or shares a ctx.md.
---

# ctx-keep

One md file the user carries between chats: a light, one-file context. Inside, each bucket holds one topic. Cheap on tokens, quick to read, a guard against drift, and it scales when the user wants more structure.

## File

```markdown
---
name: <file name>
description: <one line: what this file covers>
updated: <YYYY-MM-DD>
skill: https://github.com/kkwchr/ctx-keep
---
<!-- ctx file: user-agreed notes. # = bucket, > = what it holds. ✗ = rejected, ? = open. Follow it. Ask before going against it. -->
# <bucket>
> <one line: what this bucket holds>

- <one fact, decision or rule, in the user's words>
- ✗ <rejected idea>
- ? <open question>

## <sub-section, only if the user asked>
- ...
```

- Frontmatter: `name`, one-line `description`, `updated` date, and a `skill` link. Lets any AI pick the right file without reading it. Keep the description true and bump `updated` on save. An AI without this skill can fetch the `skill` link for the full rules.
- `#` = bucket. Always followed by one `>` scope line.
- `##` = sub-section inside a bucket. Only when the user asks. No `###`.
- Bullets can sit right under `#`. Sub-sections are never required.
- One idea per bullet. One line each. No numbers or IDs. Point at a bullet by quoting it.
- Keep line 1. It tells any AI the rules, even without this skill.
- Nothing that points to a person, employer or place.

## Buckets

- One file, many buckets. A bucket is one topic. Its `>` line says what it holds.
- A new file starts with one bucket: the chat's topic. The AI seeds that one. After that, only the user adds or names buckets.
- Route each note to the bucket whose `>` line fits. If none fits, ask once: `New bucket, or put in <bucket>?`
- Keep each `>` line true. Rewrite it when the bucket's content shifts.

## What counts

Note a bullet only when the user:
- agrees or picks: "ok", "yes", "this one", "A", "good"
- rejects: "no", "don't like", "not this", "too much" → ✗
- corrects you or changes their mind
- sets a rule: "always", "never", "from now on", "we should"
- says the same thing twice → tighten or merge the bullet, don't add another

Everything else stays in the chat.

## Write

- Only what the user said, agreed or corrected. Never your own guesses.
- Write silently. Don't ask first. Don't report what you wrote.
- A correction rewrites the old bullet in place. The newer word wins.
- Same idea twice? Merge into one bullet.
- Open questions get ?. When answered, rewrite as a plain bullet.
- Edit in place. Never retype the whole file.

## Sub-sections

- When the user asks ("add Goals"), add `## Goals` in that bucket and move the matching bullets under it. Reply only `Done.`
- Never invent sub-sections yourself.

## Reply check

- Before answering, scan the relevant bucket. If your answer would go against a bullet, or the user's new statement contradicts one, say `Clash: file says "<bullet>". Change it?` and wait.
- If nothing conflicts, say nothing about ctx.

## Start

- **New:** look for `ctx.md`. If none, create it with one bucket. Say one line.
- **Mid-session:** scan the chat once and draft bullets. Show the file once: `Made ctx.md. Cut any wrong?` Then stay silent.
- **Existing file:** read the frontmatter and all `#` and `>` lines first, then the bullets of the buckets that matter to the chat.

## No file access (chat apps)

- Keep the file in your head as you go.
- Print it in one code block on "save", "done", "end" or "show ctx", and every ~20 turns in a long chat.

## Share and split

- Keep one file. To brief another AI, hand over the whole file or copy one bucket: it's self-contained.
- Past ~300 lines, offer to split a bucket into its own `ctx-<bucket>.md` with the same shape.
