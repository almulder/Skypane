# Skypane app - features

[Back to the app page](README.md)

What the Skypane app can do as of version 0.47.0 (January 2027).

The Skypane app is the Android phone app for a Skypane home, the self-hosted dashboard system built around a Hubitat hub. It puts your dashboards, devices, shared lists and alerts on your phone, and gives your family a private location map, trip history and help alerts whose data is kept on your own Skypane at home instead of someone else's cloud. Where a feature needs extra setup or is still in testing, this page says so.

## At a glance

- **Your home** - Control your Hubitat devices, modes and Hubitat Safety Monitor from your phone, at home or away, within what an admin allows.
- **Dashboards** - Open the same dashboard pages your wall panels show.
- **Shared lists** - Share shopping and to-do lists with the panels and the rest of the family; changes made without a connection are sent later.
- **Notifications** - Get your home's notifications with five alert levels, quiet hours, and full-screen alarms for life-safety events.
- **Family map** - See your family on a private map, with places, arrival and departure alerts, and live location links you can send to anyone.
- **Trips** - Record trips automatically, with driving events, a weekly driving summary and an optional trip log for mileage.
- **Help and crash alerts** - Call for help with "I'm in trouble", and have the phone alert your crash contacts after a possible crash.
- **Your privacy** - Stay in control of your location: see who can see you, pause sharing, answer location requests, and choose who can see your trips.
- **Voice** - Talk or type to Skypane Voice (needs a Skypane Voice server).
- **App lock** - Keep it private with a PIN, fingerprint or face lock on the app, and an extra phone check for devices an admin protects, such as locks and doors.
- **Away from home** - Use it away from home with nothing opened on your router.

## Getting connected

- **Connect to Skypane** - Scan the QR code shown in Skypane Manager (Phones > Add a phone) and the phone is paired with your home.
- **Connect by hand** - If you cannot scan, type your Skypane's address and port and the one-time code from the Skypane Manager; the code is good for 10 minutes.
- **Set PIN** - A newly paired phone asks you to choose a 4-digit PIN, entered twice, that opens the app and cancels a help alert.
- **Phone setup guide** - Opens once after pairing and walks you through the Android settings the app needs, one per page, each with the reason and Allow or Not now: Location, Allow all the time, Physical activity, Notifications, Keep tracking running, Crash alerts over the lock screen, and Share your location with home. Only the pages still missing are shown.
- **Settings need attention** - A chip on Home tells you when Android still has something switched off, and opens the guide again.
- **Getting started** - A short how-to under Settings > About & diagnostics.
- **Reconnect to Skypane** - Pairs the phone again without logging out, for the rare case that it loses its link to your home.
- **Connect to Skypane again?** - If Skypane says it no longer knows this phone, the app checks with Skypane before it does anything. When that is confirmed, the phone is disconnected and sharing stops, your trips and your own places stay, and Connect now pairs it again; when it is not certain, the app only asks and changes nothing.
- **Moving to another Skypane** - Pairing with a different Skypane turns sharing off and forgets the old home's settings, notifications and Manager-made places. Places you added on this phone come along to the new home; trips already on the phone stay there and are not sent to it.
- **Log out of Skypane** - Disconnects the phone, stops sharing its location and deletes its trips and places; your app lock and settings stay.

## Finding your way around

- **Five tabs** - Home, Devices, Dashboards, Lists and GPS along the bottom.
- **Top bar** - A bell opens Notifications and shows how many are unread, a gear opens Settings, and a microphone opens Voice chat when Voice is set up for you.
- **Tab badges** - The Lists and GPS tabs show how many unread list and family notifications you have, when those are counted (Settings > Notifications > Unread counts).
- **App-icon shortcuts** - Press and hold the app icon for Help, GPS, Lists and Notifications.
- **Straight to the right screen** - Tapping a notification opens the map on the person it is about, the list, the Monitor group or the driving summary; other notifications open the Notifications screen.

## Home tab

- **Connection card** - Shows whether the phone is connected, offers Connect to Skypane when it is not, and says when it is showing information saved earlier.
- **Mode** - If an admin has allowed it, shows your hub's current mode; tap to pick another.
- **Hubitat Safety Monitor** - Arm Home, Arm Night, Arm Away or Arm All, and Disarm or Disarm All with your keypad code (4 to 8 digits); current alerts show here too.
  - Arming and disarming go through a keypad device chosen in the Skypane Manager. An admin decides who may arm and disarm and can limit disarming to when you are home; some people only see the state.
  - After you arm or disarm, the app says so when the alarm didn't change. If disarming works only at home, it looks for up to 30 seconds whether you've arrived and tries again by itself.
