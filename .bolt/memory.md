# Project memory

## Product intent & audience

- Dental practice website (Vite + React) for acorndentistry.co.uk featuring pricing/fees page.
- Membership plans via "PracticePlan": Maintenance Plan (£22.30) and Enhanced Maintenance Plan (£33.90), plus private treatment fees listing.
- Opening hours displayed; patients call the practice for emergency cover.
- Homepage is a key marketing surface; Google review/social proof content under consideration for it.

## Brand personality & voice

- Professional, reassuring healthcare tone; UK English (GBP pricing, day-first UK phrasing).

## Visual design & UX direction

- Section-based marketing layout (e.g., "Membership Options"); no formal design system captured yet.
- Opening hours synced across: contact page list, top bar strip, home footer, and JSON-LD structured data in index.html — keep consistent.
- Compact hours summary in top bar/footer ("Wed & Thu: 9:30AM–5PM | Sat: 9AM–5PM"); full detail on contact page.
- Site styling is custom, so visually "off-brand" embeds (e.g., Google's native review widget) are less suitable than styled alternatives.

## Decisions, constraints & rationale

- Opening hours: Wed & Thu 9:30–17:00, Sat 9:00–17:00; Mon, Tue, Fri, Sun closed. Emergency cover possible on closed weekdays — patients should call.
- Emergency-care reassurance wording added beneath contact page hours.
- Contact form uses Netlify Forms (replaced Supabase-edge + Resend email flow, removing the Resend key dependency):
  - Hidden duplicate form added in page HTML so Netlify detects it at deploy time.
  - Old form-sending helper, email sender, and related settings removed; DB/Supabase archive save removed from the send path.
  - Same success/error messages retained; emails configured via Netlify Forms settings; free tier = 100 submissions/month.
- SEO/meta overhaul completed on index.html:
  - 1200x630 OG/social image (~84 KB) replaces oversized 1.22 MB square logo (fixes LinkedIn size and WhatsApp <500 KB limit).
  - Title ~54 chars; OG titles/descriptions trimmed; added apple-touch-icon, PNG/SVG favicons, site.webmanifest, twitter:site, updated JSON-LD references.
- Deployment previously verified at acorndentistry.co.uk; Netlify Forms change goes live on next deploy — verify submissions arrive and re-check OG/social score afterwards.
- Build used as verification step; latest build passes.
- Watch for parsing errors in private treatment fees data structures (recurring issue previously fixed).
- Social links include a Facebook link (recently updated).
- Google reviews on homepage: user asked how to include them; advised options (Google embed vs styled third-party widget like Trustindex/Elfsight vs Google Places API). Recommendation given: styled third-party widget as best fit; awaiting user's choice before building the section. Note: any widget adds a third-party script.

## Open questions & assumptions

- Assume pricing figures and opening hours are current; confirm with practice on change.
- Emergency cover times on closed days unspecified — left as "call the practice".
- X/Twitter handle used in twitter:site not independently verified.
- Notification email address on Netlify account not confirmed — verify enquiries reach the practice after deploy.
- Google reviews: which approach user prefers, whether a Trustindex/Elfsight (or similar) account exists, and the practice's Google Business listing details — unconfirmed.
- Full site scope (pages beyond pricing/contact, booking flows) not yet confirmed.
- Deployment workflow undocumented; appears to be Netlify — confirm and verify live site after next deploy.
- Supabase project still exists; keep or remove is undecided.