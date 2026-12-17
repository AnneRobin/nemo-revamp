# Nemo revamp

Nemo is an internal desktop tool used by Decathlon product and development teams across countries. This project aims to simplify workflows, make commercial messages more effective and help teams work more efficiently. The immediate research focus is sticker creation and management; product unavailability must also be considered.

## Product scope

- **Commercial messages:** create and manage short messages, such as "Last Chance" or "Second Life", displayed on product images.
- **Unavailable products:** temporarily deactivate products for legal, quality or marketing reasons, including when products are out of stock.
- **To confirm:** the [2024 roadbook](<Nemo%20Roadbook.pdf>) also describes URL redirects and a planned migration to Contentstack. These are historical references, not confirmed scope or current architecture for this revamp.

The tool is desktop-only; this describes the **internal tool**, not necessarily the customer-facing channels where its output appears. The 2024 roadbook describes SKU deactivation across web and app; verify current behavior.

## Personas

See [provisional personas](_spec/personas.md). They represent needs and behaviors, not named individuals or validated market segments. Update them as research progresses.

## Domain Vocabulary

| Term | Working definition |
| --- | --- |
| Sticker / commercial message | A short commercial message displayed on a product image. The design system also uses "sticker" more broadly for short status, category or attribute labels. |
| Local / United sticker | Sticker categories shown in Nemo and referenced in the survey. Their ownership, reuse and display rules need confirmation. |
| Commercial message label | The internal identifier used to find or reference a commercial message. |
| Commercial message type | A category of message in the prototype, such as temporary or price. Confirm the final controlled values. |
| Display text | The customer-facing text configured for a sticker, shown separately by locale in the prototype. |
| Associated products / product rules | The SKU, model or supermodel set, or rule-based criteria, that determine which products receive a commercial message. |
| Active / inactive | Whether a commercial message is enabled. Active status does not replace start and end dates. |
| SKU / disabled SKU | A product identifier / a SKU deactivated from customer-facing digital channels. Confirm the exact identifier and channel behavior. |
| Product targeting | Selecting which products a sticker applies to. |
| Sticker priority | The rules determining which sticker takes precedence when messages compete; confirm the current rules. |
| OneShop | A Decathlon e-commerce platform being standardized across markets. Twenty-four countries currently using it are expected to join Nemo, according to the project brief. |
| CMS | Content management system. The older roadbook references Contentstack as a planned destination; current boundaries need confirmation. |

## Research

### Current evidence and limitations