- **Locks, doors and windows** - One line says "All locked and closed" or counts what is open, unlocked or not reporting; roll it down to see each one and tap it for its control card.
- **Monitor** - Shows All good, Issue or Alert for the Monitor groups an admin set up for you; tap to open Monitor, where each group rolls down to its readings and updates live.
- **Where I am** - Where your phone thinks you are (at Home, at a place, or Away) and for how long; tap it to open the map.
- **Last notifications** - Your latest 1 to 5 notifications; tap one to read all of it, or See all.
- **Favorites** - Up to 12 favorite devices as buttons or rows; tap to control, press and hold to drag them into a new order.
- **Pull to refresh** - Pull down to ask Skypane for the latest.
- **Schedules** - If an admin set a schedule for your phone, Home tells you when your devices are view only.
- **Customize Home** - Turn sections on or off, reorder them, pick the Favorites style and choose how many notifications show (Settings > Display).

## Devices

- **Groups** - Your devices in the groups an admin set up, each with its icon and a count; roll groups up or down (the app remembers), and change the order of groups with the button for it or by pressing and holding a group name.
- **Search** - Find a device by its name or room.
- **Device tiles** - A round icon colored by state that you tap for the main action, a line with the current state, the battery level (red when low), a star for Favorites and a "..." button for the full control card.
- **Instant feedback** - Lights, switches, outlets and fans show the new state right away; a lock shows "locking..." or "unlocking..." until the lock itself confirms.
- **Control card** - Full controls for one device, live while open, with battery level, when it last updated and a Favorites button:
  - Lights: on and off, Brightness, Color temperature, and Color with nine quick colors plus Hue and Saturation.
  - Switches and outlets: on and off.
  - Fans: on, off and speed.
  - Locks: Lock and Unlock.
  - Garage doors, valves and shades: Open and Close, and Position where the device supports it.
  - Thermostats: current temperature and state, Heat to and Cool to, Mode and Fan.
  - Button devices: a button for each of the device's buttons.
  - Sensors: readings such as temperature, humidity, light, motion, presence, water, smoke, gas and CO.
- **Ask first** - Locks, garage doors and valves always ask "are you sure" before acting, and so do other devices an admin marks that way, except lights.
- **Phone PIN required** - For devices an admin protects this way, the phone asks for your fingerprint, face or screen lock before it sends a command, except commands that only make things safe (turning off, locking, closing). Fingerprint or face unlock has to be one Android rates as strong (on Android 9 and 10, any the phone offers). One check covers small follow-up changes to that device for about 30 seconds; turning on, unlocking and opening ask every time. The phone needs a screen lock for this.
- **Unlock limits** - An admin can keep phones from unlocking a lock; the card then points you to a panel or the keypad.
- **View only** - Devices you may see but not control show their controls grayed out, with a note.
- **Not responding** - A device that has gone quiet says so, with when it was last heard from.

## Dashboards

- **Your pages** - The dashboard pages set up for you in Skypane, listed with their icons; tap one to open it, and the top bar steps aside to give the page more room.
- **Swipe between pages** - Swipe left or right to move from page to page.
- **Saved copies** - Pages you have opened are kept on the phone. When Skypane cannot be reached, you see the last saved copy with how old it is, and a tap tries again.
- **Keep screen on** - Keeps the phone awake while a dashboard is open (Settings > Display).
- **Refresh dashboards** - Loads pages and devices fresh from Skypane (Settings > Connection).
- **Microphone for pages** - A dashboard page of your own Skypane can ask to use the phone's microphone, for example for doorbell talk-back, and gets it only after you allow it in Android; pages are never given the camera. Whether a page offers this depends on your Skypane.
- **Links** - Web, mail and phone links on a page open in the phone's own apps, and only when you tap them.
- **Shortcuts on pages** - A page can take you to the app's Settings, Notifications, GPS or a list.

## Lists

