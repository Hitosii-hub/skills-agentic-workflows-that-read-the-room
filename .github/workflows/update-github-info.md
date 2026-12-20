---
name: update-github-info
description: Propose practical, sourced updates to the GitHub Info page from GitHub Blog, Changelog, and Awesome Copilot workflows for Mona to review.
intent: Keep Mona's GitHub Info page current with practical, sourced updates from GitHub Blog, Changelog, and Awesome Copilot workflows.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: update-github-info" in:body'
permissions:
  contents: read
tools:
  edit: true
  web-fetch: {}
network:
  allowed:
    - defaults
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    reviewers: [mona]
    draft: false
    max: 1
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch
https://github.blog/latest/, https://github.blog/changelog/, and
https://awesome-copilot.github.com/workflows/ with `web-fetch`. If a required
file or source cannot be read, report the task incomplete rather than guessing.

Select up to three recent, reliable updates or useful workflows that provide
practical GitHub guidance for developers. Add or refresh a
`## Recent GitHub updates` section in `site/content/github-info.md`; preserve its
existing themes and keep summaries short and practical. Link every update to
its original GitHub Blog, Changelog, or Awesome Copilot workflow source. Do not
invent details or include an item that does not materially improve the page.

Create one non-draft pull request for Mona to review, summarizing the changes
and linking the sources. The configured safe output is the only write path;
never write directly to the default branch or change any other file. If there
are no worthwhile updates or the page needs no change, call `noop` with a brief
reason. An existing open pull request for this workflow should prevent creating
another one.
