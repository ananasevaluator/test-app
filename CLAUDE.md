# Test App — context for Claude

## What this is

A tiny one-page web app built as a quick test run during the Teach with Claude workshop. Single `index.html` with a button and a small JS snippet that cycles through canned messages on click. No build step, no dependencies.

## Tech stack

Plain HTML + CSS + JavaScript. One file.

## How to run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Current state

- ✅ Button cycles through 5 messages.
- ❌ Nothing else. This is a smoke test for the workshop deploy flow.

## Open todos / next-step suggestion

This was a test run — no real product goal. Sensible next steps if the teacher wants to actually use it: replace the messages with something content-specific (vocabulary terms, quiz prompts, etc.), or rebuild as a focused learning app.

## API key situation

This project doesn't call AI at runtime, so no key is needed in production.

## For future Claude sessions

You are likely running on the teacher's own computer. They want to continue building this project. Steps:

1. Run `git --version` and `python3 --version`. If anything is missing, walk the teacher through installing it (links: git-scm.com, python.org).
2. Try opening `index.html` in a browser, or run `python3 -m http.server 8000`. Fix any errors you see.
3. Ask the teacher what they want to do. Common cases: turn this into a real learning app, add a feature, or get the live site working again. For deploy: if the Vercel GitHub App is installed on their account, `git push` triggers an auto-redeploy. Otherwise, `vercel --prod` from this directory redeploys manually.

## Attribution

Built during the Teach with Claude workshop by Daniela Ganelin (https://diganelin.github.io/, https://github.com/diganelin/teach-with-claude).
