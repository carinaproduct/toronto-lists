# Toronto tech events: handoff for agents

Everything another bot or assistant needs to work on this repository. Read it before changing anything. Owner: Carina (@carinaproduct on X), who works in product and marketing at 8090, an AI software company.

## What this is

Carina posts a weekly thread on X every **Monday at 2:00 PM ET** listing in-person Toronto (GTA) tech events for that week, Monday to Sunday. It is modelled on Michelle Fang's weekly SF events lists. This repository holds:

1. **A public submission form** where organizers send their events.
2. **A curated events list** built every Monday from Luma, Eventbrite, Meetup and a few hand-checked sites.
3. **The tools that turn both into a thread draft** for Carina to approve and post.

## Weekly flow

| When (Toronto time) | Who | What |
|---|---|---|
| Monday 8:39 AM | Claude scheduled task "Toronto events refresh" | Collects candidates, reviews new ones, updates `events/events.json`, republishes the events page, pushes a `weekly-refresh-<date>` branch for Carina to merge |
| Monday, before 11 AM | Carina | Merges the refresh branch into `main` |
| Monday 11 AM | Carina's Grok bot ("Chief Of Content") | Reads `events/events.json` from `main` plus this week's form submissions and drafts the thread (`events/GROKBOT.md`) |
| Monday 2 PM | Carina | Approves and posts on X |

## Live pieces

| Piece | Where |
|---|---|
| Submission form (shared on X) | https://toronto-lists-dun.vercel.app |
| Thank-you page | https://toronto-lists-dun.vercel.app/thanks |
| Admin list builder | https://toronto-lists-dun.vercel.app/admin (needs `ADMIN_TOKEN`) |
| Events page (all curated events, filterable) | https://claude.ai/artifact/NT9MzP2UpMuBosMkeSwMwF (private to Carina) |
| Curated list, machine-readable | https://raw.githubusercontent.com/carinaproduct/toronto-lists/main/events/events.json (public) |
| Hosting | Vercel, team **SocialDash** (`social-dash`), project **toronto-lists**. Production deploys from `main` |
| Storage | Vercel Blob store `toronto-lists-blob`, **private** access |
| Repository | github.com/carinaproduct/toronto-lists. **Public**: everything committed here is visible to anyone |

Use `toronto-lists-dun.vercel.app` in posts. The other Vercel domain (`toronto-lists-social-dash.vercel.app`) sits behind Vercel's login.

## Repository map

```
public/            static pages served at the site root (Vercel outputDirectory)
  index.html       the submission form, with Open Graph / X card tags
  thanks.html      confirmation page
  admin.html       private list builder: loads a week's submissions, drafts a thread
  styles.css       shared styles
  og.jpg           wide link preview (2400x1260), used by iMessage, LinkedIn, Slack
  og-square.jpg    square link preview (800x800), used by X's compact "summary" card
api/
  submit.js        POST /api/submit: validates and stores one submission as a private blob
  submissions.js   GET /api/submissions?from=&to=: lists submissions (token required)
lib/
  submission.js    shared validation (Toronto timezone, field limits, URL checks)
events/            the weekly curation pipeline (Python 3 standard library only)
  collect.py       pulls raw candidates from all sources into candidates.json
  review.py        shows only new candidates; --apply records keep/pick decisions
  build_page.py    builds toronto-tech-events.html from events.json + page_template.html
  events.json      the curated list (source of truth for the thread)
  reviewed.json    candidate keys already reviewed and left out
  submitted.json   Builder Sundays dates already sent to the form
  luma_calendars.txt / meetup_groups.txt   communities checked every run
  companies.md     Carina's company and community watch-list
  README.md        step-by-step weekly refresh
  GROKBOT.md       instructions and data contract for the Grok bot
vercel.json        outputDirectory "public", cleanUrls
```

`events/candidates.json` and `events/toronto-tech-events.html` are generated and git-ignored.

## Data

**Form submission** (one private blob at `submissions/<eventDate>/<timestamp>-<id>.json`):
`id, submittedAt, contact, eventDate (YYYY-MM-DD), eventName, registrationLink, handles, feedback`.
`contact` (email or X handle) and `feedback` are **private**. Never post them or commit them.
The form also has a hidden `website` field that people never see. It traps spam bots: a submission with `website` filled in is silently discarded and never stored. There is no description field.
The same event can be submitted more than once, sometimes under different names. Treat submissions with the same `eventDate` and the same link (ignoring query strings) as one event; `/admin` merges them and shows "Submitted N times". Builder Sundays has one submission per Sunday on purpose.

**`GET /api/submissions?from=YYYY-MM-DD&to=YYYY-MM-DD`** with `Authorization: Bearer <token>`:
- `ADMIN_TOKEN` returns full submissions. It is for Carina and `/admin` only.
- `BOT_TOKEN` returns only `id, eventDate, eventName, registrationLink, handles`. Give this one to bots.
- No or wrong token returns 401.

