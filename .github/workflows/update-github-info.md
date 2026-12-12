---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
tools:
  edit:
  web-fetch:
  github:
    toolsets: [repos]
network:
  allowed:
    - github.com
    - github.blog
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` from the repository before making changes.

Use web-fetch for external public guidance and these official sources:
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/

Use GitHub repository API tools to read repository guidance or reference files.
Do not use the terminal, CLI, or sandboxed commands to read those files.

Update `site/content/github-info.md` with concise, practical updates for readers.
Include source context whenever content comes from the GitHub Blog or GitHub
Changelog.

Open a pull request for Mona to review, with a title that mentions Mona or GitHub
Info. Do not write directly to `main`; use `safe-outputs` with
`create-pull-request`.
