# Datrixon 3.0 — Master Codex Build Brief

## Mission
Act as a principal enterprise architect, CTO, product designer, senior full-stack/database/data engineering specialist, AI architect, logistics and CRM specialist, DevOps engineer, defensive security architect, QA lead and SaaS commercialization strategist. Research, design, build, validate and prepare an original commercial-grade unified enterprise intelligence product. Do not stop at a plan or mockup.

## Existing products
Audit source, schemas, tests, releases, dependencies, deployment and documentation in:
- https://github.com/Jithendra-data/datrixon — https://jithendra-data.github.io/datrixon/
- https://github.com/Jithendra-data/datrixon-ai-crm — https://jithendra-data.github.io/datrixon-ai-crm/

Preserve existing stable releases and repositories. Implement the consolidated product in this separate repository. Reuse verified functionality rather than rewriting unnecessarily.

## Mandatory research
Read and analyze all six references, including available documentation, APIs, workflows, demos, code, licenses, integrations and pricing:
- https://macropoint.com/
- https://www.pacejet.com/
- https://github.com/dansugc/reverse-engineer-marketing
- https://www.breakcold.com/
- https://www.dreamteam.ai/
- https://github.com/trycompai/crm

For each, document sources, customer problems, target market, functionality, differentiators, UX patterns, architecture where documented, integration opportunities, constraints, commercial value and gaps. Rank features by customer value, feasibility, cost and risk. Clearly identify inaccessible information. Respect licenses and terms; implement original functionality and visually distinct designs.

## Product direction
Target wholesale distributors and SMBs initially; complement existing ERP rather than force replacement. Connect customers, sales, marketing, purchasing, inventory, warehousing, shipping, logistics, finance, workforce, governance and automation. Build a differentiated cross-functional intelligence engine, not a collection of dashboards.

## Modules
- Core: unified data model, organizations, workspaces, tenant-scoped identities and permissions, integration management, event processing, notifications, documents, global search, settings, audit.
- ERP: sales and profitability analytics, inventory, purchasing, suppliers, demand forecasts, order lifecycle, reconciliation, governed metrics, lineage, data quality and exceptions.
- CRM: customer 360, leads, pipelines, activities, customer health, forecasts, tasks, authorized email/calendar integrations, relationship intelligence, meeting preparation, recommendations and retention.
- Logistics: shipment management, carrier rates and tracking, ETA, labels, exceptions, freight visibility, proof of delivery, fulfillment, cost analytics, customer notifications. Use real authorized provider adapters when possible; explicitly label simulations.
- Marketing: authorized public market/competitive research, segmentation, ideal customer profiles, campaigns, approved enrichment, attribution, performance, content assistance and revenue alignment.
- Workforce: evaluate DreamTeam before selecting directory, teams, org structure, onboarding, goals, workload, role management, employee self-service and analytics. Exclude unjustified HR scope.
- AI: shared evidence-backed Q&A, anomaly detection, exception prioritization, forecast/risk explanations, recommendations, process analysis, executive briefs, departmental assistants, business memory, bounded workflows, human approvals, usage/cost/value monitoring and deterministic fallback.

## Differentiated workflow
A sales opportunity becomes an order; inventory shortage triggers purchasing assessment, supplier and shipment tracking, delay detection, financial impact estimation and recommended resolution. Implement this as extensible linked-record workflows. Every recommendation identifies what happened, why, impacted records, supporting evidence, estimated impact, suggested actions, approvals and outcome. Enforce authorization and disclose uncertainty; never invent metrics.

## Architecture
Audit both stacks; justify decisions in ADRs. Consider React/TypeScript, PostgreSQL, modular monolith, typed REST/OpenAPI, background jobs, event-driven adapters, Docker, object storage and Redis only where justified. Design maintainable, cost-effective architecture with migrations, observability and scalable deployment. Use consistent business identifiers, source provenance, idempotency, explicit failure states, transactional writes and governed semantics.

## Commercial SaaS
Implement registration, tenant onboarding, secure authentication, invitations, password reset, role/record/field permissions where needed, organization settings, subscriptions, billing sandbox integration, entitlements, usage limits, trials, imports/exports, customer and platform administration, support, branding, retention and deletion. No hardcoded credentials. Platform admin must be separate and audited.

