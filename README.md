# Two-Firm Schedule Check (Demo)

A small proof of concept showing how an assistant supporting one executive across two businesses can spot scheduling conflicts early.

## What it does

- Shows a day view with two lanes, one per business
- Marks fixed items (court dates, hard deadlines) with a thick left edge
- Flags overlapping events, with an optional 15 or 30 minute buffer
- Suggests which event to move, or tells the assistant to ask the executive when it's unclear
- Lets you add and remove events to try different scenarios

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
