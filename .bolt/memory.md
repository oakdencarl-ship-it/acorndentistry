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
- SEO/meta overhaul completed on index.html:
  - New 1200x630 OG/social image (~84 KB) replaces oversized 1.22 MB square logo (fixes LinkedIn size and WhatsApp <500 KB limit).
  - HTML title shortened to ~54 chars; OG/social titles and descriptions trimmed to recommended lengths.
  - Added apple-touch-icon, 32x32/16x16 PNG favicons, SVG favicon, and site.webmanifest.
  - Added twitter:site with the practice's X handle; JSON-LD updated to reference new image files.
- Contact form fix: backend submission function referenced a stale/deleted Supabase project URL, causing generic errors on submit. Repointed to the project's active Supabase instance; insert verified with a test record (cleaned up afterwards). Form UI/fields were not at fault.
- Contact enquiry notifications sent via Resend email service to acorndentist@gmail.com; current sender is Resend's trial address ("onboarding@resend.dev") — emails may be spam-filtered/limited until a domain sender (e.g. @acorndentistry.co.uk) is verified with Resend. DB saves work independently of email delivery.
- Deployment verified previously at acorndentistry.co.uk matching project code; SEO and contact-form fixes go live on next deploy — re-verify both (OG score, form submission) afterwards.
- Build used as verification step; latest build passes.
- Watch for parsing errors in the private treatment fees data structures (recurring issue previously fixed).
- Social links include a Facebook link (recently updated).

## Open questions & assumptions

- Assume pricing figures and opening hours are current; confirm with practice on change.
- Emergency cover times on closed days unspecified — left as "call the practice".
- X/Twitter handle used in twitter:site not independently verified as correct.
- Full site scope (pages beyond pricing/contact, booking flows) not yet confirmed.
- Deployment workflow/pipeline undocumented; verify live site after next deploy.
- Resend domain verification pending — confirm who owns/sets up the practice's email DNS.