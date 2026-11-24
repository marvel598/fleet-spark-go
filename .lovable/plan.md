# Quick Ride Driver, Mechanic, and Lodging Dashboards

## Goal
Add secure operator dashboards for drivers and mechanics, plus hotel/B&B workflows, without replacing the existing car-rental, owner, dealer, lender, customer, or admin areas.

## User-facing work
- **Driver:** Add `/driver` for assigned rental trips, trip details, trip status, and earnings. Keep unassigned trips private; do not imply live GPS tracking.
- **Mechanic:** Add a mechanic role and dashboard for assigned repair jobs, vehicle details, job status, and service notes. Mechanics see only jobs assigned to them.
- **Hotels and B&Bs:** Add the operator dashboard and guest experience according to the pending choice: either bookable stays with reservations, or operator-only property/room management without guest booking.
- **Navigation and administration:** Show each hub only to users with its server-sourced role; let admins manage the new roles and relevant work queues.
- Preserve the existing Quick Ride flows and responsive styling.

## Technical details
- Store roles only in `public.user_roles`; never trust client-side role state for access decisions.
- Use Lovable Cloud migrations for new public tables, with explicit grants before enabling RLS and narrowly scoped policies for each participant.
- Validate assignment and status changes in the database, and test role isolation plus the main driver, mechanic, and lodging flows.
- External payment activation and live vehicle tracking are out of scope unless separately requested and supplied with required credentials or provider details.

## Pending decision
Lodging architecture depends on whether hotel/B&B stays should be bookable or dashboard-only. Hold that portion until the user answers.