# Handoff: pmphealthcare.ca

Update this at the end of every session. Keep it under one screen. Newest first. No patient
detail, no keys, no account ids (this repo is public).

## Where things stand

- Site is live from `main` on GitHub Pages. No staging.
- Last changes on `main` (from git log): real `SECURITY.md` policy replaced the template; SEO,
  accessibility and speed pass (external images, structured data, sitemap); WebP images; photo
  service cards and a mobile hero fix; booking form connected to the live portal intake
  (`web-request`); privacy page with consent wording; contact email changed to `clinic@`.
- 2026-11-30, on the branch: hero headline capped at 4.2rem (was 5.6rem) so the buttons and trust
  bar sit above the fold at 1440x900; removed the "Headshot goes here" label that showed on the
  live page. Phone layout unchanged. Checked in a headless browser at 1440 and 390 wide.
- `CLAUDE.md` and this file were added on branch `claude/dreamy-planck-9m88vg`. Not merged until
  Paul says so.

## Open items

The repo doesn't track these. The Launch board in Notion "PMP Operator" is the source of truth.
Nothing is recorded here yet, so add a line when you leave something half done:

- Your Nurse Practitioner section still shows an empty navy box where a headshot belongs. It needs
  a real photo from Paul (WebP, 4:5, under about 80 KB). Don't use a stock photo.
- Comparison table figures (walk-in "1-3 hours", virtual platforms "$50-$100", "within 3 days",
  "30-45 min") aren't sourced in the repo. Paul to confirm they are still true.
- The medication-review card photo is very dark and reads as empty. A lighter image would help.

## Decisions to remember

- Nurse Practitioner-led wording only. No opening date on public pages.
- The booking form depends on the Supabase function `web-request`. Don't rename it or change the
  fields without checking the portal project too.

## Handoff note for the next session

Format to follow when you finish:

```
Date:
What I changed (file, one line each):
What I checked (page loaded, phone width, form submit, links):
What I did not check:
Left half done / next step:
```

## Not known from the repo

Whether the sitemap dates are current, whether Search Console shows errors, and whether the
booking form was last tested after the portal auth change. Check before claiming any of them.
