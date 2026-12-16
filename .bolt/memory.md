# Project memory

## Product intent & audience

- Dental practice website (Vite + React) for acorndentistry.co.uk, featuring a pricing/fees page.
- Pricing includes membership plans: Maintenance Plan (£22.30) and Enhanced Maintenance Plan (£33.90), managed via "PracticePlan".
- Also includes private treatment fees listing.

## Brand personality & voice

- Professional, reassuring healthcare tone; UK English (GBP pricing).

## Visual design & UX direction

- Standard section-based marketing layout implied (e.g., "Membership Options" section on pricing page); no explicit design system captured yet.

## Decisions, constraints & rationale

- Live deployment at acorndentistry.co.uk verified to serve the current project build — live site matches project code (pricing, Membership Options section, syntax fix, Facebook link all live).
- Social links include a Facebook link (recently updated).
- A recurring syntax issue around the private treatment fees list was identified and repaired; watch for similar parsing errors in fee data structures.
- Build is used as the verification step for correctness; latest build passes with no errors and matches the last successful build.

## Open questions & assumptions

- Assume pricing figures (£22.30 / £33.90) are current; confirm with practice if they change.
- Full site scope (pages beyond pricing, booking/contact flows) not yet confirmed.
- Deployment workflow/pipeline not yet documented — assume deploys reflect latest build, but verify after future changes.