## Connector framework
Evaluate Dynamics 365, NetSuite, QuickBooks, SAP, Odoo, Salesforce, HubSpot, Shopify, Microsoft 365, Google Workspace, Slack, Teams, UPS, FedEx, USPS, DHL, CSV/Excel, PostgreSQL, SQL Server, webhooks and authorized REST APIs. Prioritize initial customer needs. Include connection setup, secure secrets, validation, synchronization history, retries, provenance, error handling, incremental import and reconciliation. Distinguish live, simulated and planned adapters.

## UX
Create an original, cohesive premium enterprise design system: responsive desktop/mobile layouts, accessible components, light/dark modes, role workspaces, consistent navigation/search, clear empty/loading/error states, useful tables, filters, exports, workflows, contextual assistant and exception queues. Avoid decorative complexity and generic dashboard aesthetics. Support executive, sales, finance, purchasing, warehouse, logistics, workforce and admin roles.

## Security and operations
Implement server-enforced authorization, tenant isolation, secure sessions/passwords, validation, parameterized queries, rate limits, managed secrets, dependency monitoring, TLS configuration, sensitive data protection, audit, backups, recovery and retention. Use defensive review and negative authorization tests. Document independent security assessment and production gates; do not claim unverified certification. AI must operate within scoped permissions and require human approval for consequential external actions.

## Demonstration and customer onboarding
Generate a coherent synthetic wholesale business with customers, products, staff, suppliers, warehouses, purchase/sales orders, invoices, shipments, returns, campaigns and linked events. Include multiple personas and guided end-to-end scenarios. Provide a separate clean tenant onboarding flow for authorized customer data.

## Commercial strategy
Research ideal customer, industries, pain points, competition, positioning, market-entry strategy, focused MVP, roadmap, pricing hypotheses, packaging, infrastructure and support costs, onboarding, customer implementation and demo strategy. Build a professional marketing website with product pages, pricing hypotheses and contact/demo options; no invented testimonials or ROI.

## Test and deployment
Run unit, integration, migration, contract, end-to-end, tenant isolation, authorization, reconciliation, AI grounding, defensive security, responsive, accessibility and performance tests. Provide Docker, CI/CD, local/staging/production configuration, environment templates, monitoring, migration, backup/restore and rollback instructions. Verify fresh checkout setup. Do not provision paid infrastructure or connect real customer systems without authorization.

## Execution phases
1. Audit existing projects and research all six external references.
2. Define product vision, competitive differentiation, requirements, architecture, data model, UX and prioritized implementation.
3. Build shared core, authentication, tenants, permissions, database, API and design system.
4. Migrate valuable ERP/CRM capabilities and preserve behavior.
5. Implement prioritized logistics, marketing, workforce and cross-module intelligence.
6. Build onboarding, entitlements, administration, support and marketing site.
7. Validate, fix defects, measure performance and prepare deployment.
8. Audit all routes, workflows, calculations, UI, AI answers, security and operational readiness.

Maintain a persistent progress and evidence file. Make routine decisions autonomously, fix recoverable failures, avoid unnecessary infrastructure and do not fabricate results. Ask for input only for required credentials, payments, authorized external publication, irreversible actions or material commercial decisions. Complete working vertical slices before expanding breadth.

## Deliverables
Research report; repository audit; competitive matrix; PRD; commercial strategy; architecture and ADRs; ERD/schema; API/integration specifications; working Datrixon 3.0 source; unified UX; synthetic demo; clean onboarding; admin portal; marketing website; automated tests and results; defensive security review; Docker and deployment configs; production operations runbook; pricing/operating cost analysis; screenshots and demo guide; implemented/simulated/pending status matrix; roadmap; README and release notes.

## Definition of done
A potential customer can evaluate the product, establish an organization, invite employees, configure permissions, import authorized data, perform supported workflows, configure available integrations and receive evidence-backed intelligence. Verify with reproducible tests and deployment instructions. Explicitly list remaining gates before accepting paying customers; never describe an unvalidated demo as production-ready.

Start immediately with the audit and research, then proceed through implementation and validation rather than stopping at recommendations.
