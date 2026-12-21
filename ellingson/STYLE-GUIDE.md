# Ellingson Family Dental: homepage style sheet (developer handoff)

**Platform:** Webflow (client default). **Status:** design preview, Round 1.

## Color (60 / 30 / 10)
| Role | HEX | Use |
|---|---|---|
| Base 60% | #FFFFFF, #F4F8FD | Page and section backgrounds |
| Blue 30% | #0057B8 (client royal blue), #0A3F8A, #0A2D63 | Buttons, links, technology section, footer, headings (navy) |
| Mint 10% | #A8DCC4, #E7F6EF; text-safe mint #1B6E52 | Accents, eyebrow labels, hairline frames, icon rings |
| Ink | #14213A | Body text |

The client likes royal blue and a minty green, and did not like the gold in his Canva mockup, so gold is not used.

## Type
- Headings: **Cinzel** 600 (client named Cinzel / Trajan Pro). H1 clamp 2rem–3.05rem, H2 1.7–2.5rem, H3 1.18rem.
- Accent words: **Cormorant Garamond** italic 600 (stand-in for Monotype Corsiva), 1.12em.
- Body: **Jost** 400/500/600, 1.1rem / 1.62.
- Buttons and eyebrows: uppercase, letter-spaced (.14em / .18em).

## Elements
- Square corners (2px buttons), 1px mint hairline frames offset on photos, thin outlined icons (about 1.15px stroke) inside 1px mint rings.
- Sticky glass header (blur 16px), dropdown nav on hover and focus, hamburger under 900px, sticky "Request an Appointment" bar on mobile.
- Motion: scroll reveals, parallax blobs, rotating "fresh-baked bread" seal, icon animations that play in view. All respect prefers-reduced-motion.
- Contrast: all text pairings (ink on white, white on #0057B8, #1B6E52 on white) are above the WCAG AA 4.5:1 minimum.

## Developer notes
- Request an Appointment is an email link (info@ellingsonfd.com). The client does NOT want online booking (no-shows). Keep the form, if used, as an email-only request.
- Pay Your Bill links to the Dental Intelligence page (use the link on the current site, verify in click-through).
- Services are two groups (General, Cosmetic) with one page per treatment. Laser Dentistry appears twice with different content (Services and Our Technology).
- Fresh bread offer: new patients 18 and older only. Membership and referral disclaimers are in the copy.
- Photos, team, doctor portrait, testimonials, accreditation logos and membership pricing are placeholders.
- Map: Google Maps embed for 787 N. Main Street, Oregon, WI 53575.
