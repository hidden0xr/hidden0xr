# Rakeen Plus — Pilgrim Service Workflows

**Status:** Independent exploratory prototype in development. Private repository. **Not an official product or deployment of Mashariq or Rakeen.**

## Screenshots

Pilgrim-facing package list on a phone-sized screen, with test data. The same screen switches between Arabic, English and Bengali.

<p>
<img src="assets/rakeen-plus-packages-en.jpg" width="280" alt="Rakeen Plus package list, English">
&nbsp;
<img src="assets/rakeen-plus-packages-bn.jpg" width="280" alt="Rakeen Plus package list, Bengali">
</p>

These are web views at phone size. They are not a shipped native app, and they contain no real pilgrim records.

## Motivation

Working with the Rakeen 4 pilgrim services team during Hajj 1447H helped me see the importance of clear request tracking, information access, and coordination between the people supporting pilgrims.

The hospitality center served **1,874 pilgrims from Bangladesh** during the season. This is a **center-wide service figure**, not an individual achievement or a product usage metric.

## What I built and explored

A web-based prototype for parts of the pilgrim-service journey, including registration, requests, staff-facing coordination, and follow-up. The private repository contains a **Next.js/React/TypeScript** application with **Prisma** and scripts for testing several domains. It also has a GitHub Actions workflow relating to mobile-shell experiments.

**Technical distinction:** test scripts and CI configuration exist, but this case study does not claim that the full suite passes, that native apps have shipped, or that the application is production-ready.

## Engineering questions to resolve

- Are role and organization boundaries correctly enforced on every sensitive operation?
- Is personal information handled with appropriate access and retention controls?
- Do UI actions reach the intended business logic and persistence without bypasses?
- What can be demonstrated using synthetic data without exposing pilgrim records?
- What would be required to move from prototype workflows to a dependable service?

## What I want to develop next

More systematic requirements analysis, automated verification, secure API design, and operational observability.

## Live demo screens

Taken from the [live demo](https://pilgrim-journey-portal-demo.vercel.app/) on 10 Dec 2026, in Arabic. The onboarding, packages and registration screens need no sign-in. The portal screens use the [demo pilgrim account](https://pilgrim-journey-portal-demo.vercel.app/demo/pilgrim). All data is synthetic.

### Onboarding

![Language, country, welcome and guided tour](assets/pilgrim-onboarding.jpg)

1. **Language.** Arabic, Bengali or English, chosen before anything else.
2. **Country.** The app suggests a country from the connection and lets the visitor confirm or pick another.
3. **Welcome.** What the service covers, with one button to start.
4. **Guided tour.** A 7-step tour that points at the parts of the packages page.

### Packages and help

![Packages, package details, registration and help](assets/pilgrim-booking.jpg)

1. **Packages.** Four packages, sortable by distance to the Haram, price or rating.
2. **Package details.** Price, the package code to book on Nusuk, hotel and camp.
3. **Registration.** Step 1 of the registration form.
4. **Help center.** Contact with the team inside the app and common questions.

### Registration in 5 steps

![Registration steps](assets/pilgrim-registration.jpg)

1. **Country and interest.** Country, name, mobile number, travellers and package.
2. **Who is with you.** Companions, their relation and their mobility needs.
3. **Passport and ID.** ID and passport details, dates and gender.
4. **Arrival and health.** Arrival method and time, mobility and flight details.
5. **Review.** Everything entered before sending. Progress is saved automatically.

These screenshots stop at the review step. No request was submitted.

### Pilgrim portal (after sign-in)

![Pilgrim portal screens](assets/pilgrim-portal.jpg)

1. **My portal.** Package, status and the main actions.
2. **Arrival card.** Representative, meeting point and room.
3. **Help requests.** New requests and their status.
4. **Documents.** Upload a personal photo and visa. The team reviews each one.
5. **Hajj guide.** Steps of the rituals, maps and supplications.

The staff dashboard is not shown here.

[Portfolio overview](README.md) · [LinkedIn](https://www.linkedin.com/in/rfilfilan/)
