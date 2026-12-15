=== CrawlWP Premium - WordPress Indexing & SEO Insights Plugin ===
Tags: seo, indexnow, seo index, seo insights, seo plugin
Requires at least: 6.9
Requires PHP: 8.1
Tested up to: 7.2
Stable tag: 3.4.0
License: GPL-2.0+

SEO plugin for indexing WordPress content and monitoring search engine performance.

== Description ==

[CrawlWP](https://crawlwp.com/) boosts and monitors your WordPress site’s visibility on Google, Bing, Yandex, Naver, Yep, and Seznam.cz with our SEO insights and automatic indexing features.

== Frequently Asked Questions ==

Please visit the [plugin page](https://crawlwp.com/) with any questions.

== Changelog ==

= 3.4.0 =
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

= 3.3.1 =
* SEO Indexing: bulk submit sends immediately and only for connected engines
* Search Performance: consistent trend direction and neutral state.
* Multilingual: published/indexable alternates only, no Polylang/WPML duplicates.
* Sitemaps: improved cache flushing to prevent stale records.
* Cron events cleared on deactivation; uninstall respects Remove Data.

= 3.3.0 =
* Added Advanced sitemaps (html, video, Google News)
* Added Internal linking feature.
* Compatibility with core plugin.

= 3.2.2 =
* Fixed PHP fatal error from background processing.

= 3.2.1 =
* Fixed bug with Yandex-related bulk actions not working.

= 3.2.0 =
* Added Yandex support in SEO Stats.
* Added basic Yandex indexing status support.
* Fixed: Warning: Undefined array key.

= 3.1.1 =
* Added bulk-action to manually check Google/Bing index status.
* Fixed styling issue for post list table.
* Improved admin ui for WP 7.0

= 3.1.0 =
* Added [SEO Performance Email Report](https://crawlwp.com/article/seo-performance-email-reports/?ref=changelog).
* Added Winners & Losers filter to SEO Stats.
* Improved SEO Indexing page to show recently indexed and de-indexed pages.
* Added GSC stats (impressions, clicks, position) to the Posts listing table.
* Added filters to the post listing table to sort by Google Index status.

= 3.0.14 =
* Fixed bug where position 0 by GSC shows improvements in the chart.

= 3.0.13 =
* Added clear queue button to AutoIndex page.
* Fixed bug with incorrect attribution of pages indexed by CrawlWP.

= 3.0.12 =
* Hot fix for Bing index status not checking.

= 3.0.11 =
* Hot fix for index status not checking.

= 3.0.10 =
* Improved how auto-indexing works.

= 3.0.9 =
* Fixed fatal error from BingService class.

= 3.0.8 =
* Added Bing support in SEO Stats.
* Improvements to auto-indexing.

= 3.0.7 =
* Autoindex improvements.
* Improved GSC property detection.
* Fixed bug where Database update didn't work.
* Fixed sorting by Position in SEO Stats page

= 3.0.6 =
* Added basic Bing indexing status and stat support.
* Added feature to ignore items for indexing.
* Fixed bug where sidebar metabox didn't show up for all supported CPT.
* Fixed sorting by CTR in SEO Stats page.
* Fixed Function _load_textdomain_just_in_time was called incorrectly.
* Fixed bug with submitting for indexing resulting to white-page.
* Normalized post/term URL so filter can be used to rewrite them

= 3.0.5 =
* GSC improvements.
* Fixed bug with default pagination record limit.

= 3.0.4 =
* Added ordering by pageType to the autoindex page.
* Cron improvements.
* Only show GSC website selection admin notice if api key is set.

= 3.0.3 =
* Fixed search issue on autoindex page.

= 3.0.2 =
* Added filtering by "not checked" to the SEO indexing page.

= 3.0.1 =
* Fixed bug where missing pages sync might not work correctly.
* Fixed bug where value to number_format might be null.
* Fixed sql query issue with newer mysql versions.
* Fixed autosync of index pages not working on activation.
* Fixed bug where url with www didn’t work for SEO Stats.

= 3.0.0 =
* The genesis
