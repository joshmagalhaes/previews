# Previews repo: demo website build spec

Served at https://joshmagalhaes.github.io/previews/<slug>/ once Pages is on (main branch, root).
One folder per prospect: `<slug>/index.html`, a single self-contained file (inline CSS/JS; Google Fonts allowed; no other external assets except optional Google Maps links).

## Must-haves for every demo
1. `<meta name="robots" content="noindex,nofollow">` in the head.
2. A slim, dismissible-looking but always present top banner, exactly:
   "Website concept prepared for {Business}. Not the business's official website." with a "Get this site" link to `#claim`.
3. Only facts that appear in the lead record (`agency-ops/leads/raw/*.json`): name, address, phone, hours, category, ratings and review counts *with platform named* (e.g. "4.6 on Yelp"). Never invent reviews, quotes, prices, staff names, awards, years in business or menu items. Where content is needed but unknown (menu, services, prices), show it clearly labelled as sample, e.g. a section heading "Menu (sample layout)" with neutral placeholder items like "Dish name / Description / $00".
4. Clear calls to action: tap-to-call, directions (Google Maps directions URL), hours, and the business's real ordering/booking link if one exists in the record.
5. A closing `#claim` section: "Like this design? It can be live on your own domain this week." with the agency contact element `<span data-agency-contact>Prepared by Axiom Digital Solutions. Questions? Just reply to the person who shared this link with you.</span>` (swap its text for the agency name/phone/email once those exist; never leave a raw `{{...}}` placeholder on a published page).
6. Distinctive design per business: pick colors/type from the business's world (cuisine, trade, culture). Not a reused template look. Animated but sleek; respects prefers-reduced-motion.
7. Mobile-first: no sideways scroll at 320px, nothing fixed over content except a slim header, 44px tap targets.
8. No photos of the business unless the owner supplied them; use CSS/SVG illustration instead.
9. No real-person images, no logos of other companies.

## QA before push
Playwright: 1440px and 375px widths, zero page errors, `scrollWidth == innerWidth`.
