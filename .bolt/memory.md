# Project memory

## Product intent & audience

- Dental practice website (Vite + React) for acorndentistry.co.uk, featuring a pricing/fees page.
- Pricing includes membership plans: Maintenance Plan (£22.30) and Enhanced Maintenance Plan (£33.90), managed via "PracticePlan"; also private treatment fees listing.
- Site displays opening hours; patients can contact the practice by phone for emergency cover.

## Brand personality & voice

- Professional, reassuring healthcare tone; UK English (GBP pricing, day-first UK phrasing).

## Visual design & UX direction

- Section-based marketing layout (e.g., "Membership Options" section on pricing page); no explicit design system captured yet.
- Opening hours appear in multiple synced locations: contact page hours list, top bar strip, home page footer, and JSON-LD structured data in index.html for SEO. Keep these consistent when hours change.

## Decisions, constraints & rationale

- Opening hours updated: Wednesday & Thursday 9:30–17:00, Saturday 9:00–17:00; Monday, Tuesday, Friday (and Sunday) Closed. Emergency cover can be offered on closed weekdays as required — patients should call the practice.
- Emergency-care wording added beneath the contact page hours to reassure patients despite closed days.
- Compact hours summary ("Wed & Thu: 9:30AM–5PM | Sat: 9AM–5PM") used in top bar and home footer; full detail lives on the contact page.
- Live deployment at acorndentistry.co.uk verified to serve the project build; live site matched project code as of last check.
- Social links include a Facebook link (recently updated).
- A recurring syntax issue around the private treatment fees list was identified and repaired; watch for similar parsing errors in fee data structures.
- Build is used as the verification step for correctness; latest build passes with no errors.

## Open questions & assumptions

- Assume pricing figures (£22.30 / £33.90) and new opening hours are current; confirm with practice if they change.
- Exact times/availability for emergency cover on closed days not specified — left as "call the practice" wording.
- Full site scope (pages beyond pricing/contact, booking flows) not yet confirmed.
- Deployment workflow/pipeline not yet documented — hours changes are in the project but go live only on next deploy; verify after deployment.