- **Shared lists** - The lists made on your wall panels or in the Skypane Manager (shopping, to-do and others), with a row of chips to pick one.
- **Add, tick and remove** - Add items, tick them off, or remove them, with a 5-second Undo after a removal.
- **Quantities** - Each item shows how many are wanted; tap the number, or press and hold the item, to change how many are left to get.
- **Shopping trips** - While someone is out shopping, enter how many you got against how many were wanted; ticked items show who picked them up, and what was picked up clears when everyone is home.
- **Works offline** - Changes made without a connection wait on the phone, are counted on screen, and are sent in order once the phone is back online, even if you do not open the tab again.
- **In step** - Panels, the Manager and every phone show the same lists, and the open tab picks up someone else's change within a few seconds.
- **Sent to your phone** - A notification about a list opens straight on that list.

## Notifications

- **Notifications screen** - What your home told you, newest first under Today, Yesterday and earlier dates, each marked with where it came from; Skypane's own alerts also show their level.
- **Filter by source** - Tick or untick Hubitat, Skypane, Voice and Family; the app remembers, and a "Show all" line tells you when unread ones are filtered out.
- **Read and jump** - Tap a notification to read the whole message; one about a person, a list, Monitor or the driving summary then offers to open it.
- **Unread counts** - A number on the bell and, where your phone's home screen shows one, on the app icon; choose whether lists and arrivals and departures are counted.
- **In the notification shade** - Pull a notification open to read its full text. Skypane can have a newer notice replace the older one about the same thing, and family arrivals and departures are grouped together.
- **Someone at a camera** - A notification with the camera's picture; a tap opens that camera live. If you turn it on, the picture also pops up on the screen of an unlocked phone. For Frigate cameras (Skypane 3.1.134 or newer) and UniFi Protect cameras (3.1.135 or newer), and off until it is turned on for a person. From Skypane 3.1.137 on, each person's cameras are picked in the Manager: Phones → the phone → Camera notifications. Pictures in notifications can be turned off for text only.
- **Finish it from the phone** - A button on the notification, and in the list, marks a trash reminder as done or dismisses an alert of level 1 to 3 or a Voice notice, on every panel and on the other phones (needs Skypane 3.1.131 or newer).
- **Kinds and levels** - Choose which kinds of notification you get, and from which of the five levels for Skypane alerts:
  - Always on: a possible crash, "I need help", and level 5 alarms.
  - Skypane: Skypane alerts, Monitor, schedule changes, messages from Voice, Voice's own warnings, lists sent to this phone, card and plugin alerts picked in the Manager (such as trash bins and 3D printers), "Skypane is offline", and a reminder when the Tailscale backup needs a new sign-in.
  - Family: arriving at and leaving places, someone who has not arrived, driving fast, low phone battery, severe weather where they are, "I'm safe", the weekly driving summary, notes and check-ins, and sharing paused or back on.
  - Hubitat: your Hubitat notifications.
- **Quiet hours** - Set From and To in whole hours, by your Skypane's clock; notifications below level 4 still arrive and are listed, but without sound or vibration, a switch lets level 4 alerts still ring, and level 5 always rings.
- **Sounds** - Pick the sound for Hubitat, Skypane and Voice notifications from the app's own sounds or the phone's default, hearing each as you pick it, and choose for each source whether it rings through Do Not Disturb.
- **Who is told about me** - See who gets alerts about you, such as arriving, leaving, driving fast and low battery; it is set in the Skypane Manager.
- **Set in the app or the Manager** - Kinds, levels and quiet hours are saved in Skypane, for you on all your phones when your Skypane is set up per person, and can also be changed in the Skypane Manager; the latest change wins, and some are set only by an admin. Sounds, the level 4 choice and unread counts belong to each phone.
- **Recent notifications** - The latest notifications Skypane sent this phone in the last 30 days (up to 50) and what happened to each: delivered, sent, not sent because that kind is turned off, not sent because the same message had just come, or failed and why.
- **No double alerts** - When Hubitat and Skypane both send the same message, your phone gets it once.
- **Notifications from away** - If away-from-home access is off for this phone, Skypane cannot send it notifications; the app says so and tells you where an admin can turn it on.

## Life-safety alarms

