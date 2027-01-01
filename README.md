# Eircode stop planner

A small web page for planning a day's stops in Ireland. Paste Eircodes, and it lists them, opens each one in Google Maps and puts them in a good driving order.

This is a learning project. Use public places as test data, not customer addresses.

## How it works

- Everything is in one file, `index.html`.
- Your stops and your Google key are kept in your own browser. They are not in this project.
- **Put in best order** sends your Eircodes to Google. It keeps stop 1 first and plans a loop back to it.
- **Show on map** draws the stops in their current order on a Google map, with the driving route.
- Driving times include traffic where Google allows it: live traffic for leaving now, usual traffic for a later **Leaving at** time. Time spent at stops isn't counted.

## Google key

The page asks for a Google Maps key. Google's free [Maps Demo Key](https://developers.google.com/maps/demo-key) is meant for testing. Never add a key to this project, because everyone can read it.
