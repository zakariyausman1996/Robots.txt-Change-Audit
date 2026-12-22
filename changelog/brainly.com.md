# brainly.com robots.txt change log

Entries are only added when robots.txt actually changes. No entry = no change that day.

## 2026-12-22

- New rule added to the "AI and non-Google crawlers" block: `Disallow: /workflow`.
- This tightens access for every bot in that block: **Applebot-Extended**, **GPTBot**, **ClaudeBot**, **CCBot**, **meta-externalagent**, **Applebot**, **OAI-SearchBot**, **ChatGPT-User**, **Claude-SearchBot**, **Claude-User**, **PerplexityBot**, and **Perplexity-User** — all now also blocked from `/workflow`, in addition to the existing restrictions (`/question/`, `/textbook-solutions*`, login/signup/API paths, etc.). Google-Extended is not named in this file.
- No other Disallow/Allow path changes, no User-agent block additions or removals, no Sitemap changes.

## 2026-12-01

- The "AI crawlers: allowed outside Q&A and textbook pages" block (header text also updated from "AI training crawlers" to "AI and non-Google crawlers") gained 7 new named user agents, previously not mentioned anywhere in the file: **Applebot**, **OAI-SearchBot**, **ChatGPT-User**, **Claude-SearchBot**, **Claude-User**, **PerplexityBot**, **Perplexity-User**.
- These bots are now subject to the same partial restriction as the existing members of that block (Applebot-Extended, GPTBot, ClaudeBot, CCBot, meta-externalagent): disallowed only from `/question/`, `/textbook-solutions*`, and the standard excluded paths (login, signup, API, etc.) — not blocked site-wide.
- Net effect: Brainly has explicitly opened up crawl access for OpenAI's search bot (OAI-SearchBot, ChatGPT-User), Anthropic's new search/user bots (Claude-SearchBot, Claude-User), Perplexity (PerplexityBot, Perplexity-User), and Apple's standard Applebot — all now allowed across most of the site, mirroring the access already granted to GPTBot/ClaudeBot/CCBot/Applebot-Extended/meta-externalagent.
- No Disallow/Allow path changes, no Sitemap changes.

## 2026-11-25

- Major AI-crawler policy change: a new block labeled "AI training crawlers: allowed outside Q&A and textbook pages" replaces the old per-bot rules at the end of the file.
- **GPTBot** and **Applebot-Extended**: previously fully blocked site-wide (`Disallow: /`). Now **loosened** — allowed across the site except `/question/`, `/textbook-solutions*`, and the standard excluded paths (login, signup, API, etc.). This is a significant opening of AI-training access on non-Q&A content.
- **ClaudeBot**, **CCBot**, **meta-externalagent**: newly added to this block (previously not mentioned by name, so they fell under the generic `User-agent: *` rules with no restriction on Q&A/textbook pages). Now **explicitly restricted** from `/question/` and `/textbook-solutions*` specifically, in addition to the standard excluded paths.
- Net effect: Brainly is now allowing GPTBot/Applebot-Extended broader crawl access than before, while tightening ClaudeBot/CCBot/meta-externalagent's access to exclude Q&A and textbook-solution pages specifically.
- No Sitemap changes.