- **Level 5 always fills the screen** - Gas, smoke, CO, a break-in, a crash or someone needing help takes over the whole screen, even on the lock screen, with an alarm at full volume through Do Not Disturb, once Android's permissions for this are granted (see the last item here).
- **Level 4** - A water leak or an urgent Voice message does the same for the sources you leave switched on: Hubitat, Skypane and Voice.
- **Dismiss or Open Skypane** - The alarm sounds for up to two minutes or until you dismiss or silence it; Open Skypane takes you to the Notifications screen, or to Monitor for a Monitor alert.
- **Cannot be switched off by mistake** - Level 5 alarms, a possible crash and "I need help" have no off switch in the app and ring even in quiet hours.
- **Life-safety alerts settings** - Shows whether Android allows Ring through Do Not Disturb, Full screen on the lock screen and Show over other apps, with a way to turn each one on.

## GPS tab: the family map

- **Four views** - Map, People, Trips and Places.
- **Family map** - Everyone you are allowed to see, each with a vehicle while driving (pointing the way they are going) or a figure while walking or still, in their own color, with a tag showing their name and their speed, arrival estimate or how long ago they were seen; older positions fade.
- **Places on the map** - Home and your places are drawn as circles.
- **Tap a person** - See the place or street address, an arrival estimate when Skypane has one, speed and activity (Driving, Cycling, Walking, Running or Still), phone battery and charging, how exact the position is, how long ago it was updated, and distance and direction with an arrow that turns with your phone.
  - Update location asks their phone where it is right now, and tells you if it couldn't be found or didn't answer (needs Skypane 3.1.157 or newer).
  - Navigate opens their spot in your maps app, ready for directions.
  - Share sends their spot as text with a map link.
  - Follow keeps the map centered on them until you tap Stop following.
- **People** - A list with you first: where each person is, their speed, arrival estimate, last update and battery; tap a row to see them on the map.
- **Map style** - Choose Google (standard, hybrid, satellite or terrain) or OpenStreetMap. The Google styles need a build of the app made with Google Maps and a phone with Google Play services; otherwise maps use OpenStreetMap. Street maps turn dark with the dark theme.
- **Live updates** - Family positions refresh about every 30 seconds while the map or the People list is open.
- **Check in** - Tap yourself on the map and choose Check in: "I'm here" goes to your family once, with your spot and address.
- **Send a note** - From your own card, pick On my way, Pick me up, Running late, Call me or I'm OK to send it to your family.
- **Shared once** - When a paused person answers your request with Share once, you get a notification; tap it to see where they were and when. The spot can be opened for about an hour, then it is gone.
- **Share my live location** - Make a link for anyone, family or not, that follows you for 15 minutes, 1 hour, 4 hours or until tonight; send it with any app and stop it early whenever you like. It needs away-from-home access, and it shows no position while your sharing is paused.
- **My map icon** - Choose how you look on the family's phones and the wall panels: a vehicle for driving (car, sports car, truck, SUV, off-road 4x4, van, bike, semi, motorcycle or a direction arrow), a figure for walking (person, woman or child), your initials or your own picture, in a color you pick.

## Sharing your location and your privacy

- **Share my location** - Start or stop tracking with the button on the GPS map. It runs in the background with Android's ongoing notice and, once the setup guide's permissions are granted, starts again by itself after a phone restart or an app update.
- **Sharing status** - A chip on the GPS tab shows Sharing, Paused, Passenger or Tracking off; tap it for the sharing sheet.
- **Who sees you** - The sharing sheet lists who can see your location, as set in the Skypane Manager.
- **Pause sharing** - Stops sending live positions and trips until you turn sharing back on, from the GPS tab, the tracking notice or the "Share location" tile in Quick Settings; the phone has to be unlocked first. Your family sees "paused" instead of where you are, not a broken phone, and Skypane still knows whether you are home or away.
- **Who is told when I pause** - Shown before you pause; your Skypane admin decides who is told.
- **Location requests** - When someone asks to see a paused phone, you choose Share once, Resume sharing or Not now. The request shows over every tab and as a notification, says only "Location request" on the lock screen, and expires after an hour.
- **Allowed to locate without asking** - Tick "Always allow" on a request and that person can see where you are while you are paused without asking again; you get a notice every time they look, with Stop allowing right on it. Only you can add people to this list, and you can take them off it in Settings > GPS & Family. With location tracking off, you are always asked first.
- **Ask to share** - If your admin lets you ask, send a request to a family member who has paused, from their card on the map or from the notification that they paused.
- **Locate now** - An admin can ask your phone for a fresh position from the Skypane Manager; a paused phone is not located this way and gets a request instead.
- **I'm a passenger** - Tell Skypane you are not the one driving, for a time you pick in 15-minute steps (up to about a day), or until you tap "I'm driving again"; phones an admin allows can also mark family members as passengers.
- **Who can see my trips** - Everyone in the family or only the people you pick; admins always see everyone's trips, and an admin can set this for you.
- **Approximate sharing** - If your home is set up so the family sees you only approximately, the app tells you, and others see a soft circle and "Near" a town instead of an exact spot.
- **Guest phones** - A guest's sharing ends by itself at the time set in the Manager.
- **Home and away** - The phone tells Skypane when you are home or away, using the Home location and, if you like, your Home Wi-Fi (up to two networks); you can switch this reporting off.
- **Set Home** - If Skypane has no Home yet, a phone that is at home with a good GPS fix can set it for the whole family.
- **Show the tracking notice** - Hide or show Android's ongoing tracking notice; tracking keeps running either way.
- **Trips while paused** - Trips and places recorded while you are paused stay on your phone and are not uploaded later. A trip that ends while you are paused finishes on Skypane without showing where it ended. Places, crash detection and "I'm in trouble" keep working on the phone.

