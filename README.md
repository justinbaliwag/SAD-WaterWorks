# METER-Right: Smart Reading Validation and Billing System

A clickable prototype of the METER-Right system for the **Pallocan East Rural Waterworks and Sanitation Project** - a reading, validation and bracketed billing system for a community waterworks in Batangas City.

## Live demo

**https://justinbaliwag.github.io/SAD-WaterWorks/**

The prototype runs straight in the browser. No install, no login.

## What is in this repo

| File | What it is |
| --- | --- |
| `index.html` | The clickable prototype (this is the page GitHub Pages serves) |
| `meter-right-prototype.html` | The same prototype, kept as a separate copy |
| `restaurant-landing.html` | Unrelated sample page kept from an earlier session |

## Project details

- **System:** METER-Right: Smart Reading Validation and Billing System for Pallocan East
- **Client:** Pallocan East Rural Waterworks and Sanitation Project (Barangay Pallocan East, Batangas City)
- **Course:** IT-BA-3106, TOP Global 1 - Group na may Bitaw
- **Members:** Baliwag, Justin Jake R.; Malualan, Aaron C.; Ramirez, Jhasper C.
- **Instructor:** Mrs. Palad, Lanie

## Scope of the prototype

- Meter reading entry with validation of unusually high or low readings
- Automatic bracketed bill computation from the cubic meters consumed
- One shared record for reading, billing and payment, so the Bookkeeper and Treasurer stop double-logging
- Fast lookup of a member's reading and payment history
- Role-based access: Bookkeeper, Secretary and Treasurer enter data; the President is view-only

## Notes

The design is offline-first on purpose: the waterworks office has no internet connection, so the real system is meant to run on a LAN on the existing office desktop with local and encrypted external backups. Online and GCash payments are out of scope by client decision.

## Running it locally

Open `index.html` in any browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000
