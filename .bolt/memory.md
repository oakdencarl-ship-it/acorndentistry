# Project memory

## Product intent & audience

- Dental practice website (Vite + React) for acorndentistry.co.uk featuring pricing/fees page.
- Membership plans via "PracticePlan": Maintenance Plan (£22.30) and Enhanced Maintenance Plan (£33.90), plus private treatment fees listing.
- Opening hours displayed; patients call the practice for emergency cover.
- Homepage is a key marketing surface; Google review/social proof content under consideration for it.
- Contact enquiries go to acorndentist@gmail.com.

## Brand personality & voice

- Professional, reassuring healthcare tone; UK English (GBP pricing, day-first UK phrasing).

## Visual design & UX direction

- Section-based marketing layout (e.g., "Membership Options"); custom styling, no formal design system.
- Opening hours synced across: contact page list, top bar strip, home footer, and JSON-LD structured data in index.html — keep consistent.
- Compact hours summary in top bar/footer ("Wed & Thu: 9:30AM–5PM | Sat: 9AM–5PM"); full detail on contact page.
- Custom styling means "off-brand" embeds (e.g., Google's native review widget) are less suitable than styled alternatives.

## Decisions, constraints & rationale

- Opening hours: Wed & Thu 9:30–17:00, Sat 9:00–17:00; Mon, Tue, Fri, Sun closed. Emergency cover possible on closed weekdays — patients should call.
- Emergency-care reassurance wording added beneath contact page hours.
- Contact form migrated to a mailto-based flow (replaced Netlify Forms, which had earlier replaced Supabase-edge + Resend):
  - Form fields and design unchanged; on submit, the patient's default email app opens with the message pre-filled (name, contact details, service, message) addressed to the practice Gmail, with a helpful subject line.
  - Green confirmation explains what happened; fallback text tells patients to email directly or call if the app doesn't open.
  - Rationale: live testing showed Netlify returning "page not found" for every form post even after routing fixes — an account-side settings issue unfixable from code. Mailto removes that dependency; enquiries arrive as regular Gmail with no dashboard/notifications involved.
  - All Netlify Forms plumbing removed (hidden form marker, /contact redirect rule).
- SEO/meta overhaul completed on index.html:
  - 1200x630 OG/social image (~84 KB) replaces oversized 1.22 MB square logo (fixes LinkedIn size and WhatsApp <500 KB limit).
  - Title ~54 chars; OG titles/descriptions trimmed; added apple-touch-icon, PNG/SVM favicons, site.webmanifest, twitter:site, updated JSON-LD references.
- Build used as verification step; latest build passes. Mailto change goes live at next deploy — verify it works on the live site.
- Watch for parsing errors in private treatment fees data structures (recurring issue previously fixed).
- Social links include a Facebook link (recently updated).
- Google reviews on homepage: recommendation given — styled third-party widget (Trustindex/Elfsight) over Google native embed; awaiting user's choice. Note: any widget adds a third-party script.

## Open questions & assumptions

- Assume pricing figures and opening hours are current; confirm with practice on change.
- Emergency cover times on closed days unspecified — left as "call the practice".
- X/Twitter handle used in twitter:site not independently verified.
- Mailto approach caveat: relies on the patient having a configured desktop/mobile email app; some visitors may not. Watch feedback after deploy.
- Supabase project still exists (and prior Netlify Forms setup abandoned); cleanup undecided.
- Google reviews: user's preferred approach, whether a Trustindex/Elfsight account exists, and the practice's Google Business listing details — unconfirmed.
- Full site scope (pages beyond pricing/contact, booking flows) not yet confirmed.
- Deployment workflow undocumented; appears to be Netlify — confirm and verify live site after next deploy.