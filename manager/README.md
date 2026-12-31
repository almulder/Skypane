# Skypane Manager

The Manager is the heart of Skypane. It runs as one Docker container on your own network (built and tested on Unraid)
and does three jobs:

- **The server:** it talks to your Hubitat hub, cameras, speakers, calendars and the rest, and keeps everything in
  your house. Nothing goes through an outside cloud unless you turn on something that needs one.
- **The Manager web page:** where you set everything up: panels, pages, cards, people, phones, integrations, plugins,
  and who may see and control what.
- **The dashboards:** what your wall tablets and the Skypane app's home pages show.

**Status:** 3.1.150, more than 220 releases so far. Still under heavy development in a private repository; no public
download yet.

- **[FEATURES.md](FEATURES.md):** the full list of what the Manager can do.
- **[CHANGELOG.md](CHANGELOG.md):** every release in plain words, newest first.
- **[HIGHLIGHTS.md](HIGHLIGHTS.md):** the biggest additions since 3.0.40, grouped by area.

## What it can do

**Panels and pages**
- One set of pages per wall tablet, built by drag and drop with templates; one page can be on several panels.
- Swipe between pages, a room bar on any edge (or hidden until you swipe it in), round pages for round screens.
- Replace a tablet without setting it up again; build pages before the tablet arrives.
- Works with FreeKiosk on stock Android and with Skypane's own tablet app, Skypane Satellite.

**Cards**
- Lights, fans, shades, switches, locks, garage doors and gates, thermostats, scenes, power, energy flow and UPS.
- Calendars, to-do and shopping lists, a family note board, countdowns, timers and an alarms screen.
- Trash day with animated bins, Sonos with album art, UniFi network, cameras (UniFi Protect, Frigate or RTSP), 3D printers
  (Bambu Lab), an Unraid server card, family and travel map cards, an alarm keypad.
- More than 1,600 device drawings that show their device live, many with parts that each follow their own device.

**People, phones and family**
- Everyone in the house with their phones, presence sensors, calendars, a login and their own color.
- Phones get their own pages, push notifications, a family map, places and alerts, trips and mileage exports, and
  schedules for kids' phones. All of it stays on your server.
- Who can see whom, who sees trips, and what each person may view or control.

**Voice**
- Skypane Voice joins with a code; you choose its devices. Voice alarms and timers show on the panels.

**Security**
- Logins with admin and user roles, a panel PIN checked by the server, phone pairing by code or QR, copy detection for
  panel and phone keys, HTTPS at home, encrypted app traffic, and away-from-home access without opening your router.

**Setup and care**
- A guided setup, integrations you install only if you use them, plugins with their permissions shown first, logs
  without passwords or keys, and Feedback from inside the Manager.

Skypane was designed to be so easy that even a Jeremy could use it.
