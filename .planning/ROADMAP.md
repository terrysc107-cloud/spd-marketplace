# SPD Marketplace Roadmap

## Recommended Execution System

This repo should start in the `masterbuilder` system, not GSD.

Reason:
- greenfield repo
- product still needs clarity decisions
- multiple user roles and trust workflows need clean sequencing

After the product shape is stable, GSD can be used inside later implementation phases.

## Phase 01 - Product Clarity

Lead:
- Product Architect

Support:
- Scout
- Chief Builder

Goals:
- lock the one-sentence product thesis
- confirm facility-first launch
- define broker-assisted MVP
- explicitly delay open-marketplace behavior
- define what success means for pilot liquidity

Definition of done:
- product statement is crisp
- MVP boundaries are explicit
- primary user is unambiguous
- Phase 02 can proceed without strategy drift

## Phase 02 - Core User Flow Clarity

Lead:
- Flow Architect

Support:
- Scout
- Design Auditor
- Verifier

Goals:
- define first-time facility path
- define first-time consultant path
- define admin/broker operational path
- make CTA hierarchy obvious
- identify which flow is primary on the homepage

Definition of done:
- user entry points are clear
- posting flow is sequenced
- consultant onboarding is sequenced
- admin workflow exists on paper before UI build starts

## Phase 03 - Trust-First Frontend Foundation

Lead:
- Frontend Builder

Support:
- Design Auditor
- Content Systems Builder

Goals:
- build marketing homepage
- build category and value framing
- build project intake shell
- build consultant onboarding shell
- establish design language that feels premium and healthcare-credible

Definition of done:
- homepage communicates trust and sourcing model
- major flows exist as navigable shells
- mobile and desktop hierarchy are solid

## Phase 04 - Backend and Data Reality

Lead:
- Backend Builder

Support:
- Systems Architect
- Verifier

Goals:
- implement auth and role model
- create initial Supabase schema
- set RLS and role boundaries
- wire project intake to persistence
- wire consultant profile data to persistence

Definition of done:
- real users can sign in by role
- intake and profiles save reliably
- DAL pattern is in place
- RLS is not an afterthought

## Phase 05 - Matching and Proposal Workflow

Lead:
- Backend Builder

Support:
- Flow Architect
- Frontend Builder
- Verifier

Goals:
- project listing and review states
- consultant proposal submission
- shortlist and selection flow
- broker invite flow
- messaging baseline

Definition of done:
- one project can move from posted to proposal review
- consultant can submit a proposal
- broker/admin can manage shortlist state

## Phase 06 - Contracts, Milestones, and Trust Controls

Lead:
- Systems Architect

Support:
- Backend Builder
- Offer Strategist
- Verifier

Goals:
- contract model
- milestone model
- review model
- verification and trust surfaces
- legal/trust architecture mapped into product behavior

Definition of done:
- awarded projects have a basic operational lifecycle
- trust signals are visible
- dispute and verification paths are designed cleanly

## Phase 07 - Monetization and Managed RFP Desk

Lead:
- Offer Strategist

Support:
- Systems Architect
- Backend Builder

Goals:
- simple marketplace fee model
- managed RFP routing logic
- pilot pricing and enterprise inquiry flow
- delay unnecessary plan complexity until validated

Definition of done:
- launch pricing model is simple and clear
- enterprise projects route correctly
- monetization supports trust instead of hurting adoption

## Phase 08 - Production Hardening and Pilot Launch

Lead:
- Chief Builder

Support:
- Verifier
- Design Auditor
- Learning Steward

Goals:
- seed pilot data
- QA all critical flows
- define operating playbook for first 10 experts and 10 facilities
- record debt, learnings, and next build priorities

Definition of done:
- pilot-ready product
- known debt documented
- launch blocked only by real business decisions, not fuzzy product gaps

## MVP Recommendation

The launch MVP should be a broker-assisted marketplace, not a fully open marketplace.

Included in MVP:
- marketing site
- facility project intake
- consultant onboarding and verification request
- broker/admin review dashboard
- project and proposal workflow
- contract and milestone tracking

Delayed from MVP:
- open marketplace at scale
- full subscription complexity
- advanced analytics
- heavy automation
- AI matching

## Pilot Success Metrics

- 5 to 10 founding experts onboarded
- 10 pilot facilities sourced
- at least 5 matched engagements
- 3 qualified matches per opportunity where possible
- first response within 72 hours
- repeat facility usage signal begins to appear
