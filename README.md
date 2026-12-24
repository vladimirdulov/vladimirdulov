# vladimirdulov

<!-- aidevops:badges:start -->
<!-- managed by aidevops badges; edit the template, not this block -->

[![Lines of code](docs/metrics/badges/loc.svg)](docs/metrics/repo-metrics.md)
[![Dependencies](docs/metrics/badges/dependencies.svg)](docs/metrics/repo-metrics.md)

[![Languages by lines of code](docs/metrics/badges/languages.svg)](docs/metrics/repo-metrics.md)
<!-- aidevops:badges:end -->

![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/-Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![PHP](https://img.shields.io/badge/-PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/-Shell-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
> Shipping with AI agents around the clock -- human hours for thinking, machine hours for doing.
>
> Stats auto-updated by [aidevops](https://aidevops.sh).

<!-- STATS-START -->
## Work with AI

| Metric | Yesterday | Prior 7 Days | Prior 28 Days | Prior 365 Days |
| --- | ---: | ---: | ---: | ---: |
| Input activity (Linux) | 0.4h | 1.4h | 11.6h | ~369h* |
| Interactive human attention | 0.0h | 0.0h | 0.8h | 91.2h |
| Interactive AI generation | 0.1h | 1.0h | 32.0h | 448.4h |
| Worker-classified human attention | 0.0h | 0.0h | 13.4h | 73.6h |
| Worker/headless AI generation | 12.7h | 17.4h | 504.8h | 1279.5h |
| Additive observed work | 12.8h | 18.4h | 551.0h | 1,887.6h |
| Interactive sessions | 1 | 6 | 93 | 339 |
| Worker sessions | 96 | 365 | 3,534 | 9,972 |

_Input activity from linux-input-activity:idle-cutoff-300s; collection status: ok. Latest sample measured: terminal input only; no desktop session on this host. *365-day estimate uses observed calendar coverage._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 77 days of local assistant session history (not extrapolated)._

_Assistant session sources: OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gpt-6.3-astra | 6,221 | 15.8M | 1.6M | 498.2M | 0 | 96.9% | 373 | 22.4h |
| gpt-5.6-sol | 109 | 635K | 15K | 17.3M | 0 | 96.5% | 1 | 0.4h |
| gpt-6-luna | 25 | 497K | 2K | 0 | 0 | 0.0% | 25 | 0.1h |
| **Total** | **6,355** | **16.9M** | **1.6M** | **515.6M** | **0** | **96.8%** | **398** | **22.9h** |

_534.2M total tokens processed. 96.8% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gpt-6.1-sol | 108,413 | 254.1M | 20.0M | 12,731.2M | 0 | 98.0% | 2,554 | 515.1h |
| gpt-6.3-astra | 14,246 | 38.4M | 3.6M | 1,097.3M | 0 | 96.6% | 776 | 50.9h |
| gpt-6-luna | 1,112 | 22.1M | 389K | 24.0M | 0 | 52.1% | 628 | 5.1h |
| gpt-5.6-sol | 179 | 733K | 23K | 22.1M | 0 | 96.8% | 1 | 0.6h |
| gpt-6.2-sol | 13 | 196K | 1K | 411K | 0 | 67.6% | 1 | 0.0h |
| claude-opus-5-5 | 4 | 0 | 0 | 0 | 0 | 0.0% | 4 | 0.0h |
| **Total** | **123,967** | **315.6M** | **24.1M** | **13,875.3M** | **0** | **97.8%** | **3,857** | **571.7h** |

_14,215.0M total tokens processed. 97.8% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gpt-6.1-sol | 306,853 | 749.1M | 56.2M | 33,541.7M | 0 | 97.8% | 6,895 | 1,356.8h |
| gpt-6.1-terra | 16,875 | 69.0M | 2.3M | 1,188.1M | 0 | 94.5% | 885 | 72.4h |
| gpt-6.3-astra | 14,246 | 38.4M | 3.6M | 1,097.3M | 0 | 96.6% | 776 | 50.9h |
| gpt-6-luna | 4,675 | 82.5M | 1.7M | 185.5M | 0 | 69.2% | 1,921 | 20.4h |
| gpt-5.6-sol | 596 | 2.6M | 96K | 80.3M | 0 | 96.8% | 6 | 3.7h |
| claude-opus-5-5 | 20 | 0 | 0 | 0 | 0 | 0.0% | 20 | 0.0h |
| gpt-6.2-sol | 13 | 196K | 1K | 411K | 0 | 67.6% | 1 | 0.0h |
| gpt-6-astra | 6 | 104K | 2K | 0 | 0 | 0.0% | 6 | 0.0h |
| **Total** | **343,284** | **942.1M** | **64.2M** | **36,093.6M** | **0** | **97.5%** | **10,164** | **1,504.4h** |

_37,099.9M total tokens processed. 97.5% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 115,885 | 13,581.5M | 335,202 | 36,466.4M | 9,881 |
| OpenCode 2 | 8,082 | 633.4M | 8,082 | 633.4M | 283 |
| **Total** | **123,967** | **14,215.0M** | **343,284** | **37,099.9M** | **10,164** |

_Counts combine local harness logs across installed coding assistants (OpenCode, OpenCode 2, Antigravity, agy, Claude Code, Codex, Amp, Hermes, Pi, Gemini CLI). Terminal multiplexers such as Herdr attribute usage to each underlying harness without double-counting._
<!-- STATS-END -->

<!-- PROJECTS-START -->
## Projects

- **[domofon-control](https://github.com/vladimirdulov/domofon-control)** -- No description
- **[eventslog-parser](https://github.com/vladimirdulov/eventslog-parser)** -- No description
- **[keetvibe](https://github.com/vladimirdulov/keetvibe)** -- keetvibe a webinar/live streaming platform
- **[metrics](https://github.com/vladimirdulov/metrics)** -- No description
- **[seoproanalytics](https://github.com/wpallstars/seoproanalytics)** (wpallstars) -- Actionable analytics: connect your content to the data that shows you how to grow. Private stats, search rankings and sales, no cookies.
- **[seoprocookieconsent](https://github.com/wpallstars/seoprocookieconsent)** (wpallstars) -- SEO Pro Cookie Consent: the simplest, lightest cookie consent for WordPress. Blocks scripts until consent, geo-aware rules, themed embeds, editable policies. Free.
- **[seoprocustom](https://github.com/wpallstars/seoprocustom)** (wpallstars) -- Change how your theme and plugins behave when their settings can't, without waiting on their makers: one small file per change, in your own copy.
- **[seoprostack](https://github.com/wpallstars/seoprostack)** (wpallstars) -- SEO Pro Stack: opt-in WordPress admin and workflow features plus curated plugin, theme, hosting and tool recommendations.
- **[study](https://github.com/dbp-learn/study)** (dbp-learn) -- No description
- **[task-manager](https://github.com/dbp-learn/task-manager)** (dbp-learn) -- tasks from learn.dualboot.ru
- **[wp-fix-plugin-does-not-exist-notices](https://github.com/wpallstars/wp-fix-plugin-does-not-exist-notices)** (wpallstars) -- Fix the WordPress "Plugin file does not exist" / "has been deactivated due to an error" message. A small plugin that explains it on the Plugins screen and cleans up what deleted plugins leave behind.
- **[wp-plugin-starter-template-for-ai-coding](https://github.com/wpallstars/wp-plugin-starter-template-for-ai-coding)** (wpallstars) -- A WordPress plugin starter template for coding with AI IDEs, like; Claude Code, Codex, Cursor, etc. aidevops.sh recommended
<!-- PROJECTS-END -->

<!-- CONTRIBUTIONS-START -->
## Contributions

- **[ArchiveBox](https://github.com/ArchiveBox/ArchiveBox)** -- 🗃 Open source self-hosted web archiving. Takes URLs/browser history/bookmarks/Pocket/Pinboard/etc., saves HTML, JS, PDFs, media, and more...
- **[dokuwiki-plugin-oauth](https://github.com/cosmocode/dokuwiki-plugin-oauth)** -- Generic oAuth1 and oAuth2 plugin for DokuWiki
- **[dolibarr](https://github.com/Dolibarr/dolibarr)** -- Dolibarr ERP CRM is a modern software package to manage your company or foundation's activity contacts, suppliers, invoices, orders, stocks, agenda, accounting, .... it's an open source Web application written in PHP designed for businesses of any sizes, foundations and freelancers.
- **[fast-atomic-flow](https://github.com/centaur-vova/fx)** -- High-performance task visualizer built with PHP 8 & Swoole. Features real-time concurrency control using shared memory Swoole\Table, async channels, and coroutines for sub-millisecond task dispatching. No FPM, no overhead.
- **[go-pkgz-auth](https://github.com/go-pkgz/auth)** -- Authenticator via oauth2, direct, email and telegram 
- **[go-pkgz-notify](https://github.com/go-pkgz/notify)** -- Notifications via email, telegram and webhooks
- **[listmonk](https://github.com/knadh/listmonk)** -- High performance, self-hosted, newsletter and mailing list manager with a modern dashboard. Single binary app.
- **[matomo-plugin-LoginOIDC](https://github.com/dominik-th/matomo-plugin-LoginOIDC)** -- external authentication services for matomo
- **[paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)** -- A community-supported supercharged version of paperless: scan, index and archive all your physical documents
- **[redmine_oauth-custom-oidc-provider](https://github.com/kontron/redmine_oauth)** -- Redmine authentication through OAuth.
- **[remark42](https://github.com/umputun/remark42)** -- comment engine
- **[roundcubemail](https://github.com/roundcube/roundcubemail)** -- The Roundcube Webmail suite
- **[study](https://github.com/fullstack-expert/study)** -- No description
<!-- CONTRIBUTIONS-END -->

## Connect

[![GitHub](https://img.shields.io/badge/-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/vladimirdulov)
---

<!-- UPDATED-START -->
_Stats auto-updated 2026-12-24 14:35 UTC by [aidevops](https://aidevops.sh) pulse._
<!-- UPDATED-END -->

<!-- TOTAL-CONTRIBUTIONS-START -->
<div align="center">
  <a href="https://commit-history.com/vladimirdulov?metric=total" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/contributions/total-dark.svg" />
      <img alt="vladimirdulov's cumulative total GitHub contributions" src="assets/contributions/total-light.svg" width="960" />
    </picture>
  </a>
</div>

[Verify on commit-history.com](https://commit-history.com/vladimirdulov?metric=total) · [Chart data](assets/contributions/total.json)

Includes commits, issues, pull requests, reviews, repositories, and restricted contributions. Refreshed daily through the prior UTC day; commit-history.com may use a different refresh cutoff. GitHub controls link navigation—Ctrl/Cmd-click opens verification in a new tab.
<!-- TOTAL-CONTRIBUTIONS-END -->
