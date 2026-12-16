# Project memory

## Product intent & audience

- Dental practice website (Vite + React) for acorndentistry.co.uk featuring pricing/fees page.
- Membership plans via "PracticePlan": Maintenance Plan (£22.30) and Enhanced Maintenance Plan (£33.90), plus private treatment fees listing.
- Opening hours displayed; patients call the practice for emergency cover.

## Brand personality & voice

- Professional, reassuring healthcare tone; UK English (GBP pricing, day-first UK phrasing).

## Visual design & UX direction

- Section-based marketing layout (e.g., "Membership Options"); no formal design system captured yet.
- Opening hours synced across: contact page list, top bar strip, home footer, and JSON-LD structured data in index.html — keep consistent.
- Compact hours summary in top bar/footer ("Wed & Thu: 9:30AM–5PM | Sat: 9AM–5PM"); full detail on contact page.

## Decisions, constraints & rationale

- Opening hours: Wed & Thu 9:30–17:00, Sat 9:00–17:00; Mon, Tue, Fri, Sun closed. Emergency cover possible on closed weekdays — patients should call.
- Emergency-care reassurance wording added beneath contact page hours.
- Contact form now uses Netlify Forms (replaced Supabase-edge + Resend email flow, removing the Resend key dependency):
  - Hidden duplicate form added in page HTML so Netlify detects it at deploy time (Netlify requirement).
  - Old form-sending helper, email sender, and related settings removed; DB/Supabase archive save removed from the send path.
  - Same success/error messages retained for patients.
  - Netlify emails submissions to the address on the site's Netlify account (configured in Forms settings); enquiries viewable under the Forms tab; free tier = 100 submissions/month.
- SEO/meta overhaul completed on index.html:
  - 1200x630 OG/social image (~84 KB) replaces oversized 1.22 MB square logo (fixes LinkedIn size and WhatsApp <500 KB limit).
  - HTML title ~54 chars; OG titles/descriptions trimmed to recommended lengths.
  - Added apple-touch-icon, PNG favicons, SVG favicon, site.webmanifest; twitter:site with practice's X handle; JSON-LD references new image files.
- Deployment verified previously at acorndentistry.co.uk matching project code; Netlify Forms change goes live on next deploy — afterwards verify form submissions arrive in Netlify dashboard/notifications and re-check OG/social score.
- Build used as verification step; latest build passes.
- Watch for parsing errors in the private treatment fees data structures (recurring issue previously fixed).
- Social links include a Facebook link (recently updated).

## Open questions & assumptions

- Assume pricing figures and opening hours are current; confirm with practice on change.
- Emergency cover times on closed days unspecified — left as "call the practice".
- X/Twitter handle used in twitter:site not independently verified as correct.
- Notification email address on the practice's Netlify account not confirmed — verify enquiries reach the practice after deploy.
- Full site scope (pages beyond pricing/contact, booking flows) not yet confirmed.
- Deployment workflow/pipeline undocumented; appears to be Netlify (given Forms choice) — confirm and verify live site after next deploy.
- Supabase project still exists (was active before this change); whether to keep or remove it is undecided.