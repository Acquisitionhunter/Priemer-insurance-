PREMIER INSURANCE GROUP — HIGH-CONVERSION + SEO UPGRADE

INCLUDED
- One main website plus five pre-rendered subdomain landing pages (unique HTML, titles, descriptions, canonicals and page copy).
- Resource center with five original Florida insurance guides.
- XML sitemap, robots.txt, favicon, Open Graph/Twitter metadata, JSON-LD (InsuranceAgency, WebSite, WebPage and Service), crawlable internal links and semantic HTML.
- Conversion-focused short lead form, subdomain-specific coverage preselection, UTM capture, sticky mobile call/quote actions and thank-you page.
- Netlify Forms support or Cloudflare Pages Function webhook.
- Consent-gated GA4, Google Ads and Meta Pixel configuration placeholders.

DOMAINS
www.premierinsurancegrp.com (main)
auto.premierinsurancegrp.com
home.premierinsurancegrp.com
biz.premierinsurancegrp.com
ride.premierinsurancegrp.com
boat.premierinsurancegrp.com

CLOUDFLARE PAGES
1. Deploy this folder as one Pages project and attach all six hostnames.
2. functions/_middleware.js rewrites each subdomain to its own static HTML file under /sites/.
3. Add Pages Function secret LEAD_WEBHOOK_URL; optionally add LEAD_WEBHOOK_SECRET.
4. assets/config.js already points to /api/lead. Test webhook delivery.

NETLIFY
Deploy the folder and attach the domains to one site. _redirects includes host-based rewrites. Set LEAD_ENDPOINT in assets/config.js to an empty string to use native Netlify Forms. Configure email notifications in Netlify Forms dashboard and test a real lead. If host rewrites are not supported in your chosen setup, use separate sites from this repository or Cloudflare Pages with the included middleware.

TRACKING
Set GA4_ID (G-...), GOOGLE_ADS_ID (AW-...), GOOGLE_ADS_CONVERSION_LABEL and META_PIXEL_ID in assets/config.js. IDs are blank placeholders; no live tracking starts until you add your real IDs. Tags load only after opt-in. Test GA4 DebugView, Google Ads diagnostics and Meta Events Manager.

LEAD CAPTURE
Form collects first/last name, email, phone, coverage, ZIP, optional message, contact consent, landing page and UTMs. Cloudflare forwards to LEAD_WEBHOOK_URL; secrets remain server-side. Netlify Forms uses native form detection and dashboard notifications. No lead delivery works until the provider/webhook is configured and tested. Add provider-side spam/rate controls and webhook signature verification.

SEO OWNER ACTIONS
- Verify official legal/marketing name, physical vs mailing address, phone, email, hours, Florida license details, actual service area, current product offerings and carrier appointments.
- Set up Google Search Console Domain property (DNS verification), inspect each subdomain and submit https://www.premierinsurancegrp.com/sitemap.xml.
- Verify Google Business Profile and consistent NAP information.
- Add only genuine service areas the agency actually serves; do not mass-publish thin city doorway pages.
- Add real agency/staff photos, authorized carrier marks and genuine approved testimonials only.
- Review content monthly and monitor Search Console queries, clicks, indexing and Core Web Vitals. Run PageSpeed Insights, URL Inspection and Rich Results Test after deployment.

COMPLIANCE
Content is educational, not legal advice or a coverage determination. Florida law and insurer rules can change. Verify insurance details and all disclosures with agency leadership/compliance counsel. Existing source website describes the agency as independent and family-run; owner-operated status was not confirmed. No savings, lowest price, coverage or acceptance is guaranteed. Replace the starter privacy notice with an approved privacy policy.

GOOGLE REFERENCES
https://developers.google.com/search/docs/fundamentals/seo-starter-guide
https://developers.google.com/search/docs/essentials
https://developers.google.com/search/docs/appearance/structured-data/sd-policies
https://developers.google.com/search/docs/fundamentals/get-started-developers

FLORIDA REFERENCES
https://www.floir.gov/property-casualty/flood-insurance
https://www.floir.gov/consumers/wind-mitigation-resources
https://www.myfloridacfo.com/division/consumers/understanding-insurance/personal-automobile-insurance-overview
https://myfloridacfo.com/division/wc/employer/coverage-requirements

This is a deployable pre-launch package, not a live deployment. DNS, IDs, Search Console, CRM webhook, form notifications, privacy review and final compliance approval still require owner access and testing. SEO cannot guarantee ranking or indexing.

CLOUDFLARE EMAIL UPDATE
The Cloudflare-ready deployment uses functions/api/lead.js to send lead notifications through Resend to Christie@premierinsurancegrp.com. Configure encrypted RESEND_API_KEY and LEAD_FROM_EMAIL in Pages > Settings > Variables and Secrets. Verify the sending domain with Resend and test submissions on all six site hostnames. See DEPLOY-CLOUDFLARE.md for exact steps. CRM remains intentionally unselected.
