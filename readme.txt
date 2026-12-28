=== CrawlWP Premium - WordPress Indexing & SEO Insights Plugin ===
Tags: seo, indexnow, seo index, seo insights, seo plugin
Requires at least: 6.9
Requires PHP: 8.1
Tested up to: 7.2
Stable tag: 3.4.1
License: GPL-2.0+

SEO plugin for indexing WordPress content and monitoring search engine performance.

== Description ==

[CrawlWP](https://crawlwp.com/) boosts and monitors your WordPress site’s visibility on Google, Bing, Yandex, Naver, Yep, and Seznam.cz with our SEO insights and automatic indexing features.

== Frequently Asked Questions ==

Please visit the [plugin page](https://crawlwp.com/) with any questions.

== Changelog ==

= 3.4.1 - 2026-12-28 =
* Improved: keywords in the Google, Bing and Yandex Stats tables no longer break in the middle of a word, page addresses break only when they don't fit, and the tables sit side by side only on screens 1280px or wider.
* Improved: page addresses in Opportunities, Content Refresh and the not-indexed panel break only when they don't fit.
* Improved: alerts no longer suggest that emails arrive the same day. Search Console data is about two days behind.
* Improved: updated the DataTables library used by the SEO Stats tables.
* Fixed: visitors who weren't logged in could make the site request SEO Stats data from Google, Bing or Yandex, or look up the Search Console property again.
* Fixed: keywords and page addresses copied or downloaded from the SEO Stats tables could run as formulas in a spreadsheet when they started with =, +, - or @.
* Fixed: Premium's database tables were missing after activating it with WP-CLI, until someone opened wp-admin.
* Fixed: a badly formed filter in the address crashed Bing Stats, and Yandex Stats logged a warning for some keywords.
* Fixed: SEO Stats filters didn't find keywords with an apostrophe.
* Fixed: PHP warnings when an address had a list where CrawlWP expected a single value.
* Fixed: deprecation notices in PHP 8.1 to 8.6, and Premium's scripts no longer use deprecated jQuery functions.
* Fixed: on multisite, deleting Premium from a subsite used that subsite's "Remove Data on Uninstall" setting for the whole network, which could erase Premium's data on every site. The main site's setting now decides.
* Fixed: with "Remove Data on Uninstall" on, deleting Premium left some data behind, such as Local SEO location settings, video sitemap data and not-indexed reasons.
* Fixed: failed Google URL inspections logged Google's raw response instead of its message.
* Fixed: special opening hours cut off times such as "02:00 PM".
* Fixed: the Opportunities subtitle ran into the note about Google's last two days.

= 3.4.0 - 2026-12-15 =
* Requires PHP 8.1, WordPress 6.9 and CrawlWP 3.2.0 or later.
* Added Site Audit: a weekly check of every published page, with a health score, each issue explained, quick audits, a choice of which checks run, and titles and descriptions you can fix in place.
* Added Content Refresh: pages losing Google clicks, the keywords behind the loss, and whether a refresh worked.
* Added the Opportunities report to SEO Stats: Almost on page one, Seen but not clicked, Losing clicks and Competing pages.
* Added the reason Google hasn't indexed each page to SEO Indexing, with how to fix it.
* Added index and ranking alerts by email.
* Added Google Analytics: an Analytics page, a dashboard widget and a Visitors view for each post.
* Added optional automatic share images for posts and terms with no social image.
* Added Advanced Local SEO: multiple locations and special opening hours.
* Added Premium rich result types: Job posting and Local business.
* Added Write with AI for many rows at once in the Bulk Editor.
* Added Role Manager under Settings > Advanced.
* Added support for Connect with Google and Connect with Bing when no service account key or Bing API key is set. Submitting pages to Google still needs the service account key.
* Improved: Content Refresh, SEO Stats and Analytics explain what they do and how to connect when nothing is connected, and connecting brings you back to the report.
* Improved: pages set to noindex in CrawlWP are left out of the SEO Indexing table, never submitted, and use no Search Console, Bing or Yandex quota.
* Fixed: the News and Video sitemaps showed a copy of page 1 for other page numbers instead of a 404.
* Fixed: deprecation notices on sitemaps in WordPress 7.2.
* Fixed: a JavaScript error on CrawlWP screens with SCRIPT_DEBUG on, which also broke the SEO Stats table buttons.
* Fixed: post authors could edit the saved Google inspection result through Custom Fields.
* Fixed: the Send Test Email link in Email Reports is built safely.

= 3.3.1 - 2026-10-12 =
* SEO Indexing: bulk submit sends immediately and only for connected engines
* Search Performance: consistent trend direction and neutral state.
* Multilingual: published/indexable alternates only, no Polylang/WPML duplicates.
* Sitemaps: improved cache flushing to prevent stale records.
* Cron events cleared on deactivation; uninstall respects Remove Data.

= 3.3.0 - 2026-09-21 =
* Added Advanced sitemaps (html, video, Google News)
* Added Internal linking feature.
* Compatibility with core plugin.

= 3.2.2 - 2026-06-29 =
* Fixed PHP fatal error from background processing.

= 3.2.1 - 2026-06-22 =
* Fixed bug with Yandex-related bulk actions not working.

= 3.2.0 - 2026-06-16 =
* Added Yandex support in SEO Stats.
* Added basic Yandex indexing status support.
* Fixed: Warning: Undefined array key.

= 3.1.1 - 2026-03-27 =
* Added bulk-action to manually check Google/Bing index status.
* Fixed styling issue for post list table.
* Improved admin ui for WP 7.0

= 3.1.0 - 2026-02-10 =
* Added [SEO Performance Email Report](https://crawlwp.com/article/seo-performance-email-reports/?ref=changelog).
* Added Winners & Losers filter to SEO Stats.
* Improved SEO Indexing page to show recently indexed and de-indexed pages.
* Added GSC stats (impressions, clicks, position) to the Posts listing table.
* Added filters to the post listing table to sort by Google Index status.

= 3.0.14 - 2025-12-01 =
* Fixed bug where position 0 by GSC shows improvements in the chart.

= 3.0.13 - 2025-08-28 =
* Added clear queue button to AutoIndex page.
* Fixed bug with incorrect attribution of pages indexed by CrawlWP.

= 3.0.12 - 2025-08-11 =
* Hot fix for Bing index status not checking.

= 3.0.11 - 2025-07-29 =
* Hot fix for index status not checking.

= 3.0.10 - 2025-07-16 =
* Improved how auto-indexing works.

= 3.0.9 - 2025-06-23 =
* Fixed fatal error from BingService class.

= 3.0.8 - 2025-06-21 =
* Added Bing support in SEO Stats.
* Improvements to auto-indexing.

= 3.0.7 - 2025-05-20 =
* Autoindex improvements.
* Improved GSC property detection.
* Fixed bug where Database update didn't work.
* Fixed sorting by Position in SEO Stats page

= 3.0.6 - 2025-04-14 =
* Added basic Bing indexing status and stat support.
* Added feature to ignore items for indexing.
* Fixed bug where sidebar metabox didn't show up for all supported CPT.
* Fixed sorting by CTR in SEO Stats page.
* Fixed Function _load_textdomain_just_in_time was called incorrectly.
* Fixed bug with submitting for indexing resulting to white-page.
* Normalized post/term URL so filter can be used to rewrite them

= 3.0.5 - 2025-03-25 =
* GSC improvements.
* Fixed bug with default pagination record limit.

= 3.0.4 - 2025-03-16 =
* Added ordering by pageType to the autoindex page.
* Cron improvements.
* Only show GSC website selection admin notice if api key is set.

= 3.0.3 - 2025-03-10 =
* Fixed search issue on autoindex page.

= 3.0.2 - 2025-02-16 =
* Added filtering by "not checked" to the SEO indexing page.

= 3.0.1 - 2024-12-08 =
* Fixed bug where missing pages sync might not work correctly.
* Fixed bug where value to number_format might be null.
* Fixed sql query issue with newer mysql versions.
* Fixed autosync of index pages not working on activation.
* Fixed bug where url with www didn’t work for SEO Stats.

= 3.0.0 - 2024-11-08 =
* The genesis
