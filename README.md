# Field visit tracker

A phone app for field work in places with a weak connection. It holds a contact list, a status for each purpose of a visit, survey forms, a price comparison between two cities and a short overview. It runs in the browser, opens without a connection once installed, and keeps every entry on the device.

## What it does

| Part | What it is for |
|---|---|
| Contacts | Type a name. A match opens the contact; no match offers a new entry with the typed name. |
| Status by purpose | One status for each reason to approach a contact, so a refusal for one purpose does not close the others. |
| Today | Who is planned for the day, what is due, who is open and who said no. |
| Surveys | Forms defined in the data pack, with skip rules, limits and repeated blocks, in two languages. |
| Prices | Prices from the price form compared between two cities, with a dated exchange rate log. |
| Overview | Key figures, rejected or not by purpose, survey counts and three checks. |
| Backup | One file that restores everything on another device, and tables for a spreadsheet. |

## How the data is kept

| Point | Rule |
|---|---|
| Where the entries live | In the browser storage of the device. Nothing is sent anywhere: the page makes no remote call. |
| Data pack | The contact list and the forms come from a file loaded on the device. No pack is part of this repository. |
| Backup | Made by hand from the More tab. The file is plain text and can be restored on any device. |
| Example data | The button on the first screen loads three invented contacts and one short form. |

## Files

| File | Content |
|---|---|
| `index.html` | The whole app: layout, logic and the example data. |
| `sw.js` | Stores the app files on the device so that it opens without a connection. |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Name and icon for the home screen. |

## Form rules the app reads

The forms follow the XLSForm layout (type, name, labels in two languages, relevant, constraint, repeat count). The rule reader covers equality and inequality with a fixed value, `selected()`, `not()`, `and`, `or`, number comparisons on the current answer and `count-selected()`.

## Limits

| Limit | Consequence |
|---|---|
| Entries live in one browser on one device | Clearing the site data removes them. The backup is the only copy elsewhere. |
| No accounts and no sharing | Two devices do not see each other's entries. |
| The rule reader covers the patterns listed above | A form with other functions needs the reader extended first. |

## Licence

MIT. The notice in `LICENSE` stays with every copy.
