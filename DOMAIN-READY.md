# Sales Accountability: domain-ready, no change made yet
Current: https://hylten.github.io/Sales-Accountability/ (robots.txt, sitemap.xml, llms.txt live at site root after deploy).
Future custom domain, exact steps, do only on Jonas decision:
1. Buy/choose domain, add DNS: CNAME www -> hylten.github.io, A/AAAA apex per GitHub Pages docs.
2. Repo Settings > Pages > Custom domain, enter domain, enforce HTTPS after cert issues.
3. Add CNAME file with the domain to the published root (public/ or docs/), update vite base to '/' if set.
4. Update canonical, robots Sitemap line, sitemap URLs, llms.txt links and Search Console/Bing property to the new domain; keep old github.io URLs redirecting via Pages automatically.
Until then: no CNAME, no DNS, no canonical change, SEO undisturbed.