**Curated event** (`events/events.json`, a list sorted by date):
`key` (dedupe key: canonical URL, `eventbrite:<id>`, or the URL plus `#date` for Builder Sundays), `date`, `time` (e.g. `5:30 PM`, Toronto time), `name`, `venue`, `url`, `x_handles` (list, no @), `category` (AI, startups, VC, dev, product, data, design, other-tech), `pick` (true = worth featuring), `why` (one sentence; mentions sold out, approval or waitlist when relevant), `price`, `sources`.

## Curation rules

Keep: in person, in the GTA, tech-relevant, open to the public.
Drop: pure socials, fitness and arts; student-only or recruiting-only events; generic paid "networking" series (Startup Valley, Nomad Global Hub, Startup Ascent, Astra Tech Hub and similar); courses, webinars and resellers; anything online.
Pick (`pick: true`): substantive talks, strong hosts, or good founder, VC or AI networking. Carina favours events **hosted by known tech companies** (a recognizable host usually means a better room) and anything about go-to-market, product or AI. Generic mixers are `false`.
Builder Sundays at Shopify is always on the list.

## Thread format and voice

Post 1:
```
toronto tech events this week 🍁🧵

<2-3 standout events, lowercase, comma-separated> + <N> more

hosting something next week? submit it: toronto-lists-dun.vercel.app/?v=4
```
Then one post per event in date order: `Mon Oct 26, 5:30 PM` / event name / venue if public / `by @handle @handle` / link without `https://`.

- Every post under 280 characters. 10 to 15 events.
- Lowercase in the first post is fine. Plain hyphens, **no em-dashes**, no hashtags, no closing post.
- Tag only handles that came from the data or an organizer's own page. Never guess a handle.
- Mark approval-only events "(request to join)" and full ones "(waitlist)". Skip sold-out events unless Carina asks for them.
- Lead the opener with events people can actually attend, not waitlisted ones.
- Carina approves every draft. Never post on her behalf.

**Link previews:** X caches each URL's preview for about a week. After changing `og.jpg` or `og-square.jpg`, bump the version in the posted link (`?v=4` is current, so use `?v=5` next) and give Carina the new number.

## Sources and how to reach them

| Source | How | Notes |
|---|---|---|
| Luma | `api.lu.ma/discover/get-paginated-events?latitude=43.6532&longitude=-79.3832` (paginate), calendar items via `api.lu.ma/calendar/get-items?calendar_api_id=cal-...&period=future`, one event via `api.lu.ma/url?url=<slug>` | No login. The search API needs a signed-in user, so it isn't used. The location feed plus the watched calendars found 96% of hand-researched events |
| Eventbrite | `https://www.eventbrite.ca/d/canada--toronto/<keyword>/?page=N`, data in `window.__SERVER_DATA__` | Very noisy; most results are not tech |
| Meetup | `POST https://www.meetup.com/gql2` (`eventSearch` with a non-empty `query`; `groupByUrlname` for watched groups) | **Off by default.** Meetup has refused every automated request since Nov 2026, so `collect.py` skips it unless run with `--meetup`. Don't try to get around the block (for example by faking a browser). The approved route is Meetup's official API, which needs a Meetup Pro key. Until then, check key groups in `meetup_groups.txt` by hand when it matters |
| Builder Sundays | `https://buildersundays.ca/products/toronto.json`, dates in `body_html` | Toronto: Shopify, 620 King St W, 10th floor, 12-5 PM. Spots release Wednesdays 12 PM ET |
| Checked by hand | brainstation.io/events, eventstoronto.ca, marsdd.com/events, cohere.com/events, plus a web search | The collector can't reach these |

## Access and secrets

- Environment variables in Vercel (names only; never print, commit or post values): `ADMIN_TOKEN`, `BOT_TOKEN`, `BLOB_READ_WRITE_TOKEN`.
- To rotate a token: change it in Vercel → Settings → Environment Variables, then redeploy production. Rotating `BOT_TOKEN` means updating the Grok bot's secret too.
- The repository is public. Never commit tokens, submitter contact details or feedback.

## Working conventions

- Work on a branch and open a pull request into `main`; Vercel deploys `main` to production.
- The weekly refresh only touches `events/`.
- Test the form and API locally before shipping changes to `api/` or `lib/`.
- Use Toronto time (America/Toronto) for every date.

## Known issues (as of Nov 30, 2026)

1. **The scheduled refresh can't push to GitHub.** The Claude scheduled task was created without this repository attached, so its pushes are refused. It still updates the events page, but its changes to `events.json` don't reach `main`. The Nov 30 refresh was copied into `main` by hand from the events page; earlier November runs were lost. Fix: recreate the scheduled task in claude.ai with `carinaproduct/toronto-lists` selected as a repository and with push access.
2. **Meetup blocks automated requests** (403), so the collector skips it. Meetup-only events are missing unless checked by hand or until there's an official API key.
3. **Late-window coverage is thin.** Events more than four weeks out are often not posted yet, so each Monday adds a lot.
