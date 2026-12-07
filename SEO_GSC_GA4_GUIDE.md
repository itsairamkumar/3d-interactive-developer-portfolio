# Google Search Console, GA4 & SEO Verification Guide

## 1. Google Search Console (GSC) Setup
1. Open [Google Search Console](https://search.google.com/search-console).
2. Choose **Domain property** (`isairamkumar.com`) for full-domain coverage across `http`/`https` and subdomains, or **URL-prefix property** (`https://isairamkumar.com/`).
3. **Verification**:
   - For Domain property: add the TXT record provided by GSC to your DNS registrar.
   - For URL-prefix property: either upload the HTML verification file provided by GSC to the site root, or paste the GSC `<meta name="google-site-verification" content="...">` tag into `<head>` of `index.html`.
4. **Submit Sitemap**: In GSC -> **Sitemaps**, submit `https://isairamkumar.com/sitemap.xml`.
5. **URL Inspection & Indexing**: Use **URL Inspection** on `https://isairamkumar.com/`, verify live crawlability, and click **Request Indexing**.
6. **Monitoring**:
   - Check **Indexing -> Pages** for coverage status or excluded URLs.
   - Monitor **Performance -> Search results** for queries, impressions, CTR, and clicks.
   - Monitor **Experience -> Core Web Vitals** (LCP <= 2.5s, INP <= 200ms, CLS <= 0.1) and HTTPS status.

## 2. Google Analytics 4 (GA4) Activation
GA4 is pre-wired in `index.html` and respects `Do Not Track (DNT)`.
1. Create a GA4 Web Data Stream for `https://isairamkumar.com/` in Google Analytics.
2. Copy your Measurement ID (`G-XXXXXXXXXX`).
3. In `index.html`, update:
   ```html
   <meta name="ga4-measurement-id" content="G-XXXXXXXXXX" />
   ```
4. Tracked events:
   - `resume_download` (PDF download & A4 print)
   - `linkedin_click` & `github_click`
   - `contact_click` (email, phone, copy email, vCard, share)
   - `project_interaction` (project cards, domain filter pills, skill chips)
   - `navigation_interaction` (3D chamber transitions)
   - `cta_click` (Executive Brief, Guided Tour, Role-Fit Matcher, Command Palette)

## 3. Validation Tools
- **Google Rich Results Test** & **Schema Markup Validator**: Validate the JSON-LD `@graph` (`WebSite`, `ProfilePage`, `BreadcrumbList`, `Person`, `CreativeWork`).
- **Google PageSpeed Insights / Chrome Lighthouse**: Verify Performance, Accessibility, Best Practices, and SEO targets (aiming for 90+ Performance and 95+ Accessibility / Best Practices / SEO).
- **robots.txt & sitemap.xml**: Confirm `https://isairamkumar.com/robots.txt` and `https://isairamkumar.com/sitemap.xml` return HTTP 200.
- **404 Handling**: Confirm non-existent routes serve `404.html` with HTTP 404 status on your hosting provider (GitHub Pages / Cloudflare / Netlify / Vercel).
