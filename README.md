# EventSphere

An event intelligence platform for planning, budgeting, delivering, and financially closing workshops, conferences, short courses, summer schools, and multi-partner institutional events. Ships as a single self-contained HTML file: no build step, no server, no installation.

**Open `EventSphere.html` in any modern browser to run it.** Works offline; data lives in the browser with JSON export/import for backup and migration.

## Capabilities

- Full lifecycle workflow: Concept, Budget and costing, Funding posture, Pricing, Scenarios, Approval, Registration, Travel, Programme, Procurement, Delivery, Finance, Revenue sharing, Financial close-out, Reporting
- Budgeting with 7 cost types, 4 cost bases, editable benchmark rate libraries, and multi-currency with audit-stable FX snapshots at approval
- Funding-first design: after costing, each event is classified fully, partially, or self sponsored, with computed coverage and a recommendation; budget submission is blocked until the posture is set
- Commercial pricing engine: cost per participant / participant-day / training hour, break-even attendance and fee, minimum viable attendance, contribution margin, funding gap, ROI, cost recovery, fee sensitivity
- Overlay-based scenario modelling with side-by-side comparison, category multipliers, and FX stress
- Four revenue-sharing models with host and management fees, weights, minimum guarantees, and printable settlement statements that switch to actuals after delivery
- Registration and CRM with capacity-enforced waiting lists, QR badges, check-in, certificates, and mail-client communications
- Travel and visas, hotel comparison, drag-and-drop programme builder, procurement with commitments, invoices, payments, budget-vs-actual, and audit-ready close-out
- Mixture-of-Experts intelligence: a council of 10 domain experts, each with deterministic rules and a lifecycle-gated relevance score; questions route to the top experts, answered as a panel by Claude (with per-expert offline fallback)
- 13-role permission matrix, append-only audit trail, fully responsive down to phone widths

## Documentation

See [docs/EventSphere_Guide.md](docs/EventSphere_Guide.md) for the full administrator and user guide.

## Notes

- The AI panel calls the Anthropic API when reachable; all other intelligence is deterministic and runs locally.
- Payments and invoices are tracked and printed, not gateway-processed; exchange rates are an editable table with a snapshot-at-approval discipline.
- The data model, permission matrix, and pure-function engines are structured to lift behind a hosted backend (FastAPI, shared database, live FX feed) when multi-user deployment is needed.
