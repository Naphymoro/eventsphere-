# EventSphere: Administrator and User Guide

EventSphere runs equally on phones, tablets, and desktops: the navigation rail becomes a drawer, tables scroll, modals and drawers go full width, and touch targets are sized for fingers. EventSphere is a fully responsive (desktop, tablet, and phone) event intelligence platform for planning, budgeting, delivering, and financially closing workshops, conferences, short courses, executive training, public lectures, scientific meetings, summer schools, and multi-partner events. It runs as a single file (EventSphere.html) in any modern browser. All computation is local and deterministic; nothing shown is mocked.

## 1. Getting started

1. Open EventSphere.html in Chrome, Edge, or Firefox.
2. Go to Settings and enter your organisation name, address, base currency, invoice prefix, and default VAT rate. These appear on every printed invoice, report, and certificate.
3. Go to Currencies and align the rate table with your treasury source (OANDA, central bank, or finance office), recording the as-of date.
4. Review Rate libraries. The institutional default library ships with editable benchmarks including the tutor planning rate of USD 200 per day. Add UN, World Bank, AfDB, or house scales as separate libraries.

Your workspace is stored in the browser. Export a JSON backup from Settings regularly; import restores or moves a workspace to another machine.

## 2. The event lifecycle

Concept → Budget and costing → Funding posture → Pricing → Scenario modelling → Approval → Registration → Travel → Programme → Procurement → Delivery → Payments and invoicing → Revenue sharing → Financial close-out → Reporting.

Costing comes first, then the funding decision: after budget lines exist, the organiser must classify the event as fully sponsored (participants pay nothing), partially sponsored (a mix of sponsorship and fees), or self sponsored (fee-funded). The Funding tab computes coverage from confirmed sponsorship, projected fees, and other income against the cash budget, recommends a posture from the numbers, and the budget cannot be submitted for approval until a posture is set. The decision is audit-logged with the coverage figures at the moment of the decision, and appears on the pulse strip and the overview.

The buttons at the top of every event drive this workflow. Each transition is permission-gated and written to the audit trail. Approving a budget snapshots the exchange-rate table onto the event so historical figures never drift when rates are later updated.

## 3. Roles and permissions

Thirteen roles are supported: Administrator, Event Organiser, Programme Manager, Finance Officer, Procurement Officer, Travel Coordinator, Approver, Lecturer, Facilitator, Tutor, Participant, Sponsor, Partner Institution. Switch the acting role at the bottom of the left rail. The permission matrix governs who can create and edit events, edit and approve budgets, manage registration and travel, raise and approve procurement, record finance entries, close events, view the audit trail, and edit settings. In a hosted deployment the same matrix maps onto authenticated user accounts.

## 4. Budgeting and costing

Each budget line has a category (flights, visas, accommodation, venue, transport, meals, per diem, lecturer fees, facilitators, tutors, consultants, branding, communication, AV, excursions, insurance, contingency, taxes, miscellaneous), a cost type (fixed, variable, semi-variable, indirect, in-kind, sponsored, recoverable), a basis (flat, per participant, per day, per participant-day), a unit cost, a quantity, and a currency. Lines can be seeded from any rate library and remain fully editable. In-kind lines are valued but excluded from cash totals; sponsored lines are cash costs covered directly by a named sponsor.

## 5. The pricing engine

From the live budget and revenue plan, EventSphere derives: cost per participant, cost per participant-day, cost per training hour, contribution per participant and contribution margin, break-even attendance, break-even registration fee, minimum viable attendance (including the target surplus), projected surplus or deficit, funding gap, ROI, and cost recovery ratio. Free, subsidised, sponsored, partially sponsored, and fully commercial events are all supported; the paying-share field handles mixed audiences where only some participants pay. The fee sensitivity table shows what happens at 50 to 150 percent of the current fee.

## 6. Scenario modelling

Scenarios store only overrides: attendance, fee, duration, total sponsorship, cost multipliers per category, and exchange-rate stress per currency. They are applied to the live budget at view time, so scenarios never go stale. Toggle scenario chips to compare any set side by side with deltas against the base plan, and print the comparison from Reports.

## 7. Revenue sharing

Four models are configurable per event: cost recovery then surplus sharing, gross revenue sharing, net surplus sharing, and weighted contribution. Host institution and management fees (as percentages of revenue), sharing weights, documented partner costs, and minimum guarantees are all supported; tiered arrangements are expressed through weights plus guarantees. The settlement statement shows the full waterfall and switches automatically from plan projections to recorded actuals once the event is delivered.