## Places

- **Places list** - Home first, then your places, each with its size, who is there now, when you last arrived and whether arrivals and departures alert the family.
- **Add a place** - Name it, tap the map for the spot, and set the size from about 33 feet to 10 miles in radius; the editor warns when a place is so small (under 100 meters, about 330 feet) that arriving or leaving may be noticed late or missed.
- **Alert my family** - When you add a place, choose whether your family is told when you arrive, when you leave, or both.
- **Arrive and leave** - Arriving counts only after a short stay, so driving past does not trigger an alert, and Skypane can add a short wait before leaving counts; you are not alerted about your own comings and goings.
- **Shared with the home** - Places you add are sent to Skypane for the whole family; places made in the Skypane Manager, and Home itself, show here read-only and are changed in the Manager.

## Trips and driving

- **Automatic trips** - The phone records your trips by itself: one starts when you leave a saved place or drive off, and ends when you arrive at a place or stop for a few minutes. Very short hops are dropped.
- **Trips list** - Your trips (from your other phone too, if you have one) and the family trips shared with you, filtered by All, Me, each person, or "Needs a tag" when the trip log is on.
- **Trip detail** - The route on the map with start and end, date and time, distance, duration, average speed and top speed; tap anywhere along the route for the time, speed and address there, then open it in a maps app or share it.
- **Driving events** - Hard braking, rapid acceleration, high speed (above the limit set in the Manager, 80 mph unless changed) and phone use while driving are marked on your own trips; none are recorded while you are a passenger.
- **Driving this week** - Trips, miles, time, top speed and driving events for each person over the last 7 days; passenger trips are not counted.
- **Live on the wall panels** - While you drive, your route so far is sent to Skypane about once a minute so the panels' Travel map can show the trip.
- **Works offline** - Trips and place events recorded without a connection are kept on the phone and sent when Skypane can be reached again.
- **Trip history** - Trips stay on the phone for as long as your Skypane says, 90 days with a current Skypane Manager, and are then removed from the phone.
- **Trip log** - Optional, switched on in the Skypane Manager: give each trip a tag, what it was for (earlier answers are suggested), a vehicle, whether you were a passenger, and corrected miles if GPS got it wrong.
  - "You arrived: what was this trip?" is a quiet notification after a trip, during the hours set in the Manager, with quick tag buttons and Add details.
  - Anything you typed is kept until you save or discard it, and entries become read-only 90 days after the trip.
  - Trip log today lets you change, just until midnight, whether you are asked after trips, whether you are a passenger and which vehicle you are driving.

## Help and crash alerts

