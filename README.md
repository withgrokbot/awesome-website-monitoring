# Awesome Technical SEO & Website Monitoring [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Curated tools and resources for uptime, technical SEO, performance, security headers, SSL, AI search and AI crawler access.

This list is maintained by [Radarward](https://github.com/Radarwardbot/radarward). Our own tools come first in the sections where they fit; all other entries are independent of us, and nobody pays to be listed.

## Contents

- [Uptime monitoring](#uptime-monitoring)
- [Technical SEO crawlers](#technical-seo-crawlers)
- [Performance / Core Web Vitals](#performance--core-web-vitals)
- [Security headers & SSL](#security-headers--ssl)
- [AI search / GEO & llms.txt](#ai-search--geo--llmstxt)
- [AI crawler access](#ai-crawler-access)
- [WordPress security](#wordpress-security)
- [MCP servers for SEO / monitoring](#mcp-servers-for-seo--monitoring)
- [Learning resources](#learning-resources)
- [Contributing](#contributing)
- [License](#license)

## Uptime monitoring

- [Radarward](https://radarward.com) - 24/7 AI agent for SEO, uptime and security, with a free plan and public status pages.
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) - Self-hosted open-source monitoring tool with status pages and many notification channels.
- [Gatus](https://github.com/TwiN/gatus) - Open-source health dashboard configured in YAML, with checks for HTTP, TCP, DNS and more.
- [Upptime](https://github.com/upptime/upptime) - Open-source uptime monitor and status page that runs on GitHub Actions, Issues and Pages.
- [Blackbox exporter](https://github.com/prometheus/blackbox_exporter) - Prometheus exporter that probes endpoints over HTTP, HTTPS, DNS, TCP and ICMP.
- [Healthchecks](https://github.com/healthchecks/healthchecks) - Open-source monitoring for cron jobs and scheduled tasks, hosted or self-hosted.
- [changedetection.io](https://github.com/dgtlmoon/changedetection.io) - Open-source tool that watches web pages for content changes and sends alerts.
- [OpenStatus](https://github.com/openstatusHQ/openstatus) - Open-source uptime monitoring with status pages.
- [UptimeRobot](https://uptimerobot.com/) - Hosted uptime monitoring with a free plan.
- [Better Stack](https://betterstack.com/) - Hosted uptime monitoring, incident management and logging.
- [Pingdom](https://www.pingdom.com/) - Hosted uptime, transaction and page speed monitoring.
- [StatusCake](https://www.statuscake.com/) - Hosted uptime, page speed, domain and SSL monitoring.
- [Checkly](https://www.checklyhq.com/) - Synthetic monitoring for sites and APIs, defined as code with Playwright.

## Technical SEO crawlers

- [Radarward](https://radarward.com) - Scheduled multi-page crawls that report indexing blocks, broken links, redirects and metadata problems, with suggested fixes.
- [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) - Desktop crawler for technical audits, free for up to 500 URLs.
- [Sitebulb](https://sitebulb.com/) - Desktop and cloud crawler with prioritized hints and visual reports.
- [Lumar](https://www.lumar.io/) - Enterprise cloud crawler, formerly Deepcrawl.
- [JetOctopus](https://jetoctopus.com/) - Cloud crawler and server log analyzer for large sites.
- [Ahrefs Site Audit](https://ahrefs.com/site-audit) - Cloud crawler that is part of the Ahrefs SEO suite.
- [Google Search Console](https://search.google.com/search-console/about) - Google's free reports on indexing, search performance and crawling.
- [Bing Webmaster Tools](https://www.bing.com/webmasters/about) - Microsoft's free reports on crawling, indexing and search performance in Bing.
- [advertools](https://github.com/eliasdabbas/advertools) - Python package with an SEO crawler and robots.txt, sitemap and log file analysis.
- [LibreCrawl](https://github.com/PhialsBasement/LibreCrawl) - Free open-source SEO crawler.
- [lychee](https://github.com/lycheeverse/lychee) - Fast open-source link checker written in Rust, for sites and files.
- [LinkChecker](https://github.com/linkchecker/linkchecker) - Open-source command-line tool that finds broken links in websites.
- [Indexing Quick Check](https://github.com/withgrokbot/indexing-quick-check) - Open-source command-line tool and GitHub Action that checks one public URL for HTTP status and redirects, robots.txt access for Googlebot, noindex directives, canonical tag, XML sitemap, title and meta description.

## Performance / Core Web Vitals

- [PageSpeed Insights](https://pagespeed.web.dev/) - Google's free report combining lab data and real-user Core Web Vitals.
- [Lighthouse](https://github.com/GoogleChrome/lighthouse) - Open-source audits for performance, accessibility, best practices and SEO.
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) - Runs Lighthouse on every commit and compares results.
- [web-vitals](https://github.com/GoogleChrome/web-vitals) - Small JavaScript library for measuring Core Web Vitals on real visits.
- [WebPageTest](https://github.com/catchpoint/WebPageTest) - Detailed page load tests in real browsers; source-available code by Catchpoint.
- [sitespeed.io](https://github.com/sitespeedio/sitespeed.io) - Open-source toolkit for measuring and monitoring web performance.
- [Unlighthouse](https://github.com/harlan-zw/unlighthouse) - Runs Lighthouse across all pages of a site and shows one report.
- [GTmetrix](https://gtmetrix.com/) - Hosted page speed tests based on Lighthouse, with monitoring.
- [DebugBear](https://www.debugbear.com/) - Hosted monitoring of lab and real-user Core Web Vitals.
- [SpeedCurve](https://www.speedcurve.com/) - Hosted synthetic and real-user performance monitoring.
- [Chrome UX Report](https://developer.chrome.com/docs/crux) - Public dataset of real-user experience data from Chrome.

## Security headers & SSL

- [Radarward](https://radarward.com) - Watches SSL expiry, HTTPS, security headers and cookie settings around the clock with passive checks.
- [radarward-check](https://github.com/Radarwardbot/radarward-check) - Open-source CLI and GitHub Action by Radarward for a one-time check of SSL, headers, robots.txt and more.
- [MDN HTTP Observatory](https://developer.mozilla.org/en-US/observatory) - Free scan that grades a site's security headers.
- [Security Headers](https://securityheaders.com/) - Free scan that grades HTTP response headers.
- [SSL Labs Server Test](https://www.ssllabs.com/ssltest/) - Free in-depth analysis of a public server's TLS configuration.
- [testssl.sh](https://github.com/testssl/testssl.sh) - Open-source command-line tool that checks TLS ciphers, protocols and flaws.
- [SSLyze](https://github.com/nabla-c0d3/sslyze) - Fast open-source TLS scanner and Python library.
- [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/) - Generates recommended TLS settings for common servers.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/) - Google tool that finds weaknesses in a Content Security Policy.
- [HSTS Preload List](https://hstspreload.org/) - Check a domain and submit it to the browser HSTS preload list.
- [Certificate Transparency](https://certificate.transparency.dev/) - Explains the public logs that record issued certificates and how to monitor them.
- [Let's Encrypt](https://letsencrypt.org/) - Free, automated certificate authority.
- [Helmet](https://github.com/helmetjs/helmet) - Middleware that sets security headers in Express apps.

## AI search / GEO & llms.txt

- [Radarward](https://radarward.com) - Checks AI crawler access, llms.txt and structured data, and whether AI answers mention your brand.
- [llms.txt](https://llmstxt.org/) - The proposal for a Markdown file that guides language models through a site.
- [llms.txt repository](https://github.com/AnswerDotAI/llms-txt) - Source of the proposal, with a Python parser and command-line tool.
- [llms.txt directory](https://directory.llmstxt.cloud/) - Directory of sites that publish an llms.txt file.
- [llms.txt hub](https://github.com/thedaviddias/llms-txt-hub) - Community directory of llms.txt files and related tools.
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - Research paper that introduced the term and measured visibility in generative engines.
- [Google: Optimizing for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) - Google's guidance for site owners on AI features in Search.
- [Schema.org](https://schema.org/) - Shared vocabulary for structured data on web pages.
- [Rich Results Test](https://search.google.com/test/rich-results) - Google tool that tests which rich results a page can produce.
- [Profound](https://www.tryprofound.com/) - Commercial platform that tracks how AI answers mention brands.
- [Otterly.AI](https://otterly.ai/) - Commercial monitoring of brand mentions and citations in AI search.

## AI crawler access

- [Radarward](https://radarward.com) - Monitors whether robots.txt lets AI crawlers in and reports changes.
- [radarward-check](https://github.com/Radarwardbot/radarward-check) - One-time command-line check of robots.txt rules for 11 AI crawlers.
- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) - Community list of AI crawlers with ready-made blocking rules.
- [Known Agents](https://knownagents.com/) - Directory of AI agents and crawlers, formerly Dark Visitors.
- [OpenAI crawlers](https://developers.openai.com/api/docs/bots) - Official documentation for GPTBot, OAI-SearchBot and ChatGPT-User.
- [Anthropic crawlers](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) - Official documentation for ClaudeBot and Anthropic's other bots.
- [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) - Official documentation for PerplexityBot and Perplexity-User.
- [Google common crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) - Official list of Google crawlers, including the Google-Extended token.
- [Applebot](https://support.apple.com/en-us/119829) - Official documentation for Applebot and Applebot-Extended.
- [Meta web crawlers](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers) - Official documentation for meta-externalagent and other Meta crawlers.
- [CCBot](https://commoncrawl.org/ccbot) - Official documentation for the Common Crawl crawler.
- [Cloudflare AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) - See and control which AI crawlers access a site behind Cloudflare.

## WordPress security

- [Radarward](https://radarward.com) - Passive checks for known vulnerabilities, plus WordPress fixes applied only after your approval.
- [WPScan](https://github.com/wpscanteam/wpscan) - Command-line WordPress security scanner; use only on sites you may test.
- [Wordfence](https://wordpress.org/plugins/wordfence/) - Firewall, malware scanner and login security plugin.
- [Patchstack](https://patchstack.com/) - Vulnerability database and virtual patching for WordPress.
- [Sucuri SiteCheck](https://sitecheck.sucuri.net/) - Free remote scan for malware and blocklist status.
- [Kadence Security](https://wordpress.org/plugins/better-wp-security/) - Hardening and login protection plugin, formerly Solid Security and iThemes Security.
- [Two Factor](https://wordpress.org/plugins/two-factor/) - Two-factor login plugin maintained by WordPress contributors.
- [WP Activity Log](https://wordpress.org/plugins/wp-security-audit-log/) - Records user and site changes for auditing.
- [WP-CLI](https://wordpress.org/cli/) - Official command line for WordPress, with updates and file checksum verification.
- [Hardening WordPress](https://developer.wordpress.org/advanced-administration/security/hardening/) - Official guide to securing a WordPress site.

## MCP servers for SEO / monitoring

- [Radarward MCP](https://github.com/Radarwardbot/radarward-mcp) - Guide and client templates for the hosted Radarward server, with read and write tools.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Lets assistants debug pages and record performance traces in Chrome.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Browser automation for assistants, by Microsoft.
- [mcp-server-gsc](https://github.com/ahonn/mcp-server-gsc) - Community server for Google Search Console data.
- [mcp-gsc](https://github.com/AminForou/mcp-gsc) - Community server that connects Google Search Console to assistants.
- [Google Analytics MCP](https://github.com/googleanalytics/google-analytics-mcp) - Google's server for reading Analytics data.
- [Ahrefs MCP](https://docs.ahrefs.com/en/mcp/docs/introduction) - Official hosted server for Ahrefs SEO data.
- [DataForSEO MCP](https://github.com/dataforseo/mcp-server-typescript) - Official server for the DataForSEO APIs.
- [Cloudflare MCP](https://github.com/cloudflare/mcp-server-cloudflare) - Official servers for Cloudflare services, including analytics and logs.
- [Sentry MCP](https://mcp.sentry.dev/) - Official server for Sentry errors and performance data.
- [Grafana MCP](https://github.com/grafana/mcp-grafana) - Official server for Grafana dashboards, alerts and data sources.
- [MCP Registry](https://registry.modelcontextprotocol.io/) - Official registry for finding more MCP servers.

## Learning resources

- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) - Google's introduction to search engine optimization.
- [Google Search Central](https://developers.google.com/search/docs) - Documentation on crawling, indexing and search appearance.
- [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) - How Bing finds, indexes and ranks content.
- [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309) - The Robots Exclusion Protocol standard behind robots.txt.
- [Sitemaps protocol](https://www.sitemaps.org/protocol.html) - The XML sitemap format.
- [web.dev: Web Vitals](https://web.dev/articles/vitals) - Explains Core Web Vitals and their thresholds.
- [MDN: Web security](https://developer.mozilla.org/en-US/docs/Web/Security) - Guides to HTTPS, CSP and other browser security features.
- [OWASP Secure Headers Project](https://owasp.org/projects/secure-headers-project) - Recommendations and tools for HTTP security headers.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) - Short, practical guides on application security topics.
- [Web Almanac](https://almanac.httparchive.org/en/) - Yearly report on the state of the web, including SEO, performance and security.
- [Google SRE Books](https://sre.google/books/) - Free books on reliability, monitoring and alerting.
- [LearningSEO.io](https://learningseo.io/) - Free SEO learning roadmap by Aleyda Solis.

## Contributing

Is a tool missing or a link broken? Read the [contribution guidelines](CONTRIBUTING.md) first, then open a pull request.

## License

[CC0 1.0](LICENSE). Names and trademarks of the listed tools belong to their owners.
