# Housing Operations Monitor | مرصد الإسكان

[Live demo](https://housing-field-ops-demo.vercel.app/) · Next.js, TypeScript, Prisma, Turso · Built solo, 2026

An independent project built after working Hajj 1447H with Mashariq. The demo runs on synthetic data and the source is private. It is not a system adopted or run by Mashariq.

## The problem I saw in the field

The center I worked at had about 40 hotels. Each hotel was checked twice a day, once in the morning and once in the evening. Every check was a paper form, and a finding needed a second paper form, the report (محضر). The photos of each check went to a WhatsApp group.

So one visit lived in three places: a form, a report and a chat. The papers were gathered into files by hand, many got lost, and finding a past check meant scrolling the group and searching the files.

## What the platform does

- One record per visit: the check, its photos, any report, follow-up notes and the housing manager's signature, searchable by hotel and date.
- Daily assignment of each hotel to a staff member and a shift, and a field view on the phone with today's sites and a route.
- The paper form kept as the template, so the printed report looks the same as before.
- Transport in the same system: trips, buses, guides and photos from the bus.
- 6 roles (housing, transport, center head, admin, field staff, bus guide) across 19 screens.

## Scale, if one center used it

These figures come from how the center worked, not from a deployment.

| Item | Figure |
| :--- | :--- |
| Hotels | about 40 |
| Checks a day | 40 × 2 = **80** |
| Paper sheets a day | about **120** (one per check, plus a report for about half of them, the rate staff gave as an example) |
| Sheets per 30 days | about **3,600** |
| Paper and toner cost | about 0.13 SAR a page, so about **470 SAR per 30 days** |

The money saved on paper is small. The larger gain is that 80 checks a day stop being split across paper and a chat group: nothing gets lost, and any past check is one search away. The season length varies by pilgrim, so the table uses 30 days as a unit.

Cost basis: black and white laser printing at 2 to 3 US cents a page and copy paper at 0.5 to 2 cents a sheet (Digital Trends, Toner Buzz), at 3.75 SAR to the dollar.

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
