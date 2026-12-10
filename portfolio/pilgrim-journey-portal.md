# Pilgrim Journey Portal | مسار الضيف

[Live demo](https://pilgrim-journey-portal-demo.vercel.app/) · [Demo pilgrim sign-in](https://pilgrim-journey-portal-demo.vercel.app/demo/pilgrim) · Next.js, TypeScript, Prisma, Turso · Built solo, 2026

An independent project built after working Hajj 1447H with Mashariq. The demo runs on synthetic data and the source is private. It is not a system adopted or run by Mashariq, and it holds no real pilgrim data.

## The problem

For direct-Hajj pilgrims, the journey from choosing a package to arriving at the hotel runs through calls and messages. The pilgrim does not know where a request stands, and the team answers the same questions many times during the season.

## What the portal does

- Guided onboarding: language, country, a welcome screen and a 7-step tour.
- Packages sorted by distance to the Haram, price or rating, with the package code to book on Nusuk.
- Registration in 5 steps that saves progress: companions and their mobility needs, passport and ID, arrival and flight.
- A pilgrim portal with 12 screens: status, arrival card (representative, meeting point, room), help requests, document upload and a Hajj guide.
- A staff dashboard that reviews requests and documents.

The pilgrim can see a request's status without calling the center.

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
