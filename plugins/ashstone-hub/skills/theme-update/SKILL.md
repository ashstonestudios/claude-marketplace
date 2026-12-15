---
name: theme-update
description: Use when asked to prepare, release or publish an update of one of our Shopify themes, to build the theme archive for Shopify, or when the Theme Store accepted or returned an update ("prepare the theme update", "build the archive", "the update was accepted", "подготовь обновление темы", "собери архив темы", "Shopify принял обновление темы"). Says which Ashstone Hub skill to read and follow. Not for a new theme's first submission.
---

# Theme update

The instructions live in Ashstone Hub, so they are always the current ones. This skill only says which to read.

| The task | Hub skill |
|---|---|
| Prepare an update, build the archive for Shopify, build it again after remarks | `prepare-theme-update` |
| The Theme Store accepted the update: publish the release | `publish-theme-update` |

1. Find the skill by its name with `list-agent-skills` (`query`: the name) and read it in full with `get-agent-skill`.
2. Follow it step by step. Where a copy of it in the project says something else, the Hub's text wins.

No Hub tools in the session, or the skill is not found: say so and stop. Do not prepare, upload or publish an update from
memory.
