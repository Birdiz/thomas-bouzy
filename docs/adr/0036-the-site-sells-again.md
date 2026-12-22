# 36. The site sells again, and the field study leaves it

- Status: accepted, implemented 2026-12-22
- Date: 2026-12-22
- Supersedes [ADR 34](0034-the-catalogue-hidden-behind-a-field-study.md) and
  [ADR 35](0035-the-field-study-is-the-whole-site.md)

## Context

Since 27 November the site served one page, the field study, with everything
about Thomas and his Offers set aside behind `OFFERS_PUBLISHED`. The owner wants
the site back as it was before, with nothing left of the study.

## Decision

**The site goes back to what it was before ADR 34.** The home page, About, the
English pages, the Offers, the Workshops, the Partners and public-sector pages
and the prices return with the same words. The decisions ADR 34 and 35 had
suspended or amended (ADR 17, 27, 28, 29, 31) apply again as written.

**The study is removed, not hidden.** Its page, its form, its content, its Open
Graph card and its tests are deleted, and so is the switch: with nothing to
hide, `OFFERS_PUBLISHED` would only be a way to take the site down by mistake.
Git history keeps the code.

## Consequences

- No request leaves the origin any more, on any page: the CSP's `connect-src`
  is `'self'` again.
- The build and the server read neither `OFFERS_PUBLISHED` nor
  `PUBLIC_SURVEY_API_ORIGIN`. Either can be removed from the service.
- The redirects were 302s sent with `no-store`, so no browser remembers them and
  the old addresses answer at once.
- `/enquete/` may have been shared or printed, so it redirects to the top of the
  home page, as one more shortcut of ADR 29, rather than answering a 404.
- The home pages' sitemap dates move to the day of the return.