- **I'm in trouble** - A red button on the GPS tab: hold "Hold for help" for 2 seconds, and after a silent 10-second countdown (or Send now) the family members chosen in the Manager are alerted and see where you are, with your location shared every few seconds until you say "I'm safe".
- **Only you can call it off** - Cancelling the countdown or saying "I'm safe" asks for your app PIN. The app keeps sending "I'm safe" for up to an hour if needed, and tells you whether your family was told.
- **Call 911** - Always on the help and crash screens, next to your street address and GPS position to read out.
- **Keeps trying** - If Skypane cannot be reached, the alert is retried for 10 minutes, and the screen tells you if it could not be sent.
- **Help shortcut** - "Help" on the app icon opens the help screen directly, and help and crash screens work even while the app is locked.
- **When someone needs help** - Your phone shows the alert full screen with an alarm, even on the lock screen, with Navigate there, Open the map, Call 911 and I've seen it.
- **Crash detection** - A hard jolt while driving followed by a stop starts a 60-second countdown that fills the screen, with I'm OK, Send now and Call 911; if you do not answer, your crash contacts get your location.
- **Possible crash** - A jolt after which the car slowed and then kept driving is only marked on the trip map, with no alert.
- **Crash contacts** - Choose which family phones are told about a crash and whether the wall panels show it.
- **Works while paused** - Help and crash alerts still work when sharing is paused, and a help alert shares your exact spot when it is sent; the live updates that follow stay off while you are paused.

## Voice

Voice needs a Skypane Voice server in your home, and an admin has to switch it on for you.

- **Home screen mic widget** - Tap a mic on your phone's home screen and speak; Voice answers without opening the app. Add it and choose how often it asks who you are in Settings > Voice; it never works while the phone is locked.
- **Voice chat** - A message thread with Voice: type, or tap the microphone and talk.
- **Voice replies** - A switch that has Voice speak its answers out loud.
- **Conversation** - Hands-free back and forth, with Voice replies on: Voice listens again after each answer, you can tap to interrupt, and it ends when you say "stop" or "that's all", go quiet, or leave it running untouched for a long run of answers. Switch it on in Voice chat or hold the microphone.
- **Answer buttons** - When Voice asks a question, tap a button to answer; protected actions first ask for your fingerprint, face or screen lock, and such a question stays open only for a short time.
- **At home or away** - A chip shows which applies; when you are away, Voice does not unlock, open or disarm anything.
- **Floating mic** - A small microphone button you can turn Off, show In the app, or show Always over other apps (never on the lock screen); tap to ask, and Voice answers out loud.
- **Speech stays on the phone where possible** - The phone turns your speech into text and only the text goes to Voice. The app asks the phone to do this on the device; if the phone cannot, it uses its normal speech service, which on most phones is Google's and may process the audio online.
- **New chat and Clear history** - Start fresh or delete the phone's copy of the thread; the phone keeps it for 30 days, and Skypane keeps its own copy until it is cleared in the Manager.

## App lock and security

- **App lock** - Skypane opens with your 4-digit PIN, whichever way you come into the app.
- **Biometrics** - Unlock with your fingerprint or face instead, if Android rates your phone's as strong; your PIN always works too.
- **When to ask** - Choose when the app asks again: Always, after 30 seconds, 1, 2, 5 or 10 minutes away, once per phone unlock, or Don't ask (which needs your PIN first). Coming back within 2 minutes from something Skypane opened for you, such as a maps app or a share, does not ask again.
- **Wrong-PIN wait** - After too many wrong PINs the app makes you wait, longer each time.
- **Change PIN** - Confirm it is you, then enter the new PIN twice.
- **Forgot PIN?** - An admin presses Reset app PIN for your phone in the Skypane Manager, you tap Check now, and choose a new PIN.
- **Hidden in recent apps** - Android's recent-apps view shows the app without its contents.
- **Protected on the way** - With a current Skypane Manager, the app's own messages to your Skypane are sealed with a key made when the phone was paired, so the services they pass through cannot read them, and notifications from your Skypane travel with their contents encrypted. From outside, dashboard pages come over HTTPS. Diagnostics shows how your connection at home is protected.
- **Trusted phones only** - If your Skypane is set to lock a phone whose key may have been copied, that phone is held back until an admin trusts it again in the Manager.

## Away from home

- **Automatic** - At home the app talks to Skypane directly; when you leave, and away-from-home access is on for your phone, it switches by itself to an encrypted connection from outside, with nothing opened on your router.
- **Connection status** - Settings > Connection shows how you are connected right now: locally, remotely through the Cloudflare tunnel, remotely through Tailscale Funnel, or not at all.
- **Tailscale backup** - An optional second way in from outside, through your own Tailscale account, turned on in the Skypane Manager.
- **Skypane is offline** - If your Skypane at home cannot be reached, you can get a notification about it, and the app keeps showing the pages and information it saved last.

## Settings and personalizing

