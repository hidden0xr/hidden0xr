# Mishraf — Hospitality Operations & Inspection

**Status:** Independent prototype in development. Private repository. **Not an official Mashariq system.**

## Screenshots

Both screens run on demo data. They are not from a live deployment.

![Mishraf public site, desktop view](assets/mishraf-site-desktop.jpg)

*The public product site: the idea of moving from a field observation to a verified closure.*

![Housing dashboard with today's inspections](assets/mishraf-housing-dashboard.jpg)

*The housing app on a local run with an isolated database and demo data. The interface label reads "Rakeen Ops" in this build. This is a personal prototype, not a Rakeen or Mashariq system.*

## Problem

Hospitality operations can involve multiple inspections, assignments, follow-ups, notes, signatures, and reports. When information is distributed across channels and documents, tracking who completed each step becomes difficult.

## What I explored

A web-based workflow for hospitality teams to organize inspection forms, findings, follow-up, roles, and reporting. The private source repository contains a **Next.js/React/TypeScript** application using **Prisma** and a database layer. Existing materials mention inspections, supporting evidence, digital signatures, and report output.

## Important boundaries

The presence of a screen or route does **not** prove the entire inspection-to-report workflow works end-to-end. Authorization, data separation, signatures, evidence handling, and generated documents still need an evidence-based review. I do not describe this system as deployed or adopted.

## My learning focus

- Translating field service procedures into forms and clear workflow states
- Defining roles, responsibilities, and exception handling
- Making follow-up and reporting easier to audit
- Testing complete user journeys rather than counting implemented screens

## Next verification milestones

1. Trace inspection creation → answers → evidence → signatures → review → report and record the actual implementation status.
2. Identify the canonical repository/version before restructuring.
3. Check data privacy, authorization, and organization boundaries using sanitized fixtures.
4. Add reproducible tests and an approved, non-sensitive demonstration before sharing source publicly.

## Live demo screens

Taken from the [live demo](https://housing-field-ops-demo.vercel.app/) on 10 Dec 2026, signed in with its demo accounts. All data is synthetic.

### Housing team (desktop)

![Daily dashboard, daily assignments, inspection record and form templates](assets/housing-operations.jpg)

1. **Daily dashboard.** Today's numbers for sites, assigned visits and completed inspections, with the sites that still need a visit.
2. **Daily assignments.** Each hotel gets a responsible staff member and a shift for the chosen date. The previous day can be copied.
3. **Inspection record.** One visit: staff member, time, status, open follow-up notes, the housing manager's signature, print and attachments.
4. **Form and report templates.** The daily inspection form is set up on top of an image of the paper form, field by field.

### Transport and admin (desktop)

![Trips, buses, hotels and users](assets/housing-transport.jpg)

1. **Trips.** Create a trip, assign a bus guide and a bus, and set the legs from each hotel to its camp.
2. **Buses.** Plate, bus number and transport company.
3. **Hotels and sites.** Licence number, address, Google Maps link and responsible staff member.
4. **Users and roles.** Accounts for housing, transport, center head, admin, bus guide and field staff.

### Field staff and bus guide (phone)

![Field staff and bus guide screens](assets/housing-mobile.jpg)

1. **Today's sites.** The field employee's assigned sites, with a button to start the inspection at each one.
2. **Route planner.** Orders today's visits from a starting point.
3. **New inspection.** Site details and the visit form.
4. **Inspection actions.** Live review, housing manager signature, edit, print and attachments.
5. **Bus guide trip.** The guide's trip from Makkah to Mina, each leg's status, finishing the trip and reporting a problem.
6. **Bus details and photos.** The guide records the bus and driver details and attaches photos.

The live tracking map and the radio and chat rooms need API keys that are not set in the demo, so they are not shown.

[Portfolio overview](README.md) · [LinkedIn](https://www.linkedin.com/in/rfilfilan/)
