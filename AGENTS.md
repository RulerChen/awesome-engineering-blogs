# AGENTS.md

A hand-curated reading list of engineering blog posts, papers and roadmaps.
All content is hand-written JSON in `data/`.
The build validates it and writes `public/articles.json`, which the Vue site fetches.

## Entries

When tagging a blog entry, follow `docs/tags.md`.
The vocabulary is `src/shared/tags.ts`, and the build rejects any id outside it.
Every blog entry gets exactly one `domain` from the closed set there: `other` if nothing fits, never nothing at all.

Papers carry no tags.
They carry exactly one `topic` from the closed set in `src/shared/paperTopics.ts`, which the build checks.

A post from one person's own site goes in `data/personal.json` with no `source`.

A summary is one sentence of at most 120 characters.
Say the problem the team had, then what they did about it.
No metrics, sizes, durations or counts; a tool version ("MySQL 8.0") may stay.
Write it from the full text of the post, never from the title.

Only propose a blog post that passes `docs/curation.md`.
Before writing new entries to `data/`, list the candidates to the user as plain text, one URL per line.
Whenever a reply names posts, give each one's original URL from its `url` field.
After a sweep, update the source's "Read through" date in `README.md`.

## Git and code

Never use a git worktree to edit this repo. Always edit on the `main` branch and commit directly.
Comments are at most one line, never more, only write comments when necessary.