**Survey snapshot: 17 December 2026.** The [survey](https://docs.google.com/forms/d/e/1FAIpQLSe_0zcXX0Ph8JWOjF5QQdUtlWYHMUjMh2QZCL3wcgt5-v3fMw/viewform) focuses on commercial messages; the linked [responses](https://docs.google.com/spreadsheets/d/1POFEJK86oGb_tmPMxu0i6p0BcvD8IlQoUmvAyJQZGms/edit?gid=707799272#gid=707799272) contained 14 responses from 10 countries. This is an open, self-selected sample, not a representative prevalence estimate. No responses from Ireland, France or Spain were present in this snapshot. Do not treat individual suggestions as established requirements.

- Respondents create or edit messages several times a week (1), several times a month (7), or a few times a year (6). All rated their comfort 3–5 out of 5; infrequent or less confident users may be underrepresented.
- Asked to choose one time-saving improvement, 5 selected live preview, 3 a targeted-product summary, 3 clearer scheduling, 2 a cleaner list and 1 faster search.
- Five respondents selected incorrect timing among issues experienced in the past six months; two selected wrong product targeting and two reported unexplained non-display. Multiple issues could be selected. Five chose "none of the above".
- Free-text feedback mentions product identification and bulk import, publication delays, conflicting priorities, color and character limits, multilingual adaptation, links, and measuring message value. These are reported needs or hypotheses, not confirmed root causes.
- **Data quality:** the difficulty question says 1–5 but the sheet includes values of 6; do not calculate or compare difficulty scores until the form configuration and meaning of 6 are checked.
- **Deadline discrepancy:** the brief says close on **21 December 2026**, while the form description asks for responses by **18 December**. Confirm and align communication before closure.

### Research plan and decisions

1. **Scope and baseline:** confirm the users, stakeholders, business outcomes, boundaries between Nemo and other tools, current sticker and SKU workflows, permissions, markets and integrations. Record existing task-time, error and support baselines where available.
2. **Close and synthesize the survey:** resolve the deadline and scale discrepancies, export the final results after closure, document response counts and coverage, and revisit these insights and personas. Do not infer unmet needs from non-response.
3. **Explore journeys:** conduct the planned **5 January** focus group with marketing participants from Switzerland (multilingual), Ireland (OneShop), France and Spain (large sales operations). The year is assumed to be **2027** based on the project timeline; confirm it. Map real creation, targeting, scheduling, review and correction journeys, and ask about handoffs and disabling SKUs without assuming the sticker survey covers that workflow. Discuss differences between countries and invite quieter perspectives.
4. **Fill gaps:** supplement the group with task observation or interviews across infrequent users, relevant product and development roles, and incoming OneShop countries. Validate accessibility, localization, permissions, exception handling and operational dependencies.
5. **Define and prioritize:** turn observed problems into opportunity statements; rank by user impact, frequency, risk, feasibility and evidence strength. Agree on the first release, exclusions, ownership and measurable success criteria with stakeholders.
6. **Design and test:** use the [developer prototype](https://stitch.google.com/projects/10269466093104637700) as a starting hypothesis, not a validated solution. Test representative desktop tasks across roles and countries; iterate on comprehension, errors, task completion and time.
7. **Deliver and learn:** plan implementation, country onboarding and migration with operational owners; instrument agreed measures, monitor support and outcomes, and refine after rollout. Validate commercial impact through appropriate experiments, not solely interface adoption.

The [2027 commitments](<Goals%20and%20Key%20Commitments.pdf>) place commercial-message workflow and display-rule improvements within a broader merchandising roadmap. The shared roadmap also mentions CSAT, operational efficiency and incremental GMV targets across multiple initiatives; these are **not Nemo-only baselines or attributed results**. The [2027 vision](<Vision%20%E2%80%94%20Prepare%202027.pdf>) highlights experimentation, learning and measurement; translate these into specific Nemo measures during scoping.

### Design considerations to validate

- The local [`stitch_refonte_gestion_messages_commerciaux`](stitch_refonte_gestion_messages_commerciaux) prototype presents an operational workflow with:
  - All / Local / United scope tabs and a show-only-active filter.
  - A commercial-message list with create, edit, enable/disable, start and end date, preview and delete actions.
  - A create/edit form for label, type, display text and start/end dates.
  - Associated-product rules based on SKU ID, SKU code, model ID or supermodel ID.
  - Search for associated products, file import, rule/value management and an explanation of why a SKU matches or does not match.
- Treat these screens as a preliminary design hypothesis. Validate field names, rule semantics, business permissions, matching behavior and delete/disable safeguards with users and engineering before defining requirements.
- The prototype foundation uses **Decathlon Vitamin Play foundations applied on Ant**, with Inter typography, a desktop-first operational layout, 4px/soft component radii, capsule status pills and explicit focus states. Its local [`DESIGN.md`](stitch_refonte_gestion_messages_commerciaux/decathlon_vitamin_play/DESIGN.md) is a visual implementation reference, not a complete component specification.
- The [Vitamin Play sticker documentation](https://www.decathlon.design/components/web/sticker?tab=design) should be used for sticker behavior and design conventions. It currently redirects to the authenticated Welcome to Vitamin Play view in this environment. The [shared Vitamin Play/Ant playground](https://jubilant-couscous-qroo192.pages.github.io/) is available for implementation exploration, but access may require Decathlon authentication.
- The [sticker design-system document](<Stickers%20-%20Commercial%20Message%20-%20NEMO%20-%20Documentation.pdf>) describes concise, reusable labels and advises displaying only one sticker when a product is first presented. Investigate reported requests for multiple stickers and links against current component and display rules; do not assume they are supported.
- The local PDFs were reviewed using text extraction and on-device OCR. Page 2 of the sticker documentation was not legible in the OCR output and should be reviewed visually before relying on its contents.
- The [OneShop case study](https://showmetherex.com/feedback/standardisation-et-optimisation-de-la-plateforme-e-commerce-oneshop-chez-decathlon) describes standardization across formerly forked country platforms, alongside local constraints. It provides context, not evidence of incoming countries' specific Nemo workflows. Identify their needs and onboarding readiness directly.
- The online Stitch project shell was not inspectable, but the exported local screens and their OCR text provide a reviewable artifact. Its interactions and design decisions remain unverified until usability testing.

### Maintaining this research

Keep the research snapshot dated, link sources, distinguish direct observations from hypotheses and decisions, and update this section, the vocabulary and [personas](_spec/personas.md) after each research milestone. Preserve anonymous reporting and avoid copying identifiable survey responses into project files.

## Sources

- Project brief and [survey](https://docs.google.com/forms/d/e/1FAIpQLSe_0zcXX0Ph8JWOjF5QQdUtlWYHMUjMh2QZCL3wcgt5-v3fMw/viewform) / [response sheet](https://docs.google.com/spreadsheets/d/1POFEJK86oGb_tmPMxu0i6p0BcvD8IlQoUmvAyJQZGms/edit?gid=707799272#gid=707799272)
- [Nemo Roadbook, 2024](<Nemo%20Roadbook.pdf>); [Stickers design-system documentation](<Stickers%20-%20Commercial%20Message%20-%20NEMO%20-%20Documentation.pdf>); [2027 goals and commitments](<Goals%20and%20Key%20Commitments.pdf>); [Prepare 2027 vision](<Vision%20%E2%80%94%20Prepare%202027.pdf>)
- [Developer prototype](https://stitch.google.com/projects/10269466093104637700) (not inspectable in this review); [OneShop case study](https://showmetherex.com/feedback/standardisation-et-optimisation-de-la-plateforme-e-commerce-oneshop-chez-decathlon)
- [Local commercial-message prototype](stitch_refonte_gestion_messages_commerciaux); [Vitamin Play sticker documentation](https://www.decathlon.design/components/web/sticker?tab=design); [Vitamin Play foundations applied on Ant](https://jubilant-couscous-qroo192.pages.github.io/)
