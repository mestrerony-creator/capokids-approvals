# Capokids Approvals (public review page)

Public, phone-friendly copy of the Capokids social-post approvals page.

**Do not treat this repo as the source of truth.** Drafts live in `/workspace/approvals/posts.json` on the bot box. Republish with:

```
/workspace/approvals/publish_web.sh
```

Already-hosted videos are linked from the existing `capokids-buffer-media*` jsDelivr URLs (pinned to a commit SHA). Only media that is not already hosted is stored in this repo, and it is served from GitHub Pages (not jsDelivr — this tree is over jsDelivr's 50 MB package limit).

Decisions made on the page stay in the visitor's browser (`localStorage`) and as optional downloaded text files. They are not written back here. Rony sends the shared/copied decision list in chat so the bot can update `posts.json`.
