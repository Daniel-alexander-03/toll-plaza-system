# Toll Plaza Management System

A browser-based application for running a toll plaza from a single screen. It covers booth collection, lane control, a schematic plaza map, emergency controls, an activity log, shift reports, and rate and pass management.

The whole application is one HTML file, `toll_plaza_v3.html`. It needs no installation, no server, and no internet connection.

---

## Features

| Section | What it does |
|---|---|
| Dashboard | Live clock, vehicles and money collected today, open lanes, emergency status, quick actions, latest activity, and a lane status board |
| Booth Counter | Select vehicle class, lane, and payment mode. Calculates the fee, collects payment, and prints a receipt. Undo removes the last receipt on a lane after confirmation |
| Lane Control | Open or close each lane, change its type (mixed, FASTag, or cash), or open all, close all, or close all non-FASTag lanes |
| Plaza Map | Schematic of the plaza with lanes shown in green (open) or red (closed). Click a lane to change its status |
| Emergency | Raise and clear an alarm, close or reopen all lanes, log an incident, and request medical help. Shows standard emergency numbers |
| Activity Log | Records every action with a time stamp |
| Shift Report | Totals by vehicle class and payment mode, CSV export, and shift close |
| Rates and Passes | Edit toll rates, FASTag discount, booth name, and operator name. Manage monthly pass holders |
| About Us | Summary of the system and its version |
| Contact | Contact form and contact details |

### Payment modes

- **Cash:** full toll rate.
- **FASTag:** toll rate minus the FASTag discount (10% by default).
- **Monthly pass:** no charge. The registration number must be on the pass list.
- **Exempt:** no charge. A registration number is required.

### Vehicle classes and default rates

| Class | Default rate |
|---|---|
| Car / Jeep | Rs 50 |
| LCV / Van | Rs 80 |
| Bus / Truck | Rs 160 |
| Heavy vehicle | Rs 250 |

---

## Getting started

1. Download `toll_plaza_v3.html`.
2. Double-click the file, or open it in Chrome, Edge, Firefox, or Safari.
3. Use the menu on the left (or across the top on a phone) to move between sections.

No installation is needed.

---

## Using the system

**Collecting a toll**
1. Open **Booth Counter**.
2. Choose the vehicle class, lane, and payment mode.
3. Enter the registration number if the vehicle has one. It's required for monthly pass and exempt vehicles.
4. Click **Collect and print receipt**. The browser's print dialog opens for the receipt.

**Closing a lane**
1. Open **Lane Control** or **Plaza Map**.
2. Click **Close** on the lane, or click the lane on the map.

**Ending a shift**
1. Open **Shift Report** and click **Export CSV** to save the day's records.
2. Click **Close shift and clear** to reset the day's transactions.

**Adding a monthly pass holder**
1. Open **Rates and Passes**.
2. Enter the registration number and click **Add**.

---

## Data storage

All data is saved in the browser's local storage on the computer where the system is used. Transactions, lane states, rates, passes, the activity log, and emergency state are kept between visits.

- Data is not shared between computers or booths.
- Clearing the browser's data deletes the records. Export the CSV first.

---

## Limitations

This version is a working prototype for demonstration and review. It does not include:

- Real FASTag, bank, or card payment integration
- Camera or number-plate recognition
- Login or user roles
- A server or shared database across booths
- Real GPS mapping (the map is a schematic)
- Email or SMS delivery for the contact form or emergency alerts

The contact details, plaza address, and emergency numbers are placeholders and should be replaced with real information before use.

---

## Customising

Most settings are in the script section at the bottom of the file, or in the **Rates and Passes** section of the app:

- **Toll rates and FASTag discount:** edit in **Rates and Passes**, or change `DEFAULTS` in the script.
- **Lanes:** the `lanes` list in `DEFAULTS` sets the number of lanes and their starting types.
- **Contact details and emergency numbers:** edit the HTML in the **Contact** and **Emergency** sections.
- **Colours:** change the values in the `:root` block at the top of the style section.

---

## Android app

The file can be wrapped as an Android app with a tool such as Median or Capacitor. The wrapper loads the same HTML file, so no code changes are needed.

---

## AI use declaration

AI tools were used during development to help generate some of the code for certain functions. The requirements, design decisions, feature selection, and testing were carried out by the developer, who reviewed and modified the generated code before including it. See the separate declaration document for details.

---

## Project files

| File | Purpose |
|---|---|
| `toll_plaza_v3.html` | The complete application |
| `README.md` | This document |

---

## Version

3.0
