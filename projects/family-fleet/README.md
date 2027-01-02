# FamilyFleet

*One place for every car in the family: deadlines, maintenance, costs and who has the car.*

> 🚧 **In active development, not released yet.** The app works on a development machine and is being prepared for a first test with real families. "FamilyFleet" is a working name.
>
> See [what already works](#what-already-works) and [what's coming](#whats-coming).

![FamilyFleet](images/01-cover.png)

## The idea in 23 seconds
![Animation: a family's car dates and papers come together in one garage, with reminders, car sharing and costs](images/animation.gif)

*[Watch as video (MP4)](images/animation.mp4)*

## The problem
A family with two or three cars has a dozen dates to remember: insurance payments, the yearly inspection, road tax, the vignette, driving licences. The papers are in different drawers, nobody remembers when the oil was changed, and nobody knows what the cars really cost. Miss one date and it can mean a fine or a car you can't drive.

## The solution
Every car gets its own page with its deadlines, service history, documents and costs. The start page shows the most urgent thing first, and reminders arrive before a date is missed. Family members take and return a car in a few taps, so everyone knows who has it.

## What already works
These features are built and run in the development version.

- ✅ **Deadlines:** insurance and its installments, inspection, vignette, vehicle tax, driving licences, and dates of your own.
- ✅ **Reminders** by email and as notifications on the phone or computer.
- ✅ **Maintenance** by kilometres or by time, with service history and seasonal tyres.
- ✅ **Costs:** refuelling and other expenses by car, month and category, with average fuel consumption.
- ✅ **Sharing the cars:** "Take the car" and "Return the car", with a history of trips.
- ✅ **Family roles:** a driver sees only the cars given to them. People without an email address can join too.
- ✅ **Documents:** policies, registration papers and invoices, attached to the right car.
- ✅ **Laptop and phone,** in light and dark themes. Taking a car, returning it and refuelling also work without a connection.
- ✅ **Your data stays yours:** download it, hand the family over to another owner, or delete your account.

## What's coming

**Before the first families**
- 🔜 Hosting, and checks on real iPhone and Android devices.
- 🔜 A legal review of the terms and privacy texts.
- 🔜 A trial with a small group of families.

**After that**
- 🔜 Apps for Google Play and the App Store.

**Ideas for later, not promised**
- 💡 Trips and mileage recorded automatically by a GPS device in the car.
- 💡 Following traffic fines, if official access is possible.
- 💡 Reading receipts from a photo.
- 💡 More languages.

## The screens so far

![The owner's start page](images/02-garage.png)
*The start page: the most urgent deadline on top, then every car*

| All deadlines, the nearest first | Costs by month, category and car |
|:---:|:---:|
| ![List of deadlines](images/03-deadlines.png) | ![Costs for the year](images/04-costs.png) |

| What a driver sees | Taking a car |
|:---:|:---:|
| <img src="images/05-driver-phone.png" width="240" alt="A driver's start page on the phone"> | <img src="images/06-take-the-car.png" width="240" alt="Confirming the mileage before taking a car"> |

*Screens from the development version, which may still change. The people, number plates, insurer and amounts are made up, and the car makes are only examples. Interface in Bulgarian.*

## What I learned
- **Numbers contradict each other.** People mistype mileage or enter it late. The app asks, and leaves the decision to the owner.
- **Garages have no signal.** What you do there has to wait on the phone and be sent later, without being counted twice.
- **A family is not a company.** A grandmother without an email, a teenager with one car and an owner who sees everything need different screens, with the same simple steps.

## Built with
TypeScript, React, Material UI, PostgreSQL. Checked with more than 3,400 automated tests.

## Status
**In development.** There is no public version or demo yet. It has not been tested on real phones or by real families; those are the next steps.

## My role
Product idea, decisions and direction: me. Development was done with AI agents (Claude Code) under my direction.

[← All projects](../../README.md)
