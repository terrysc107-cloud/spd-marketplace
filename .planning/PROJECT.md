# SPD Marketplace Kickoff

## Project Name

SPD Marketplace

## Product Type

Marketplace

More specifically:
- curated B2B expert marketplace
- managed RFP and brokerage platform
- healthcare operations sourcing product

## Who It Serves

Primary:
- hospitals
- surgery centers
- health systems
- sterile processing and perioperative leaders seeking specialized outside expertise

Secondary:
- independent sterile processing and perioperative consultants
- small expert firms

Internal:
- broker/admin operators managing intake, matching, trust, and enterprise sourcing

## Core Problem

Facilities need high-trust access to specialized sterile processing and perioperative expertise, but traditional consulting options are often expensive, opaque, slow to scope, and poorly matched to narrow operational needs.

Independent experts also lack a strong, credible channel for being discovered, compared, and contracted without being absorbed into large consulting firms.

## Core Outcome

A facility with a sensitive or urgent operational need can quickly submit a project, stay anonymous if needed, receive qualified expert matches, compare proposals, and engage the right consultant with confidence.

## Primary User Journey

Facility-first launch journey:

1. Land on the site and understand the trust promise
2. Start a project intake
3. Choose category, urgency, budget, and anonymous/public visibility
4. Submit requirements
5. Receive curated expert matches or proposals
6. Select an expert
7. Track contract, milestones, and delivery

## Secondary User Journeys

Consultant journey:

1. Apply to join the curated network
2. Build a profile with specialties, credentials, case studies, and availability
3. Get verified
4. Receive or browse qualified opportunities
5. Submit proposals
6. Complete work and build reputation

Broker/admin journey:

1. Review new project intake
2. Decide self-serve versus managed RFP routing
3. Invite vetted experts
4. Compare bids
5. Support award and milestone flow

## What Must Feel Excellent

- trust and credibility
- anonymous intake for sensitive projects
- clarity of project intake
- expert quality signals
- broker/admin control for manual matching
- clean and executive product tone

## What Can Wait

- open marketplace scale
- advanced subscriptions
- AI matching claims
- deep analytics
- complex automation
- broad public directory behavior
- nonessential social/network features

## Likely Technical Shape

App model:
- Next.js 15 App Router
- Supabase Auth with `@supabase/ssr`
- Supabase Postgres with RLS
- Tailwind CSS + shadcn/ui
- Vercel deployment
- DAL pattern for all database access

Role model:
- facility user
- consultant
- broker
- admin

Suggested route groups:
- `(marketing)`
- `(auth)`
- `(facility)`
- `(consultant)`
- `(broker)`
- `(admin)`

Core data domains:
- users
- facilities and facility users
- consultants
- consultant specialties and credentials
- projects and project requirements
- proposals
- contracts and milestones
- payments
- conversations and messages
- reviews
- managed RFP workflows

## Risks

- liquidity risk before enough experts and facilities exist
- overbuilding software before manual deal flow is proven
- making the product feel like a freelancer marketplace instead of a trusted expert network
- legal and trust architecture lagging behind product flow
- trying to serve facility, consultant, and admin equally on day one

## Recommended First Phase

Phase 01: Product Clarity

The biggest risk is strategic sprawl, not lack of code.
We need to lock:
- primary launch user
- true MVP
- what is manual versus automated
- what monetization is live at launch versus delayed

## Chief Builder Decision

- active phase: Phase 01 - Product Clarity
- lead agent: Product Architect
- support agents: Scout, Chief Builder

## Build-System Alignment

Use `masterbuilder` as the execution discipline for this repo because it is greenfield.

Use `north-star-os` defaults for:
- stack
- architecture
- project conventions
- cross-project context

Use `GSD` later for implementation-heavy phases once the roadmap is locked.
