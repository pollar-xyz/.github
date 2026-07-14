# pollar-xyz/.github

Org-level GitHub configuration. This repo is not a product.

## profile/README.md

`profile/README.md` is what GitHub renders on top of
[github.com/pollar-xyz](https://github.com/pollar-xyz). Two rules make it work,
and both fail silently:

1. **The repo must stay public.** If it goes private, the profile page just stops
   showing the README, with no warning.
2. **Images and links must be absolute URLs.** On the org profile page, relative
   paths resolve against the org URL, not against this repo, so they 404. The chain
   logos and the Pollar logo point at `https://www.pollar.xyz/...`, which is the
   landing's `public/` folder (`pollar-web/apps/landing/public`). Moving or renaming
   those assets breaks the profile.

Keep the copy in sync with the landing hero: the chain list and the "live vs coming
soon" status live in `pollar-web/apps/landing/src/components/landing/chains.tsx`.

## Other languages

GitHub does not do language negotiation: it always renders `profile/README.md`, and
there is no locale switcher. To add Spanish or Portuguese, drop
`profile/README.es.md` / `profile/README.pt.md` next to it and link them from a
language bar at the top of every version, using **absolute** URLs:

```markdown
[English](https://github.com/pollar-xyz/.github/blob/main/profile/README.md) ·
[Español](https://github.com/pollar-xyz/.github/blob/main/profile/README.es.md) ·
[Português](https://github.com/pollar-xyz/.github/blob/main/profile/README.pt.md)
```

Only `README.md` shows on the org page; the translations are reachable through that
bar.
