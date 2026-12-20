# Skypane Manager — highlights since 3.0.40

The biggest additions since the last public update, grouped by area. Plain words; see CHANGELOG.md for every release.

## Panels & builder
- **Pages replace Rooms:** a panel shows pages, one page can be on several panels, and Manage → Pages is the library of every page.
- Create pages from your Hubitat rooms, filled with ordinary cards you can edit one by one.
- Copy, cut and paste cards across pages and panels, with keyboard shortcuts and a right-click menu.
- The layout editor's grid uses the screen's real pixels, and you can pick a screen by brand and model.
- Build a panel's pages before its tablet even arrives.
- **Swipe between pages** with page dots, and a room bar that can stay hidden until you swipe it in from the edge.
- **Round screens (Echo Spot):** seven built-in round pages (Home, Clock, Weather, Light, Thermostat, Scenes, Now playing) you can style, reorder or hide, plus your own round pages.
- **Replace a panel's tablet** without setting it up again, recognize a reinstalled tablet coming back, or copy a panel's setup to a new panel.
- Panel Settings fill the screen, and they open even when Skypane can't be reached.
- An edge margin for the whole panel, and a Settings gear that can be turned off.

## Cards
- **Multi-Function Images:** each part of a drawing (a fridge's doors, a washer and dryer, a fan and its light) follows its own device; about 400 drawings have parts.
- **Devices+:** one drawing for several devices, such as washer & dryer, TV + soundbar or pool & hot tub.
- More than 1,600 device drawings, including new relays, valves, awnings, doorbells and lights.
- A Parts tab in the builder, up to 16 values per device, and size sliders up to 500%.
- **Timer card** that works like a phone's timer and survives reloads.
- **Family card** and **Travel map card:** who's home or away, on a list or a live map.
- **AI status card** for the AIs Skypane Voice uses.
- **74 keypad drawings** for the Alarm keypad, with mode keys you set yourself (including Panic, Fire and Medical).
- Garage doors work with any mix of opener, contact sensor and tilt sensor, with doors drawn to look like yours.
- List items get quantities and lists get icons.
- Trash card: hold to mark the bins out.
- Clock card color, tint and shadow controls.

## Phones & family
- **Phones get their own tab** in the Manager, with their own pages and pairing by QR code.
- **People first:** add everyone who lives here, with their phones, presence sensors, calendars, a login and one color everywhere.
- **Home or away from the Skypane app**, and each phone becomes a Hubitat presence sensor.
- **Push notifications** to the Skypane app, encrypted per phone, with a Notifications tab per person, quiet hours and Recent pushes.
- **Maps & Places:** a family map with live positions, trip replay, map layers and satellite pictures.
- Places with arrive and leave alerts, a home area you size yourself, and arrive/leave delays.
- **Family alerts:** "I'm in trouble", "… is safe", No Show, speed, low battery, severe weather where someone is, and crash alerts.
- Trips with driving events, a weekly driving summary, and driving alerts you choose.
- **Trips & mileage:** a permanent trip log with tags, vehicles and PDF, Excel or CSV exports for work mileage and taxes.
- **Privacy controls:** who can see whom, who can see trips, approximate location, and a paused phone is asked instead of located.
- Share your live location with a timed link.
- **Phone access:** device groups given to each person as View or Control, with mode and alarm rights.
- **Schedules** for kids' phones, with overrides, a calendar view, and a person's own wall panel that follows their schedule.
- **Monitor** groups that show "All good", "Issue" or "Alert" on a phone's Home screen.
- **Shopping trips:** a list sent to phones syncs live, shows who got what, and clears when everyone is home.
- Replace a phone and keep everything; reset a forgotten app PIN; re-trust a phone from its page.
- Map icons for each person, or your own picture.

## Cameras
- Camera stills for slower tablets, going live when tapped.
- Cameras from away: refreshing stills, and a minute of live video on tap.
- Pull cameras again and Camera details, to fix a UniFi Protect camera that looks wrong without a restart.
- Hide a camera on a panel.
- Full camera support for unusual video formats as an optional download.

## Security & remote access
- **Away from home for the Skypane app,** with nothing opened on your router; only approved phones get through, and only to their own pages.
- An optional Tailscale backup way in, through your own free Tailscale account.
- Skypane's own HTTPS at home, and every message between the app and Skypane encrypted.
- "Am I at home?" can't be faked by another network with the same address.
- Phone PIN (fingerprint, face or screen lock) for devices you mark, also in the app's Voice chat.
- Results of a full deep test and a full code review: many security and privacy fixes.
- A "Sign out after" setting for the Manager.

## Plugins & integrations
- **Plugins:** import a plugin file, see everything it asks for before you install it, and each one runs on its own.
- Integrations: install only what you use, with Turn off and Uninstall.
- Integrations in tabs, and UniFi Network as its own step.
- Weather warnings for your whole county, straight from the National Weather Service (US).
- **Skypane Keypad:** disarm from a panel with your Hubitat alarm code; Skypane never keeps the code.
- Live updates keep working with Hubitat's Hub Login Security, through the Skypane Helper.
- The Skypane Helper builds and updates the Notifier and Keypad by itself.

## Voice integration
- **Skypane Voice,** the companion app for talking to your house, joins Skypane with a typed code.
- You pick which devices Voice may use, and it gets full control of them.
- **Alarms set by voice,** shown on the panel's Alarms screen with Stop and Snooze.
- **Echo timers** show on the linked panel, with 8 countdown styles and new timer sounds.
- Speakers link to their panel by themselves.
- **Voice in the app:** chosen people can talk to Skypane Voice from the Skypane app; away from home it never unlocks or disarms.
- Notices from Skypane Voice go to phones and panels.

## Setup & admin
- Logs for every panel, the server and the hub (no passwords or keys), optionally sent with a feedback report.
- **Feedback** from inside the Manager: point at something, take a picture, mark it up, and follow the replies in My reports.
- **Skypane Satellite** support: the new Android tablet app, with tablet settings in the Manager and on the panel, kept in sync.
- Warnings on panels when live updates from Hubitat stop or the Skypane Helper is out of date.
- Ready for translations: messages from the server can now be translated.

## Looks
- **Online photos and Aerial video screensavers,** now one shared library for the whole house.
- A music screensaver for your Sonos rooms.
- **Alarms screen** on every panel, like a phone's Clock app, with 20 tones or your own.
- Calm clock when the room is dark, with size, font and color choices.
- Screensaver clock outline and opacity, to stay readable and help prevent burn-in.
- Night dimming, extra dimming in the dark, and brightness down to 0%.
- Smoother weather effects at up to 60 frames a second.

## Reliability
- A much smaller image (about 340 MB instead of 940 MB) with faster camera snapshots.
- House files are saved safely and restored from the last good copy after a power cut.
- Manager pages no longer jump when you tick, toggle or slide.
- No more gray blocks left on Echo and other Android tablet screens.
- One push per message, and Hubitat alerts reach phones with their real words.
- No more "ding dong" on every panel when Skypane updates.
