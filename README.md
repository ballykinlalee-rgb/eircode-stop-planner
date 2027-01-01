# Eircode stop planner

A small web page for planning a day's stops in Ireland. Paste Eircodes, and it lists them, opens each one in Google Maps and puts them in a good driving order.

This is a learning project. Use public places as test data, not customer addresses.

## How it works

- Everything is in one file, `index.html`.
- Your stops, your home and your Google key are kept in your own browser. They are not in this project.
- **Put in best order** sends your Eircodes to Google and plans a loop that starts and ends at your **Home** Eircode.
- **Show on map** draws the stops in their current order on a Google map, with the driving route. A tick box colours busy roads, using Google's live traffic.
- Driving times include traffic where Google allows it: live traffic for leaving now, usual traffic for a later **Leaving at** time.
- **Usual minutes of work at each stop**, or a stop's own minutes if you fill in its box, is added to the driving, so each stop gets an arrival time and the day gets a finish time. Home gets no work time. Google's traffic is based on when you leave home, so times late in a long day are rougher.
- Where each stop is gets remembered in your browser for up to 30 days, the longest Google allows, so Google isn't asked twice. Removing a stop deletes it.

## Google key

The page asks for a Google Maps key. Google's free [Maps Demo Key](https://developers.google.com/maps/demo-key) is meant for testing. Never add a key to this project, because everyone can read it.
