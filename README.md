# Restaurant POS

A point of sale for table-service restaurants that runs in a web browser. There is no account, no server and no subscription. The whole app is one file, `index.html`.

**[Try the live demo](https://YOUR-USERNAME.github.io/restaurant-pos/)**

![Floor plan with one table waiting to pay](screenshots/floor.png)

## Run it

- **Online:** open the live demo. It starts with a sample restaurant and sample orders.
- **On your own computer:** download `index.html` and open it in a browser. It works without an internet connection. Offline, it may use a different font.

To replace the sample with your own restaurant, go to **Setup** and choose **Clear and start mine**.

## What it does

**Restaurant layouts**
- Draw rooms on a grid to any size, and join them into L-shapes, bars or patios.
- Drag in square, rectangular and round tables, or draw your own shape square by square.
- Name each table, set its chairs and drag the chairs where you want them.
- Number chairs automatically: by nearest wall, row by row, opposite chair next, or around the table.
- Save several layouts, and copy one to experiment without touching the original.

![Layout builder](screenshots/builder.png)

**Taking orders**
- Menus are organised as theme, group and dish, such as Dinner, Mains, Striploin.
- Dishes land in a pool. Select some, add a note or allergy, then tap the chair they belong to.
- Send the order, and the kitchen ticket shows a chair number beside every dish.

![Assigning dishes to chairs](screenshots/order.png)

**During service**
- The floor shows which tables are ordering, waiting for food or dining.
- Tables that are ready to pay turn red and show how long they have waited.
- Split the bill by chair, with shared dishes divided evenly, plus tax and tip.
- See each day's sales, and export them as a CSV file.

![Kitchen tickets](screenshots/kitchen.png)

## What the floor colours mean

| Table shows | Meaning |
|---|---|
| Outline only | Free |
| Ordering | No dishes yet, or some have not been sent |
| Minutes, such as "11 min" | Food was sent and not yet delivered |
| Dining | Everything sent has been delivered |
| Red, "Pay 4m" | Ready to pay |

## Before you use it for real

This is an early version. Know its limits first:

- **One device.** Data is saved in the browser on that device. Tablets do not sync with each other yet. Two windows in the same browser do stay in sync, for example the floor on one screen and the kitchen on another.
- **Payments are only recorded.** The app does not charge cards. Use your own card terminal.
- **No staff logins.** Anyone who can open the app can see and change everything in it.
- **Back up often.** Clearing the browser's data erases the restaurant. Use **Setup, Back up to a file**.
- **Check your taxes.** The rate starts at 5% GST and applies to the whole bill. Set your own in Setup.

## Feedback

Found a problem or have an idea? Open an issue and say what you were doing, what you expected and what happened.

## For developers

Everything is in `index.html`: styles first, then plain JavaScript with no build step and no libraries. The script is split into commented sections: helpers, geometry, saved data, orders and tickets, drawing, dialogs, and one section per screen.

Data is kept in `localStorage` under six keys: `pos.layouts`, `pos.themes`, `pos.checks`, `pos.tickets`, `pos.closed` and `pos.set`.

## Licence

Copyright 2026. All rights reserved.

You are welcome to try the demo and read the code. Please ask before you use it in a business, or copy, change or resell it.