## 8. Registration and CRM

Register participants with category (standard, student, speaker, sponsored, partially sponsored, institutional, VIP, organiser), fee due, and payments. Capacity is enforced: registrations beyond planned attendance join the waiting list and can be promoted when seats open. Each participant has a QR badge encoding only their check-in code (no personal data). Certificates print per participant with hours computed from the programme parameters. The communications tool composes confirmation, payment reminder, joining instruction, and waiting-list messages from live event data and opens your mail client with the audience in BCC, keeping sending inside your institutional mail system.

## 9. Travel and logistics

Track per traveller: route, arrival and departure, visa status (with a 30-day escalation check by the advisor), hotel, and flight, accommodation, and transfer estimates. Maintain a hotel comparison table per event and city transport guidance (e-hailing providers, airport transfer prices, per-km rates) in Settings; both feed printed personal itineraries, which also include the traveller's programme.

## 10. Programme builder

Build the timetable per day and per room or parallel track. Drag sessions between rooms; clashes in the same room and time are detected and require confirmation. Session kinds cover sessions, breaks and meals, networking and excursions, and transport blocks. Print the official programme from the tab or from Reports.

## 11. Procurement

Purchase requests carry sequential references and move submitted → approved → ordered → received (or rejected). Approved and ordered requests count as commitments. Receiving a request records the expense automatically against the right budget category.

## 12. Financial management

Record invoices (sequentially numbered, multi-line, VAT-aware, printable), credit notes, incoming and outgoing payments, and expenses, each in any configured currency. Budget vs actual is tracked by category with variance and consumption bars. Financial close-out is blocked until every invoice is settled, credited, or cancelled and every purchase request resolved; closing locks the event, records the final surplus, and generates the audit-ready close-out pack including the final settlement on actuals.

## 13. The AI council: a mixture of experts

Intelligence is a council of ten domain experts, one per part of the app: Costing, Funding and Sponsorship, Pricing, Risk and Scenarios, Revenue Sharing, Registration, Travel and Visas, Programme, Procurement, and Finance and Close-out. Each expert owns its own deterministic rule set and a gating function that scores its relevance from 0 to 1 based on the event's lifecycle stage and data, so the Costing Expert dominates during planning while the Registration and Finance Experts take over around delivery. Findings are aggregated across the council weighted by relevance, and every finding carries the responsible expert's name wherever it appears (dashboard, overview, submission gate, AI council tab). Example rules per expert: the Funding Expert tests the declared posture against reality (a "fully sponsored" event with only 21% confirmed sponsorship coverage is a high-severity finding) and flags plans leaning on unconfirmed pipeline; the Risk Expert demands a downside scenario and an FX stress test when over 30% of the budget sits in foreign currency; the Registration Expert raises the alarm when confirmations are below half of plan inside three weeks; the Procurement Expert stops new commitments when spend plus commitments pass the approved budget.

The Ask panel routes each question to the two highest-scoring experts (keyword matching plus stage gating) and Claude answers as that panel, each expert giving a labelled contribution and a consensus line. When the endpoint is unreachable, the routed experts answer directly from their deterministic rules, and metric questions (break-even, contribution margin, funding gap, cost recovery, ROI) always receive the exact formula with this event's numbers. Drafting tools generate invitation letters, procurement checklists, budget narratives, and savings reviews from real event data.

## 14. Reports

Eight report packs generate live from the event record and open in a print view (use the browser print dialog to save as PDF): budget report, scenario comparison, participant register, travel manifest, programme, financial reconciliation, settlement statement, and the close-out report.

## 15. Audit trail and data

Every material change is recorded with timestamp, acting role, action, entity, and event context, and is included in JSON backups. Approved budgets keep their exchange-rate snapshot. The Erase workspace action is Administrator-only and confirmed twice by design.

## 16. Deployment notes

EventSphere ships as an offline-first single file: open it from disk, an intranet share, or any static web host; no build step, database server, or installation is required. Its data model (one JSON document per workspace), permission matrix, and computation engines are deliberately structured so the same logic can be lifted behind a FastAPI or Node service with real authentication, a shared database, and a live OANDA rate feed when multi-user hosting is needed; the JSON backup format is the migration path.
