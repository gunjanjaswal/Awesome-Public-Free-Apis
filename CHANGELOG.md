# Changelog

All notable manual changes to this API collection are documented here.
Automated data refreshes (popularity, status, dates) are not listed.

## 2026-12-27

### Removed
- 62 APIs whose domains no longer resolve in DNS (checked twice, including the www and bare variants). Category counts in the README are updated to match.
- 41 more APIs whose docs return 404 and have no live replacement: mostly apps that lived on Heroku's retired free tier, shut-down services (Bittrex, LocalBitcoins, Code.gov, BlaBlaCar's developer portal), and M3O's endpoints, which are now paid per call.

### Changed
- Fixed 40 links whose docs moved, including Studio Ghibli, Harry Potter and Owen Wilson Wow (now on Vercel and Render), arXiv, VirusTotal, Alpaca, Bybit and Nasdaq Data Link.
- Sendinblue is listed as Brevo, and Revolt as Stoat, to match their new names.

## 2026-06-26

### Added
- **Warnely** to **Open Data** — Composite travel-safety scores for 180 countries combining FCDO, US State, GPI, WGI, and live incidents (CC BY 4.0, OpenAPI 3.1). Auth: none, HTTPS: yes, CORS: yes. ([#5](https://github.com/gunjanjaswal/awesome-public-free-apis/pull/5))
- **BGPT** to **Science & Math** — Scientific paper search with structured full-text evidence (methods, limitations, COI, quality scores). Auth: none, HTTPS: yes, CORS: yes. ([#6](https://github.com/gunjanjaswal/awesome-public-free-apis/issues/6))

### Changed
- Support button switched from Buy Me a Coffee to [Ko-fi](https://ko-fi.com/gunjanjaswal).
