# Two-Firm Schedule Check (Demo)

A small proof of concept showing how an assistant supporting two executives across two businesses can spot scheduling conflicts early.

## What it does

- Shows Day, Week, and Month views
- Day view has one lane per executive; colors show which business each event belongs to
- Filter by Executive 1, Executive 2, or both
- Marks fixed items (court dates, hard deadlines) with a thick left edge
- Flags overlapping events, with an optional 15 or 30 minute buffer
- Suggests which event to move, or tells the assistant to ask the executive when it's unclear. Overlaps are checked per executive.
- Lets you add events, and click any event in Day or Week view to change its time, title, executive, or date, or delete it

- Exports each executive's schedule (or both) as a standard `.ics` file for Outlook, Google Calendar, or Apple Calendar
- Imports a `.ics` file into the page and checks it for conflicts (read in the browser, never uploaded)

## Important

All data is **made-up sample data**. Never enter real client, case, or deal information. Nothing is saved or sent anywhere; refreshing resets the page.

## Tech

Plain HTML, CSS, and JavaScript in a single `index.html` file. No libraries and no build step.

## Run it

Open `index.html` in a browser.

## Ideas for a real version

- Pull events from Outlook or Google Calendar
- Add a daily brief for each business
- Connect to the firm's case and deal management tools, with proper access controls and information barriers between the businesses
