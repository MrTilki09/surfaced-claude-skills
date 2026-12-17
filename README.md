<div align="center">

# Surfaced Skills: live tech & AI news for Claude Code and AI agents

**Two free [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) (`SKILL.md`) that let Claude, or any agent that reads skills, answer
"what's trending in tech and AI right now?" with real, ranked, linked stories instead of out-of-date memory.**

![Claude Code skill](https://img.shields.io/badge/Claude_Code-skill-D97757)
![Agent Skills](https://img.shields.io/badge/Agent_Skills-SKILL.md-blue)
![Python 3](https://img.shields.io/badge/Python_3-standard_library_only-3776AB)
![No API key](https://img.shields.io/badge/API_key-not_needed-success)

[**Install**](#install-in-30-seconds) ·
[**The skills**](#the-two-skills) ·
[**Example questions**](#what-you-can-ask) ·
[**Surfaced website**](https://surfaced.com.tr)

</div>

> **This repository is a skill pack.** The [`skills/`](skills/) folder holds two ready-to-use skills for
> Claude Code and other agents. They're powered by [Surfaced](https://surfaced.com.tr), a tech news
> aggregator that reads 550+ sources every hour (its app is described [further down](#about-surfaced)).
> Surfaced's own source code is private; the skills are free and open to use.

## Install in 30 seconds

**Claude Code** (personal skills, available in every project):

```bash
git clone https://github.com/MrTilki09/surfaced-claude-skills.git
cp -r surfaced-claude-skills/skills/surfaced-tech-pool ~/.claude/skills/
cp -r surfaced-claude-skills/skills/tech-trend-radar ~/.claude/skills/
```

```powershell
# Windows (PowerShell)
git clone https://github.com/MrTilki09/surfaced-claude-skills.git
Copy-Item -Recurse surfaced-claude-skills\skills\surfaced-tech-pool "$HOME\.claude\skills\"
Copy-Item -Recurse surfaced-claude-skills\skills\tech-trend-radar "$HOME\.claude\skills\"
```

For one project only, copy the folders into that project's `.claude/skills/` instead. Then ask Claude
**"what's trending in AI today?"** and the skill loads by itself.

**Other agents:** any agent that supports the `SKILL.md` format can use the folders as they are. Each skill
is a `SKILL.md` with instructions, a Python script and reference notes. Agents that can't run scripts can
follow `tech-trend-radar/reference/sources.md` by hand.

**Requirements:** Python 3 (standard library only, nothing to `pip install`) and internet access. No API
key, no account, read-only requests.

## The two skills

| Skill | Where the news comes from | Best for |
| --- | --- | --- |
| [**`surfaced-tech-pool`**](skills/surfaced-tech-pool/) | The Surfaced pool: 550+ sources, collected every hour, duplicates merged and ranked | The deepest coverage, with 30 days of history |
| [**`tech-trend-radar`**](skills/tech-trend-radar/) | ~40 company newsrooms and tech outlets, Techmeme, Google News, Product Hunt and Hacker News, read live | Working fully on its own, with no service in between |

Install one or both. They answer the same questions; `surfaced-tech-pool` is faster and covers more
outlets, `tech-trend-radar` builds its ranking from scratch each time (about 5 seconds a run) and lets
you add your own feeds in `reference/sources.json`.

## What you can ask

| You ask | The skill gives you |
| --- | --- |
| "What's trending in AI today?" | The top stories of the last 24 hours, ranked, each with its sources |
| "What did NVIDIA do this week?" | Every story about one company |
| "Is this a big story? Who reported it first?" | How many outlets covered it, and the links to each |
| "What's taking off right now?" | Stories gaining coverage fastest |
| "Anything new since this morning?" | Only what appeared since you last checked |
| "Give me a CSV of this week's AI news." | A file you can open in a spreadsheet |

Answers come only from the sources, with links. The skills tell the agent never to fill gaps with news
from memory. English and Turkish news are both supported.

You can also run the scripts yourself:

```bash
python skills/surfaced-tech-pool/scripts/surfaced.py trending --category AI --window 24h --top 10
python skills/tech-trend-radar/scripts/radar.py trending --category AI
```

---

# About Surfaced

**Tech news, surfaced.** Every hour, Surfaced reads 550+ tech and AI news sources, merges the same story
from every outlet into one, and ranks what's actually trending. It's the service behind
`surfaced-tech-pool`, and it's also a free website and app:
[**website**](https://surfaced.com.tr) ·
[**live ranking**](https://surfaced.com.tr/pool) ·
[**iPhone app**](https://apps.apple.com/app/surfaced/id6835483334) ·
[**Android app**](https://play.google.com/store/apps/details?id=tr.com.developerfox.trendfeed)

![Surfaced landing page](images/landing.png)

## Why Surfaced exists

Keeping up with tech and AI means opening dozens of sites every day: company newsrooms, tech media,
Hacker News, Product Hunt, GitHub. The same launch shows up ten times with ten different headlines, and
it's hard to tell a big story from noise.

Surfaced does that legwork for you:

- **One story, one card.** When TechCrunch, The Verge and Hacker News cover the same thing, you see it
  once, marked "on 3 sources", with links to every outlet.
- **Ranked by what's actually trending.** Engagement, how many publishers picked it up, whether it's an
  official launch, and how fresh it is.
- **Built for tech.** Politics, sports and celebrity news are left out by default. Jump straight to AI,
  Launches, Official newsrooms, Show HN, GitHub, Hardware, Mobile, Security, Startups or Türkiye.
- **News in 8 languages.** English, Turkish, German, French, Dutch, Japanese, Korean and Chinese sources.
  Pick the languages you want in settings or at sign-up. The app and site themselves are in English and Turkish.
- **Always credited.** Headlines and excerpts belong to their publishers. Every story links to the
  original article.

## Features

### Website: [surfaced.com.tr](https://surfaced.com.tr)

| | |
| --- | --- |
| **Trending now** | The biggest stories of the last 24 hours, at a glance. |
| **All stories** | The full ranked list. Filter by category, tag, company, language, source and time window (6 h to 30 days). Sort by trending, newest or number of sources. |
| **Quick views** | AI · Launches · Official · Show HN · GitHub · Hardware · Mobile · Security · Startups · Türkiye |
| **GitHub quick view** | Trending repositories with their description, language and stars. |
| **Free account** | Save stories and turn them into ready-to-post drafts for X, LinkedIn or a blog, in English or Turkish. Sign in with email or Google. |

### App: Surfaced for [iPhone](https://apps.apple.com/app/surfaced/id6835483334) and [Android](https://play.google.com/store/apps/details?id=tr.com.developerfox.trendfeed)

- **For you, Trending and Latest** feeds, plus "new stories" alerts when the ranking refreshes.
- **Follow** categories, companies and tags. Stories you've already read sink.
- **Discover and search** across the last 30 days.
- **React, comment and save.** Report and block tools keep the comments civil.
- **Choose your news languages**: any mix of the 8 supported languages.
- **Push notifications and emails** in your language (English or Turkish).

## How it works

```
     550+ sources                         Surfaced                                you
 ───────────────────     ┌──────────────────────────────────────────┐     ─────────────────
 Company newsrooms       │  Worker (every hour)                     │
 (OpenAI, Google,        │   1. Collect   new items from every feed │
  Apple, NVIDIA,    ───▶ │   2. Clean     canonical URLs, titles    │
  Microsoft…)            │   3. Merge     same story → one topic    │
 Tech & AI media         │   4. Label     category, tags, language  │
 Hacker News, Lobsters   │   5. Rank      score × freshness         │
 Product Hunt, GitHub    │                     │                    │
 Hugging Face, Dev.to    │                     ▼                    │
 Mastodon, Lemmy         │               PostgreSQL                 │
 Google Trends           │                     │                    │
 Turkish tech media      │                     ▼                    │      website
                         │  Web app + JSON API  ────────────────────┼────▶ iOS & Android
                         └──────────────────────────────────────────┘      email & push
```

### 1. Collect

Every hour a background worker reads every enabled source: RSS and Atom feeds, plus the public APIs of
Hacker News, GitHub, Hugging Face, Dev.to, Mastodon, Lemmy, Wikipedia and Google Trends. Only official
feeds and public APIs are used, with no scraping of sites that don't allow it. One failing source never
breaks a run. It's recorded and skipped, and everything else still comes in.

### 2. Clean

Each article gets a canonical URL (tracking parameters, `www.` and trailing slashes removed) and a
normalized title (lowercased with Turkish rules, accents folded). It keeps its real **publish date**,
**language**, **tags** and, where the publisher allows it, its image and excerpt.

Tags come from everything the feed says about an article: RSS categories, `dc:subject`, media keywords,
the section in the article URL and more. They're then normalized across spellings and languages, so
`Artificial Intelligence`, `yapay zekâ` and `cs.AI` all become `ai`.

### 3. Merge

New articles join an existing topic when they share a URL, or when their titles are similar enough
(trigram similarity) to a topic from the last 72 hours. Otherwise they start a new topic. That's how
"OpenAI launches X" from five outlets becomes a single story "on 5 sources".

### 4. Label

A bilingual keyword classifier gives each topic one main category: AI, Startups, Mobile, Hardware,
Gaming, Security, Software, Science & Space, Auto & EV, Aviation & Defense or Social & Media. Non-tech
categories (Politics, Sports, Entertainment…) are kept out of the tech views. Feed tags count most,
then the title, then the summary.

### 5. Rank

```
score = (engagement + cross-source bonus + keyword boost + launch boost) × freshness
```

| Part | What it means |
| --- | --- |
| **Engagement** | How the story performs within its own source (Hacker News points, trend traffic, stars…), weighted per source |
| **Cross-source bonus** | More publishers covering it means a higher score |
| **Keyword boost** | Stories about the subjects Surfaced focuses on (AI, LLMs, startups…) |
| **Launch boost** | Product launches and official announcements |
| **Freshness** | The score halves every 24 hours after the story was **published**, so an old article found late doesn't count as new |

Every part is stored, so the ranking can always be explained.

## Tech stack

| Layer | Choice |
| --- | --- |
| Language | TypeScript, end to end |
| Web | Next.js (App Router), React, Tailwind CSS, shadcn/ui |
| Data | PostgreSQL with `pg_trgm`, Drizzle ORM |
| Background jobs | A Node.js worker with cron scheduling. Postgres doubles as the job queue (`FOR UPDATE SKIP LOCKED`), so there's no extra queue service |
| Mobile | Expo / React Native app on a versioned JSON API |
| Auth | Email + password with confirmation links, Sign in with Google, Sign in with Apple |
| Infrastructure | Docker Compose on a single VPS, images built by GitHub Actions, Cloudflare in front |
| Quality | Vitest unit tests on recorded fixtures (no network), ESLint, strict TypeScript |

A few design decisions:

- **One small server.** Web app, worker and database run as containers on one VPS. Postgres handles
  storage, search (trigram similarity) and the job queue.
- **The web app never collects.** It reads data and queues jobs. All heavy work happens in the worker,
  so the site stays fast.
- **Explainable, tunable rules.** Scoring weights and category keywords are plain code, not a black box.
- **Every failure is visible.** Each collection run records what every source returned and any errors.
- **Publishers first.** Only their own feed text and images, always credited and linked. Nothing older
  than 90 days is shown.

## SEO and AI-friendliness

The website is built to be found and cited:

- Server-rendered pages with canonical URLs, a sitemap and generated Open Graph images.
- Structured data (Organization, WebSite with search, MobileApplication, FAQ).
- [`/llms.txt`](https://surfaced.com.tr/llms.txt), a plain-text guide for AI assistants. Search
  engines and AI crawlers are welcome in `robots.txt`.
- Security headers (HSTS, frame protection, a strict referrer policy).

## Roadmap

### Shipped

- [x] Hourly collection, merging and ranking (now 550+ sources and 840+ feeds)
- [x] Public website with filters, quick views and a live ranking
- [x] Accounts, saved stories and post drafts for X, LinkedIn and blogs
- [x] iPhone app with follows, comments, reactions and push notifications
- [x] Android app on [Google Play](https://play.google.com/store/apps/details?id=tr.com.developerfox.trendfeed)
- [x] Sign in with Google and Apple
- [x] News in 8 languages: English, Turkish, German, French, Dutch, Japanese, Korean, Chinese
- [x] Agent skills for Claude Code and other agents (`surfaced-tech-pool`, `tech-trend-radar`)
- [x] Collection watchdog: a stalled run is detected and restarted automatically

### Next

- [ ] Skills: news in all 8 languages, not just English and Turkish
- [ ] Reddit and YouTube trending as sources
- [ ] App and site interface in more languages (today: English and Turkish)
- [ ] Home-screen widgets for iOS and Android
- [ ] Daily and weekly email digests tuned to what you follow

### Later

- [ ] Public read-only API for developers
- [ ] Per-company and per-topic RSS feeds
- [ ] Story timelines: how a story spread across outlets over time

Have an idea? [Open an issue](../../issues) and it may end up here.

## Contact

- Website: [surfaced.com.tr](https://surfaced.com.tr) ([contact page](https://surfaced.com.tr/contact))
- Bugs and ideas: [open an issue](../../issues)

---

<sub>Headlines, excerpts and images shown in Surfaced belong to their publishers and link back to the
original articles. "App Store" is a trademark of Apple Inc.; "Google Play" is a trademark of Google LLC.</sub>
