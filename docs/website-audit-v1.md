# atotsm website — expert-method audit v1

**Date:** 2026-12-04  
**Artifact reviewed:** `index.html` on `independent-practice-preview-v1`  
**Review type:** Independent, standards-based desk audit using specialist review lenses.  
**Important limitation:** This is not a review performed or endorsed by named external professionals. The panel below represents distinct expert disciplines and applies published standards and established methods. No real visitor research, formal accessibility certification, legal review, or production analytics audit has yet been performed.

## Executive finding

The new direction is substantially stronger than the superseded homepage because it gives visitors two separate maps:

- **What the practice investigates:** Usurology, Ikigaiology and Aiology.
- **How people can relate to the practice:** Discover, Conversation, Support and Collaborate.

This keeps the work broad without making the visitor decode a catalogue of every project. The site also avoids claiming that all ideas are proven or that every project is complete.

**Current expert-method score: 8.2/10.** This is a reasoned design/content assessment, not a measured conversion or user-satisfaction score. The earlier 8.9/10 estimate described the proposed architecture; this audit scores the actual first website implementation and is deliberately more demanding.

## Specialist review panel

| Specialist lens | Score | Main finding |
|---|---:|---|
| Independent brand strategist | 8.7 | A distinctive, coherent identity is emerging. The opening statement is memorable but could become more concrete about the value a visitor receives. |
| Information architect | 8.6 | The separation between the three Ologies and four engagement paths is the strongest structural decision. Deeper pages and a fuller work index are still needed. |
| UX researcher / interaction designer | 8.2 | The homepage gives multiple entry points and a simple hierarchy. The project route now states that the first step is a paid conversation and explains what is agreed before work begins. |
| Editorial and content designer | 7.8 | The copy is more restrained and navigable. Some coined terms still need plain-language explanations and examples. |
| Conversion and offer strategist | 7.8 | The €35 call is clear and links to the existing Gumroad product. Support is explained through the free product's optional contribution. Commissioning now has an explicit paid first step and a written-scope explanation. |
| Accessibility specialist | 8.0 | Contrast and keyboard-navigation corrections have been made in the current branch. Static contrast calculations for the principal text combinations now clear WCAG AA thresholds: body text on parchment 5.01:1, small muted labels 4.76–5.55:1, parchment on charcoal 11.86:1, and amber on charcoal 7.11:1. The large display accent is 3.81:1 and is used only at large-heading size. This is not a WCAG conformance claim; screen-reader, zoom, keyboard-only and assistive-technology testing remain outstanding. |
| Technical SEO specialist | 7.8 | Title, description, canonical URL and Open Graph metadata are present. A favicon, sitemap, robots policy and page-specific metadata should follow as the site expands. |
| Web performance / engineering reviewer | 9.0 | Lightweight static HTML/CSS/JS, no framework, no remote font dependency and no tracking scripts. The mobile navigation includes a no-JavaScript fallback. Production deployment checks remain outstanding. |
| Privacy and trust reviewer | 9.0 | No forms, trackers or analytics are introduced. External links use safe new-tab attributes. A concise privacy notice should be added if analytics, forms, mailing lists or other data collection are introduced. |
| Research-integrity / claims reviewer | 8.8 | Project descriptions distinguish research, concepts, experiments and prototypes. Claims are not presented as independently established findings. More visible project-status detail would strengthen this further. |

## High-priority corrections made

1. Added a skip-to-content link and a visible keyboard focus treatment.
2. Improved low-contrast small text colours against the parchment background.
3. Added accessible navigation labelling and an explicit mobile-menu button label.
4. Made the mobile navigation degrade to visible links when JavaScript is unavailable.
5. Marked the abstract orbital decoration as decorative for assistive technology.
6. Added canonical, Open Graph and social-sharing metadata.
7. Removed the €75 offer from the public page because it is not currently listed as a live Gumroad product. It should return only when the corresponding checkout and wording are ready.
8. Clarified that the existing free Gumroad resource supports optional contributions, and that support does not buy a call, project work or privileged access.
9. Preserved the distinction between independent support and commissioned collaboration.
10. Kept project descriptions cautious and status-aware.
11. Removed the superseded homepage's unused CSS and JavaScript from the active branch; their prior versions remain recoverable in Git history.
12. Added a dedicated project-conversation route with a paid first step and a written scope checkpoint.

## Remaining issues before calling the site mature

### P1 — Resolved in this iteration

- **Project enquiries:** Commissioning now has a clear first step: a paid 30-minute conversation. The page explains that scope, responsibilities, timeline and payment are clarified in writing before work begins. This deliberately filters for serious enquiries. No contact address or form has been invented.
- **Offer clarity:** The €35 call is live. The €75 combined call/contribution arrangement is not displayed until its purchase route is real. The existing free Gumroad resource supports optional contributions, so a separate support checkout is not a launch dependency.

### P2 — Important next iteration

- **Project evidence:** Add 3–6 substantial project pages with a clear status label, what exists, what remains uncertain and where a visitor can explore the work.

- Add a short author/practice note in the user's own voice. Do not invent biography, credentials, testimonials or institutional affiliations.
- Explain the coined terms Usurology, Ikigaiology and Aiology in plain language on dedicated pages.
- Build a navigable selected-work index so the homepage is an entry point, not the entire body of work.
- Add a clear statement about how collaboration is scoped, what happens before payment and what the user does not promise.
- Consider a Dutch-language version when the English information architecture is stable.

### Validation still required

- Test on real Android and desktop browsers at narrow, medium and wide widths.
- Test keyboard-only operation and screen-reader reading order.
- Run automated accessibility checks, then manually inspect contrast, focus visibility, target sizes, headings and link purpose.
- Run Lighthouse or an equivalent performance/SEO/accessibility audit against the deployed URL.
- Conduct short comprehension tests with people who do not already know the work. Ask them what atotsm does, what the three Ologies mean, and how they would take their next step.
- Verify every live checkout and external destination after deployment.

## Standards and methods used

- [W3C — Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG/)
- [Nielsen Norman Group — 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [GOV.UK — Understand content design](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/plan-manage-content/understand-content-design/)
- [GOV.UK — Government Design Principles](https://www.gov.uk/guidance/government-design-principles)
- [Google Search Central — SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)

## Release recommendation

**Suitable for a controlled first release after the owner confirms the project-enquiry route and the final visual review.** It is not yet defensible to claim 99th-percentile quality, WCAG conformance, validated audience fit or proven conversion performance. The next step is real-world testing and iteration, not adding more claims or decoration.
