# ADR-0001 AI crawler policy

- Status: Accepted
- Date: 2026-11-23
- Deciders: Shauna Keating
- Related issues: #8

## Context
Meta's commercial terms changed on 2026-11-20 to allow its bots to crawl sites linked from business profiles to train AI models. The league does not want its content used for AI training. The league does want to be findable, including through AI search, and shared links must keep their previews for event promotion such as Jingle Jam.

## Decision
Allow AI search and search engines. Block anything tied to AI training. Block at two layers: robots.txt for crawlers that honor it, and a Cloudflare custom rule for crawlers that may not.

## Options considered
1. Block all AI user agents. Rejected for now because it would also remove the league from AI search answers.
2. Allow all AI user agents. Rejected because it permits training use.
3. Allow search, block training (chosen). Matches Cloudflare's managed robots.txt signal of search=yes, ai-train=no.

## Consequences
- Cloudflare custom rule "Block Meta AI crawlers" blocks user agents containing `meta-externalagent` or `meta-externalfetcher`.
- Live robots.txt disallows the Meta training and fetch agents plus the other major training crawlers. It comes from Cloudflare's managed block and a WordPress block.
- `meta-webindexer` (Meta AI search) stays allowed. `meta-externalads` is left alone because it serves Meta's ad systems.
- `facebookexternalhit` stays allowed so link previews keep working.
- `meta-externalfetcher` (user-initiated Meta AI lookups) is blocked for now and can be revisited.
- Meta says it may ignore robots.txt, so the Cloudflare rule is the control that actually enforces the block.
- Not yet tested with live requests per user agent. Recheck crawler names on Meta's crawler documentation before launch, since they change.
- The theme adds `noai, noimageai` to the robots meta tag and an `X-Robots-Tag: noai, noimageai` header (`functions.php`). These are requests that some crawlers honor, not enforcement. The Cloudflare rule stays the enforcing control.
- Theme images are served web-sized, with copyright text embedded in EXIF ("Not licensed for AI training"). Future images get the same metadata before they are added to `assets/images`.
- Glaze, Nightshade and Mist were considered and not adopted: they target artwork style mimicry rather than photo scraping, and have been bypassed.
- Open: optional Cloudflare hotlink protection; confirm CLARKSHOTS1's photo license and consent for people shown. Tracked in issue #8.
