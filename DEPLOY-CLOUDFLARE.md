# Premier Insurance Group — Cloudflare Pages deployment & integrations

## Architecture

Deploy this entire folder as **one** Cloudflare Pages project. The Pages Function middleware selects the correct pre-rendered page by hostname:

- `www.premierinsurancegrp.com` — main agency website
- `auto.premierinsurancegrp.com` — auto
- `home.premierinsurancegrp.com` — home
- `ride.premierinsurancegrp.com` — motorcycle
- `biz.premierinsurancegrp.com` — business
- `boat.premierinsurancegrp.com` — boat

The apex `premierinsurancegrp.com` redirects to `www.premierinsurancegrp.com`. Add all seven hostnames individually under Pages > Custom domains. Wildcard custom domains are not supported by Pages; do not rely on `*.premierinsurancegrp.com`.

## Deploy

1. Unzip the package and open the `premier-insurance-site` directory. It is a static site with a Pages `functions/` directory and no build step.
2. Choose a deployment method before creating the project:
   - **Recommended for automatic releases:** connect a GitHub or GitLab repository in Workers & Pages > Create > Pages > Connect to Git. Use no framework, no build command, and `.` as the build output directory if the repository root is this folder. Cloudflare Git integration compiles the Pages Functions and creates preview deployments.
   - **Manual releases:** use Wrangler Direct Upload. Install Node.js, run `npx wrangler login`, create the project with `npx wrangler pages project create` (name `premier-insurance-group`), then from this directory run `npx wrangler pages deploy . --project-name=premier-insurance-group`.
3. **Do not use dashboard drag-and-drop for this package.** That upload method does not compile the `/functions` directory. Wrangler or Git integration is required for the included lead endpoint and hostname middleware.
4. Note: Cloudflare does not let a Direct Upload project later switch to Git integration. Choose Git integration now if you want automatic deployments and pull-request previews.
5. Confirm a successful `*.pages.dev` deployment before attaching production domains.
6. Under the Pages project > **Custom domains**, add these one at a time: `premierinsurancegrp.com`, `www.premierinsurancegrp.com`, `auto.premierinsurancegrp.com`, `home.premierinsurancegrp.com`, `ride.premierinsurancegrp.com`, `biz.premierinsurancegrp.com`, `boat.premierinsurancegrp.com`.
7. If Cloudflare manages DNS for the zone, accept its suggested DNS records. If DNS is external, create each CNAME as instructed by the Pages custom-domain screen. Do not create a manual CNAME without first adding the hostname in Pages.
8. Keep existing MX records and unrelated DNS records intact. Check CAA records if certificate issuance stalls.

## Lead notification email (CRM-neutral)

The website posts each lead to `/api/lead`. The Pages Function sends a notification email to `Christie@premierinsurancegrp.com` using Resend. No CRM is assumed or connected yet.

1. Create a Resend account and verify the sending domain `premierinsurancegrp.com` (or a dedicated sending subdomain such as `notify.premierinsurancegrp.com`).
2. Add the exact SPF/DKIM DNS records Resend supplies. Do not overwrite existing SPF; merge authorized senders into one SPF record if one already exists. Configure DMARC deliberately after reviewing existing email authentication.
3. Create a restricted Resend API key.
4. In Cloudflare Pages > Settings > Variables and Secrets, add production secrets/variables:
   - `RESEND_API_KEY` — encrypted secret from Resend
   - `LEAD_FROM_EMAIL` — a verified sender, e.g. `Premier Insurance Website <website@premierinsurancegrp.com>` (must be authorized by the verified domain)
5. Save and redeploy. Keep the API key out of `assets/config.js`, HTML, Git, and public environment variables.
6. Submit test leads from all five subdomains and the main site. Confirm the notification reaches Christie, reply-to points to the visitor, and the thank-you page appears.
7. Add Cloudflare WAF/rate-limiting and bot controls for `/api/lead`. Do not put sensitive personal information into analytics events.

If a CRM is selected later, add a server-side CRM adapter/webhook in `functions/api/lead.js` or a queue; do not expose CRM credentials in the browser. Preserve email notifications and only send data fields the CRM actually needs.

## Tracking configuration

Edit `assets/config.js` with the actual agency-owned identifiers:

- `GA4_ID`: Google Analytics 4 Measurement ID (`G-...`)
- `GOOGLE_ADS_ID`: Google Ads tag ID (`AW-...`)
- `GOOGLE_ADS_CONVERSION_LABEL`: conversion action label from Google Ads
- `META_PIXEL_ID`: Meta Pixel ID

The IDs are intentionally blank until supplied. After deployment, verify consent behavior, GA4 DebugView, Google Ads conversion diagnostics, and Meta Events Manager. Test a single lead conversion per completed form; do not mark button clicks as successful leads.

## Post-deployment checks

- Confirm every hostname uses the intended page and canonical URL.
- Confirm apex redirects to `www` and HTTPS is active.
- Confirm `/api/lead` works on each hostname; invalid origins and malformed submissions are rejected.
- Confirm email delivery and reply-to; test failed provider credentials without exposing secrets.
- Confirm UTM parameters and landing page arrive in the notification.
- Test mobile sticky buttons, phone links, accessibility, cookie consent and thank-you navigation.
- Submit sitemap `https://www.premierinsurancegrp.com/sitemap.xml` in Google Search Console and inspect all six canonical hostnames.
- Review privacy notice, insurance disclosures, agency name/address/phone, licensing disclosures and marketing claims with agency leadership/compliance counsel before launch.

## Current integration status

- Hosting target: Cloudflare Pages (one project)
- CRM: intentionally not selected; no CRM data is sent
- Lead notification recipient: Christie@premierinsurancegrp.com
- Email provider: Resend adapter included; requires verified sending domain and API key
- Analytics IDs: placeholders; require agency account IDs
- DNS, account permissions, production deployment and live end-to-end tests: require owner access