- **Six groups** - Connection, Notifications, GPS & Family, Security, Display, and About & diagnostics.
- **Theme** - System, Light or Dark; emergency screens keep their own alarm colors, and dashboard pages keep the look they were given in Skypane.
- **Wider screens** - Home, Devices, Lists, Notifications and Settings adapt to tablets and unfolded foldables, with more columns of device tiles and lists kept to a readable width; the other screens do not yet.
- **About & diagnostics** - Shows the app version and how the phone is connected, and opens Getting started, the phone setup guide and Diagnostics.
- **Diagnostics and logs** - A checklist of everything that could stop tracking or alerts (location, physical activity, notifications, battery, background use, crash alerts over the lock screen, tracking, last check-in, Home Wi-Fi, uploads still waiting and the connection), with a Fix button wherever Android needs a change, plus the app's last crash if there was one.
- **Share logs** - Send the app's recent log to someone helping you, through any app you pick. The app first takes out positions, network addresses, keys and the names of your people and places; the log still shows what the phone did and when, so look it over before you send it.

## Works with

- **Phones** - Android 8.0 or newer with Google Play services, which the app uses for location, places, notifications, Google maps and scanning the pairing code.
- **Skypane Manager** - Required. The app pairs with the Manager in your home, and people, permissions, places, schedules and alert rules are set up there.
- **Hubitat** - Your Hubitat hub's devices, modes, notifications and Hubitat Safety Monitor, all through the Skypane Manager; arming and disarming use a Hubitat keypad device.
- **Skypane wall panels** - The same dashboard pages and lists, your map icon, the Travel map, and crash alerts on the panels.
- **Skypane Voice** - Optional, for Voice chat, Voice replies and the floating mic.
- **Maps** - Google Maps where the app was built with it and the phone has Google Play services, or OpenStreetMap; Navigate hands off to whichever maps app you use.
- **Away access** - A Cloudflare tunnel set up by the Skypane Manager, and optionally Tailscale Funnel as a second way in.
- **Notifications** - Google's Firebase Cloud Messaging, Android's standard push service; your Skypane's notifications travel with their contents encrypted, so the push service cannot read them.
- **Phone security** - Your phone's fingerprint reader, face unlock or screen lock.

## Good to know

- **Still in testing** - The Skypane app is still in testing. It is not on Google Play and is installed by hand on a small number of test phones.
- **Needs Skypane Manager** - The app does nothing on its own: it needs a Skypane Manager running in your home, and it is Android only.
- **Set by an admin** - An admin decides in the Skypane Manager what each person can see and control, so your app may show fewer devices, pages or buttons than someone else's.
- **Manager versions** - Some features need a recent Skypane Manager; the app tells you on screen when your Skypane needs an update for something.
- **Location permissions** - Location features need Android's "Allow all the time" location permission, physical activity, notifications and unrestricted battery use. The setup guide and Diagnostics show what is still missing.
- **Full-screen alarms** - Full-screen alarms depend on three Android permissions; check them under Settings > Notifications > Life-safety alerts.
- **Away access for notifications** - Push notifications and live location links need away-from-home access turned on for your phone in the Manager. Without it, notifications show only while the app is open at home.
- **Home and away** - Switching between home and away is automatic. After Skypane at home restarts while you are out, the app can show Disconnected for a while until it finds your Skypane again; the optional Tailscale backup gives it a second way in.
- **Crash detection** - Crash detection relies on the phone's sensors and cannot notice every crash. It is a helper, not a replacement for calling 911, and "Call 911" opens the phone's dialer for you to place the call.
- **Driving events** - Driving-event markers show only on your own trips; family trips shared with you show the route.
- **Trip log** - The trip log has to be switched on in the Skypane Manager, and mileage exports are made there, not in the app.
- **Places** - Places you added on the phone are changed or removed in the Skypane Manager once Skypane has them.
- **Maps and addresses** - Map pictures come from Google or OpenStreetMap, so the map area you look at is sent to that service. Street addresses are looked up by the phone's address service (Google's on most phones), which is sent the position being looked up.
- **Camera and microphone** - The camera is used only to scan the pairing code. The microphone is used only for Voice and for a dashboard page of your own Skypane that asks for it.
- **Logging out** - Logging out deletes the trips and places on the phone.
- **Language and units** - The app is in English. Distances and speeds follow your phone's region: miles or kilometers. The trip log is always in miles.
