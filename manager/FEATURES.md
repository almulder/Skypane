# Skypane Manager - features

[Back to the Manager page](README.md)

Everything Skypane Manager can do as of version 3.1.160 (December 31, 2026).

Skypane Manager is the center of Skypane, a self-hosted dashboard for homes that run on a Hubitat hub. It runs on your own server, draws the dashboards on your wall tablets, and gives you one web page, the Manager, to set up and look after all of it. This is the full list of what is in the product today; where something is still in testing or needs another Skypane part, the line says so.

## At a glance

- **Runs at home** - One container on your own server; your home's data stays in one folder that you own.
- **Guided install** - A step-by-step setup links your Hubitat hub, weather, cameras and first tablet.
- **Wall panels** - Each tablet is a panel with its own pages, laid out by drag and drop in the layout builder.
- **About 50 card types** - Clocks, weather, calendars, thermostats, locks, cameras, energy, network, 3D printers and more, with more than 1,600 device drawings.
- **30 themes, a live sky and screensavers** - Themes for grown-ups and kids, an animated sky that follows the real weather, photo and aerial video screensavers, and a calm night clock.
- **Five alert levels** - Hubitat rules send alerts that range from a quiet reminder to a full-screen life-safety alarm, with sounds, lights, quiet hours and weather warnings.
- **Alarm keypad, PIN and guests** - A drawn alarm keypad, one panel PIN, a child lock, and guest pages for visitors.
- **Cameras** - UniFi Protect, Frigate and your own cameras, live or as light stills, with pop-ups from a rule or the doorbell. H.265 video is turned into H.264, or into plain pictures, for a panel that can't play it.
- **The family organizer** - Shared lists, notes, calendars, holidays, bin days, timers, countdowns and an alarms screen.
- **People and phones** - With the Skypane app (in testing): a family map, places, alerts, trips and mileage, and rules for who may see and control what.
- **Integrations and plugins** - UniFi Network, battery backups, Bambu Lab printers, Unraid, music through Sonos Panel, Skypane Voice, and plugins you install yourself.
- **Looked after** - A Health page, logs, a Trash with Restore, built-in Help and feedback from inside the Manager.

## Install and updates

- **One container** - A single Docker container runs the panel pages, the Manager, the link to Hubitat, a built-in message broker and camera video.
- **Unraid template** - A ready-made template sets up the container, its data folder, an optional Pictures folder and the ports; Skypane can have its own address on your network (recommended) or run in Bridge mode.
- **Docker Compose or docker run** - The same container runs on any 64-bit Intel or AMD computer or NAS that runs Docker, including Synology Container Manager and Docker Desktop.
- **One data folder** - Everything Skypane keeps lives in one folder; a second, read-only Pictures folder can hold your own photos.
- **Updates that keep your setup** - Updating swaps the program and keeps the data folder; panels reload by themselves, older settings are converted at the first start, and after some bigger changes admins get a "What changed" note.
- **Version in view** - The running version shows in the Manager's sidebar, and each panel can show a small version tag.
- **Release notes** - Every release has a changelog entry in plain words.
- **Container health check** - Docker can see when Skypane has stopped answering.

## First sign-in and guided install

- **Create the owner login** - The first visit asks you to make your own owner login; the starter sign-in from the install steps stops working once you have.
- **Guided install** - A full-screen setup opens by itself, picks up at the step where you left off, and can be run again later with everything kept.
  - **Home location** - Search for your town; it sets the weather's home and the time zone.
  - **Your preferences** - Units and date and time formats, filled in for your country and changeable.
  - **Connect Hubitat** - Lettered steps for installing and linking the Skypane Helper on your hub.
  - **Message broker** - Use the built-in one or your own; your own is tested before it is saved.
  - **Weather** - Stay with the built-in Open-Meteo forecast or add your own OpenWeatherMap key.
  - **Optional extras** - Tick people, calendars, UniFi, guest Wi-Fi, cameras, UPS, music, printers, Unraid and online photos; the ones that connect to something are tested before they are saved.
  - **Pair your first tablet** - Step by step for an Android tablet with FreeKiosk or an iPad, ending with the panel PIN and "Test this tablet".
- **Server clock check** - Skypane compares the server's clock with internet time and says so on Health when it is off.

## Connecting Hubitat

- **Skypane Helper** - A Hubitat app links your hub to Skypane with a one-time link code; you tick the devices Skypane gets, and no hub token has to be typed.
- **Hubitat Package Manager or by hand** - Your own Skypane hands out the Helper app and its drivers, so the hub code always matches the version you run.
- **Update from the Manager** - The Manager can ask the Helper to update itself and the Skypane drivers; each update is checked before it is saved, and copy-and-paste steps are there as a fallback.
- **Switch from Maker API** - Homes that were linked through Maker API can move to the Helper from Integrations - Hubitat.
- **Live updates** - Panels follow the hub as things change, also on hubs with Hub Login Security turned on.
- **Device facts** - Each device's type of connection (Zigbee, Z-Wave, Matter, LAN, cloud or virtual), last activity and health show in the Manager.
- **Devices Skypane was not given** - The Manager shows how many devices the hub has and which ones are not shared with Skypane; it never adds devices by itself.
- **Hub warnings on the panels** - Panels show a low-level warning when live updates from Hubitat have stopped or the Helper is out of date.
- **A steady link** - A short hiccup on either side does not break the link between the hub and Skypane.

## Finding your way in the Manager

- **Overview** - A greeting, the health of the hub, broker, camera video and panels, four count tiles, quick links, things that need a look and recent activity.
- **Alerts waiting** - The Overview lists alerts waiting on the panels and lets an admin acknowledge them; levels 4 and 5 ask for the panel PIN when one is set, otherwise for an extra confirmation.
- **Mode & alarm** - Change the Hubitat mode and arm or disarm Hubitat Safety Monitor from the Overview; every change asks for the panel PIN.
- **Sidebar** - Main pages, a "Manage" group in A to Z order and an "Admin" group, with Help and Send feedback at the foot; it can be pinned open or folded to icons.
- **Search (Ctrl K)** - Finds pages, views, panels, devices and rooms, and runs commands such as "Add a panel".
- **Themes** - The Manager has Light, Dark and Night themes.
- **Views and tabs** - Pages with more than one view switch at the top right or with the V key, related pages share a tab strip, and each part of the path at the top is a link.
- **Links to the exact screen** - Many hints end in a link that opens the exact page or tab they talk about.
- **Unsaved changes** - Most screens ask before you leave with unsaved changes, and when two people change the same thing you choose "Keep mine" or "Load theirs".
- **Undo and drag to reorder** - Many changes can be undone, and lists reorder by drag, with keyboard support.
- **Health pill** - A pill in the top bar says "All good" or shows what needs attention.
- **Display settings** - House-wide language, temperature, distance and speed, pressure, rain, date and time formats, first day of the week and decimals; a panel can keep its own temperature and wind units.
- **Your account** - Your profile, password, theme, sidebar and default views, plus your recent sign-ins.
- **Manager on a phone** - On a phone-sized screen the pages show a simpler, mostly read-only layout.

## Logins, rights and sign-in safety

- **A login per person** - Everyone signs in to the Manager with their own name and password.
- **Owner** - The owner is an admin nobody can remove or demote; only the owner can hand ownership to another admin.
- **Admins and ordinary logins** - An admin adds a login starting from "Family" or "Limited" rights, and can make it an admin or an ordinary login again, rename it or remove it.
- **Rights per login** - For each ordinary login an admin picks Their panel and ticks Devices, Cameras, Backgrounds (Upload only or Full), Icons, Cards, Guest Wi-Fi, all panels or their own, and "Switch devices".
- **What they see** - The Accounts page sums up in words which pages a login sees, one login at a time or everyone in one table.
- **Passwords** - Change your own password, sign out on every other browser, or have an admin set a new password for an ordinary login.
- **Sign-in codes** - An admin's password is reset with a one-time sign-in code made by another admin and used under "I have a sign-in code".
- **Wrong-password lock** - Repeated wrong passwords lock a login for a while; an admin can unlock it.
- **Confirm it's you** - Sensitive steps ask for the admin's own password, which then holds for 10 minutes on that browser.
- **Sign out after** - The house picks how long an unused Manager stays signed in, from 15 minutes to 1 week, or Never.
- **Notices about your login** - You are told when an admin set your password or made you an admin, or when a wrong sign-in code was typed for your name.
- **Sign-ins and changes history** - Each person sees their own sign-ins and changes; admins see everyone's on the Timeline and can export it.
- **Lost owner password** - It can be recovered at the server itself with a one-time sign-in code.

## Panels: adding and looking after tablets

- **Pair a tablet** - A new tablet shows a connect code; an admin approves the code and gives the panel a name.
- **Accept new panels** - A switch closes pairing when you are not adding tablets.
- **Skypane Satellite** - A tablet with the Skypane Satellite app finds Skypane on the home network by itself; "Add tablet" and "Address for tablets" help when it does not.
- **Get the Satellite app** - An Android tablet's connect screen offers a "Get the Skypane Satellite app" download when your Skypane has one to hand out; the app comes with Skypane Voice.
- **Encrypted address for panels** - Skypane also offers an HTTPS address for panels that need one.
- **Build before the tablet arrives** - Add a panel and lay out its pages before any tablet is paired.
- **Status** - Every panel in a List or as Tiles with a small picture of what it shows, its status, screen, page, guest panel, load, last check-in and version, with filter, search and sort.
- **Setup** - A tree of panels and their pages with Add panel and New page.
- **Open live** - Opens a panel's real page in a window with a size picker and sound; admins can use it, other logins only watch.
- **Panel actions** - Rename, Copy, Replace tablet, Move, Unlink and Remove; a removed panel's last settings are kept on the server.
- **Replace tablet** - A new tablet takes over a wall panel with all its settings, and Skypane hints when a waiting tablet looks like one coming back.
- **Copied-key protection** - If Skypane sees an old copy of a panel's key in use it raises an alert and can lock that panel until an admin re-trusts the right tablet.
- **Benchmark** - A speed test of the tablet, about 5 minutes, decides which weather effects and how many live cameras it can play and feeds the load meter in the builder.
- **Tablet app** - Each panel uses Skypane Satellite, FreeKiosk or a plain browser; Automatic picks for you.
- **Tablet buttons** - For a tablet with Skypane Satellite: Restart the app, Update now, Open Android settings, Voice settings and Show its connect code again.
- **LED agent** - A small helper for tablets with an LED strip, downloaded from Help & guides with a step-by-step guide; it updates itself from your own Skypane and checks each update first.
- **Panels on a phone** - On a phone the panels show as a swipe carousel with details and Open live.

## Panel settings

- **Eight tabs** - A panel's settings sit under Device, Screen, Content, and Alerts and safety, and every group says "Waits for Save", "Applies right away" or "Admin only".
- **Overview** - This tablet, its status, the benchmark and "Set up the tablet" for a new panel.
- **General** - Name, language, temperature and wind units, "Back to Home after", "Back button on pages", the version tag and who uses the panel.
- **Look & Feel** - Theme, background and sky, weather effects with a try-it button, font and edge margin.
- **Pages & bar** - The main page, the order of the bar, hidden pages, adding a page, the bar's style and edge, swiping and page dots.
- **Screen & sleep** - Tablet app, brightness, screensaver, calm clock, screen off and waking, music screensaver and light strip.
- **Content** - People, calendars, cameras and music for this panel, each with a link to where it is set up.
- **Satellite app updates** - A new Skypane Satellite version waits for a yes: on the tablet's own quiet notice (Update now, or Later for 6 hours), or in the Manager for one tablet or all. An alarm or timer due within 15 minutes is mentioned first.
- **Alerts & sounds** - The five levels explained, the lowest level shown, sound and quiet hours, the notification light, the chime, alarms and Echo timers.
- **Security** - The panel PIN, PIN pad sound, how long the PIN stays unlocked, unlocking doors from this panel, the keypad and its mode keys, and guest lockdown.
- **Per-page settings** - Each page has its own name, alias and look, or follows the main page.
- **Tests** - Send a made-up alert of any level to one panel, or play a weather effect on it for up to 30 seconds.
- **Grandfather clock chime** - Chimes every 15 minutes, 30 minutes or hour between the hours you pick, in Westminster, Whittington, Single bell or Soft tones, and stays silent in quiet hours.
- **Copy a panel** - A panel's whole setup can be copied to a new panel.

## Pages and the layout builder

- **Pages** - A page has a name and a short alias, can be on several panels at once, and one page per panel is its main page.
- **Pages library** - Lists every page with a picture, the panels and guest panels it is on, and the devices on it; create, duplicate, rename, add to a panel, or delete to the Trash.
- **Pages from Hubitat rooms** - Create a page for every Hubitat room at once, as ordinary cards you can edit, and rebuild a page from its room later.
- **Drag and drop** - Cards are dragged onto the page, moved, and resized from eight handles.
- **Grid or Free** - A wall-panel page snaps its cards to a grid or lets you place them freely, with overlap if you allow it; phone pages are arranged as List or Free.
- **Try it** - Switch from Arrange to Try it to use the page as it works on the wall; it is a demo, so nothing switches for real.
- **Screen sizes** - Pick the tablet's screen from a list by brand or type your own size. The builder tells you when the page's size isn't the panel's real one, and one button fixes it.
- **Card palette** - Find cards by search or by category: This page's room, Devices, Climate, Security, People, Time & planning, Cameras & pictures, Info, Network, Plugins and Your cards.
- **Undo, Redo, Copy, Cut, Paste, Duplicate** - Work across pages and panels, with a right-click menu and keyboard shortcuts.
- **Card settings** - Five tabs for each card: Shows, Style, Actions, Show when, and Size & position.
- **Style** - Presets first, the rest behind "More options", and one button to reset a card's style.
- **Show when and highlight rules** - A card can show or light up by rules on a device's own readings.
- **Join touching cards** - Two cards that meet along an edge are drawn as one shape.
- **Page settings** - Three tabs, Page, Layout and Editor, for the page's name and look, its grid and the editor's options.
- **Focus and Full screen** - Hide the side columns, or see the page alone as it will look on the wall.
- **Show on the panel now** - Try a look on the real panel before saving it.
- **Save status and drafts** - The bar shows "N unsaved changes" or "All saved", keeps a draft in the browser, and Discard asks first.
- **Unfinished cards** - Cards that still need a device or setting are listed, and Save offers to fix them first.
- **Things that went missing** - Cards whose device was removed and buttons whose page is gone are flagged, and a refused Save says why in plain words.
- **Load meter** - Shows how heavy a page is for its tablet.
- **Templates** - Start a page from a template, including a Home and a Room layout for every theme; save your own, export them and import others.
- **Saved cards** - Keep a card you set up with "Save to my cards" and reuse it anywhere.

## Cards: home and info

- **Clock** - A greeting, the time and the date, with 12 or 24 hours, date styles, color and shadow; a tap on the time opens Alarms.
- **Weather** - The weather now and a forecast of up to 14 days for up to six places, a tap on a day for its hours, and a colored ribbon when a warning is up.
- **Calendar** - Week and Month views and what is coming up, with holidays and event icons.
- **Who's home** - The people who are home or away, as a row of faces, big avatars or a count.
- **Inside / outside** - Two temperatures side by side.
- **Pages** - Some or all pages as tiles; a tap opens the page.
- **Guest Wi-Fi** - A QR code guests scan to join the guest network.
- **System** - Whether the hub, broker, cameras, network, weather and the panel are working; you pick the rows.
- **Batteries** - Every device whose battery is running low, with your own low level.
- **Power now** - What uses power right now, biggest first, with a total.
- **Energy flow** - Solar, grid and battery power flowing into the house with moving dots.
- **AI status** - The AIs Skypane Voice uses, with each one's balance and reset date (needs Skypane Voice).

## Cards: devices and rooms

- **Blank card** - An empty card you fill with up to 25 pieces placed freely: Device, Light, Switch, Fan, Door, Lock, Garage doors, Gate, Devices+, Value, Text, Picture and Bins.
- **Thermostat** - Shows and sets a thermostat in Dial, Arc, Big number or Compact style, or in 12 more looks from Halo ring and Thermometer to Glass orb and Twin rings.
- **Garage doors** - Draws a garage of 1 to 4 doors, single or double-wide, from any mix of opener, contact or tilt sensor; a tap opens or closes after the PIN.
- **Gates** - Draws 1 to 4 sets of gates with ten ways a gate opens; a tap opens or closes one after a question and the PIN.
- **Room header** - The room's name, what is on or open, and all on and all off buttons.
- **Room's devices** - The room's lights, switches, fans, shades or all of them; tap one, hold for more.
- **Doors & locks here** - The room's doors, windows and locks.
- **Room's cameras** - Up to four of the room's cameras, live or as stills.

## Cards: security

- **Alarm (HSM)** - Shows Hubitat Safety Monitor's state and arms or disarms; styles are State + buttons, Buttons, Badge and Keypad.
- **Door locks** - Your locks and a lock-all button.
- **Doors & windows** - What is open.
- **Safety** - Smoke, CO, gas, water and freezer sensors: all clear, or what is wrong.
- **Mode** - Shows Hubitat's mode and changes it with the panel PIN.
- **Notifications** - Lists the alerts up on this panel with an x each, or shows a small button while some wait.

## Cards: time and planning

- **List** - A shared shopping, to-do or chores list any panel can tick, add to and remove from, with one-tap chips for usual items.
- **Notes** - A family note board with sticky notes anyone can pin up or take down.
- **Bins / Trash** - Outdoor bins, indoor bins and bags with pickup schedules (weekly, every few weeks, a weekday of the month, seasonal), holiday shifts, a reminder and "Taken out".
- **Countdown & timers** - Countdowns to a date and timers with presets, shared across panels, with a full-screen "Timer up", flashing lights and an announcement on house speakers.
- **Timer** - As many timers as you need, set right on the panel, each with Pause, +1 min and Reset, and "Also ring on the other panels". A tap on the clock lists them on the Timers tab, next to Alarms.

## Cards: people, cameras, pictures and music

- **Family** - Who is home, away or at a place, as avatars, a list or a map (needs the Skypane app; an admin places it).
- **Travel map** - Where the family's phones are while out, with each person's last 30 minutes (needs the Skypane app; an admin places it).
- **Camera** - A camera or a saved view live; a tap opens it full screen.
- **Last seen** - The newest people, packages, cars and animals from your Frigate cameras; a tap plays the clip.
- **Slide show / Picture** - One picture, or several as a slide show with ten transitions plus Mix.
- **Now playing** - What a speaker plays with album art, play or pause, next and volume, in styles Row, Chip, Card, Big, Cover, Strip and Volume only, with grouped speakers and a record player when there is no cover.

## Cards: network and servers

- **Internet** - Your internet lines with a traffic graph, latency, an uptime bar and a speed test button.
- **Network map** - Internet, gateway, switches and access points with moving orbs along the lines; "Arrange for me" lays it out.
- **Status tabs** - A row of tabs with a dot and a big number each: internet, gateway, Wi-Fi, switches, Protect and clients.
- **Clients & gateway** - Wi-Fi, wired and guest clients, the gateway's CPU and memory, and the line in use.
- **UniFi devices** - Every UniFi device with an online dot.
- **PoE power** - How much PoE power the switches use, the hungriest ports and the switch temperature.
- **Clients** - Every phone, TV, computer and gadget on the network.
- **Client log** - Who joined, left or moved to another access point, newest first.
- **Network values** - Single values from UniFi, such as Internet with its dot or ping.
- **Network activity** - The network's recent events, newest first.
- **UPS / battery backup** - Wall power or battery, charge, runtime left, load and the last power event (read only).
- **3D printer** - One Bambu Lab printer: the job, progress, time left, temperatures, filament and its camera (read only).
- **3D printers** - All your Bambu Lab printers at a glance.
- **Unraid server** - One Unraid server's health, array, CPU and RAM, temperatures, containers and updates in five layouts (read only).

## Cards: plugins and your own

- **Plugin card** - A card that comes from an installed plugin, with its own settings and devices.
- **Your cards** - Cards people make or upload on the Cards page, such as the examples Big switch, EV battery and Power graph.

## Device drawings and controls

- **More than 1,600 device drawings** - Lights, fans, appliances, doors, shades, valves and much more; about 400 have parts that move or light up with the device.
- **Three pickers** - Choose from Icons, Device Images or Multi-Function Images for any device.
- **Devices+** - Paired appliances in one drawing: washer and dryer, TV and soundbar, projector and screen, microwave and oven, double ovens, pool and hot tub, and a boiler.
- **Multi-Function Images** - One drawing whose parts follow different devices, with your own part names and a status line.
- **Plant and tree builders** - Put together a plant or tree drawing by picking the plant, its pot or planter, and the pot and flower colors.
- **Values and buttons** - Up to 16 values per device, your own buttons and value names, and "Also controls" for a second device.
- **Sizes** - Sliders take a drawing or value up to 500% of its normal size, and pieces can grow and shrink with the card.
- **True to life** - A light shows its real color, shades follow their position, and icons can be still or animated.
- **Press and hold** - Holding a device opens a control card or a fly-out wheel; holding a light gives brightness, warm to cool, hue and saturation.
- **Are you sure?** - Unlocking, opening a garage door or turning the water back on asks first.

## Themes, backgrounds and sky

- **30 themes** - Skypane's own look plus Broadsheet, Hololine, Night Drive, Sunday Den, Pebble, Aluminum, Atelier, Clear, Remote, Lucent, Reach, Residence, Alpine Lake and Pine Mist, and 15 kids themes.
- **Kids themes** - Brick builder, Craft studio, Dinosaur, Dream house, Fairytale and unicorn, Jungle safari, Kawaii kitty, Ocean, Pixel quest, Princess, Puppy pals, Rescue heroes, Space explorer, Storybook and Sweet treats, with animated characters that peek around the cards.
- **Theme options** - Each theme has modes and its own colors, and most have variants; "Let the theme style every card" lets it override the cards' own tint and border.
- **A look per page** - A page can follow the panel or have its own theme, background, sky and font.
- **Backgrounds** - Built-in pictures, your own, and every theme's background, usable with any theme.
- **Rotate pictures** - Your backgrounds or online photos take turns behind the cards with a transition each time.
- **Animated sky** - A sky behind the page with day and night colors, stars, the sun and moon on their arc, clouds and a choice of landscapes; per page it can move, stand still or be off.
- **Weather effects** - Rain, snow, leaves, wind, fog, lightning, drops on the glass and dust play as the weather is outside; the tablet's benchmark decides which ones it can play.
- **Fonts** - 20 bundled fonts plus your own imported ones, for a panel, a page or a single card.

## Screensaver, calm clock and brightness

- **Screensaver** - After a while untouched the panel shows your pictures, a picture folder, online photos or aerial video, with a clock, date, weather and status lines; a tap wakes it.
- **Look** - All day, Calm clock at night, or Calm clock only.
- **Clock and info** - Choose the clock's size, font and corner, a slow pan and zoom on photos, the photo's date and place, and up to three status lines from alarm mode, open doors, waiting notices and the next event.
- **Clock and info opacity** - Fade the clock and words to help prevent screen burn-in.
- **Calm clock** - A dim night clock with its own hours, color (White, Warm, Red or your own), size, font and optional date.
- **Info on the calm clock** - The same as the screensaver, or its own: next alarm, weather now, tomorrow's weather, alarm mode, open doors and windows, alerts, next event and one device.
- **Calm clock when the room is dark** - The panel goes calm by itself when the lights go off, using the tablet's light sensor or a Hubitat one (under Brightness).
- **Music screensaver** - While a chosen room plays music, the screensaver shows a turning record with the album cover as its label, the song and its progress. Tap it to see the cover big.
- **Screen off at night** - The screen goes black in the hours you set; a touch wakes it.
- **Wake when someone walks up** - The tablet's camera or a Hubitat motion or presence sensor ends the screensaver and calm clock and wakes the screen, and the screen can stay up while someone is there.
- **Brightness** - With Skypane Satellite: a brightness range from 0 to 100% and "Adjust to the room's light", measured per room with a live light reading, all day or only between the hours you pick.
- **Brighter with touch** - Touching a dim screen brings it halfway up to its highest brightness, for 10 seconds after the last touch.
- **Real backlight on some wall panels** - On a panel with buttons next to its screen, Skypane can dim the screen itself and one of its buttons can turn it fully dark, without a glow. The button lights can go dim or off with it. Needs the panel's own login.
- **Extra dimming in the dark** - For tablets that are still bright at their lowest brightness: darkens the screen further in a dark room (Off, Light or Strong); level 4 and 5 alerts, the PIN pad and Settings stay at full brightness.
- **Alerts and the screensaver** - Level 4 and 5 alerts wake the screen, and you choose for the house or per panel whether level 1 to 3 alerts keep the screensaver off until dismissed.
- **Test on panel** - Shows the screensaver or calm clock on the real panel for 15 seconds with the settings you are editing.

## On the panel

- **Home, rooms and your own pages** - A panel has a main page, a page per room if you like, and any pages you make.
- **Room bar** - The bar holds the alarm button, Home, your pages, Cameras, Music, the bell and the gear, in six styles (Pill, Rail, Segmented, Tabs, Chips and Split) on any edge.
- **Always, folded or swiped in** - The bar can stay on screen, fold to a small handle, or hide until you swipe it in from the edge (bottom, left or right).
- **Swipe between pages** - A sideways swipe goes to the next page, with page dots to tap.
- **Quick settings** - On the Home page of square panels, a swipe down from the top edge shows Volume, Mute, Brightness, Auto brightness and, on Echo devices, the microphone; a swipe up anywhere closes it. The Manager shows the same settings, except the microphone.
- **Back to Home** - The panel returns to its main page after a time you set, and pages can show a Back button.
- **Personal views** - "Who's here?" (off until you switch it on for a wall panel) shows the same Home page with one person's things first; the panel can also pick the view by who is home or who it belongs to.
- **Settings on the tablet** - The gear opens Settings after the panel PIN, with a sound mix for speaking, chimes and alerts, the child lock, the panel PIN and, with Skypane Satellite, the tablet's own settings; on a tablet with FreeKiosk, a button opens FreeKiosk's settings (behind its own PIN) and another opens Android's settings.
- **Settings when offline** - Settings still open, with the panel PIN, when Skypane cannot be reached, so the tablet's Wi-Fi can be fixed.
- **Refresh by itself** - "New version ready" or "Devices changed in Hubitat" shows with a Refresh button, and the panel reloads at a quiet moment.
- **Lost connection bar** - The panel says when it has lost Skypane and reconnects by itself.
- **Missing page message** - A button that points to a page no longer on the panel says so, and how to fix it.

## Round screens (Echo Spot)

- **Seven built-in round pages** - Home, Clock, Weather, Light, Thermostat, Scenes and Now playing, each adjustable part by part: background, colors, sizes, fonts and shadows.
- **Your own round pages** - Any page of the panel can be made round in the builder.
- **Swipe, dots and auto-change** - Swipe between round pages with dots along the bottom curve; pages can change by themselves after a set time.
- **Quick settings pull-down** - A swipe down from the top shows Brightness, Auto brightness, Volume, Mute, the microphone, Home screen, Calm clock now and Open Settings.
- **Long-press for Settings** - With no gear on a round screen, a long press anywhere opens Settings.
- **Alerts on the circle** - A level 4 or 5 alert fills the circle, and level 1 to 3 notes show as a pill above the dots.
- **Round keypad** - The alarm keypad and PIN pad fit the round screen.

## Alerts

- **Five alert levels** - 1 Reminder (blue), 2 Finished (green), 3 Action needed (amber), 4 Damage (orange) and 5 Life safety (red), one color per level everywhere.
- **Full-screen alerts** - Levels 4 and 5 fill the screen with the level, a heading and the message, are spoken, and sound until dismissed; "Dismiss - we're on it" asks the panel PIN and clears the alert on every panel.
- **Silence** - When the admin allows "Silence without the PIN", Silence stops the sound on that panel for 5 minutes while the alert stays up.
- **Notes** - Levels 1 to 3 show as a note above the room bar with an x; level 3 plays a gentle sound, level 1 a short tone, level 2 is silent.
- **Wrong panel names caught** - An alert that names only panels that don't exist goes to every panel and phone, and the Manager shows which name is wrong.
- **How long an alert stays** - Levels 1 and 2 go after 60 seconds and levels 3 to 5 stay until dismissed, unless the rule sets its own time.
- **One in front, the rest wait** - The most serious alert shows first; the others wait in the Notifications list, reached from a button on Home or the bell on the bar, with "Dismiss all".
- **Where a dismissal counts** - Levels 3 to 5 clear on every panel, levels 1 and 2 on that panel only, and Hubitat hears every dismissal.
- **Quiet hours and lowest level** - Per panel: no sound below level 4 in quiet hours or quiet Hubitat modes, an option to hush level 4 too, and a lowest level shown; a level 5 always shows.
- **Notification lights** - A tablet's LED strip or any Hubitat light shows the level's color and flashes for a level 4 or 5, with a brightness per level; the strip can also show the alarm state.
- **Weather warnings** - Warnings from your weather source join the alerts with a storm icon and stay until they end or are dismissed; you set which level each kind of warning gets.
- **Card and plugin alerts** - Bins, 3D printers and plugins raise their own notes at levels 1 to 3.
- **Crash banner** - A possible crash sensed by a family phone shows on the panels as a level 5 with who and when (needs the Skypane app).
- **Camera pop-ups** - A Hubitat rule or the doorbell makes chosen panels show a camera or a saved view full screen for a set time.
- **Skypane's own notices** - Panels say when the hub link or the Helper needs attention, and can show Skypane Voice's notices as a bar.
- **Someone at a camera** - With Frigate, a camera can pop up on the panels you pick when it sees people or packages (cars and animals if you like), once until it's quiet again. Phones can get a notification from UniFi Protect and Frigate cameras: each person has their own picks, camera by camera, all the time or only while a guest mode is on (or off), and everything is off at first.
- **New device joined** - With UniFi Network, the panels you pick can show a small notice when a device the network has never seen joins it.
- **Try it** - Send a made-up alert of any level to one panel; nothing reaches the hub.

## Alarm, keypad and panel PIN

- **Alarm button** - The room bar shows Alarm, Arming, Armed or Disarmed and opens the keypad.
- **Alarm keypad looks** - 87 keypad drawings in six sets (Realistic, High-tech, High-tech 2, Futuristic, Modern, and Wide, big buttons) or a plain PIN pad, with body color, backlight and size.
- **Mode keys** - Disarm, Away, Home and Night to start; add Vacation, Custom, Chime and Bypass, and hold-to-press Panic, Fire and Medical; each key has its own label and can arm, disarm, set a Hubitat mode or run a device.
- **Skypane Keypad** - Disarm from a panel with your own Hubitat alarm code; the hub checks the code, so Hubitat Safety Monitor knows who disarmed, and Skypane never keeps it.
- **Panel PIN** - One PIN of 4 to 8 digits for every panel guards Settings, unlocking, garage doors and valves; set it on a panel or, as an admin, in the Manager.
- **Wrong PINs** - Repeated wrong PINs pause the pad with a countdown.
- **How long the PIN stays unlocked** - Set separately for the alarm and for everything else.
- **Child lock** - "Child lock now" or "Lock automatically" after a set time; while locked, only the alarm keypad and Settings work.
- **Rules for devices** - A group of devices can need the panel PIN to turn on, open or unlock, and can be limited to chosen panels.

## Guests

- **Guest Wi-Fi** - Set the guest network from UniFi or by hand; each panel's QR card can Show, Hide or show only in guest mode.
- **New guest password** - With UniFi, Skypane can give the guest network a new password after guests leave, every few days at a time you set, or when you ask.
- **Picture in the code** - The QR code can carry a picture of your own in the middle.
- **Guest modes** - The Guest Wi-Fi page shows Hubitat's guest-mode switches, and an admin can switch them there.
- **When guests stay** - While a chosen Hubitat switch is on, chosen panels ask the PIN for everything or keep the screen off until touched.
- **Blur the calendar** - While guests stay, calendar cards on the panels you choose are blurred, set per panel; a tap asks the panel PIN and shows them for a short while.
- **Guest panels** - Make a set of guest pages for a screen size, with its own bar style, a Music choice, the switches that turn it on and the panels that use it.
- **Guest pages on the panel** - While a guest switch is on the panel shows the guest pages instead of its own; the gear asks the panel PIN, and the panel's own pages stay until "Stay unlocked" runs out or the lock button is pressed. Level 4 and 5 alerts still show there, with a Silence button, and dismissing one asks the PIN; camera pop-ups still open.
- **A look of their own** - Guest pages can look like the panel or have their own theme, background, sky and font.
- **LEDs for guests** - On a panel with its own LEDs, pick a color and brightness for while guests stay, or turn them off; alerts keep their own colors.
- **On the safe side** - A panel that has not heard from the hub since it restarted shows the guest pages.
- **Voice in guest mode** - While a guest switch is on, voice speakers set to "Limited" can use only the devices on a guest list. In testing: it needs a matching Skypane Voice update, and without that update nothing is limited.

## Devices, groups and rules

- **Devices** - Every device from your hub by room or A to Z, as a list or tiles, with filters such as room or state, or as a sortable table.
- **Count tiles** - Lights on, open doors and windows, unlocked locks, low batteries and devices not responding at a glance.
- **Device editor** - How a device shows on the panels, its room, drawing and rules, plus its details, recent events and the panels that show it.
- **Control** - A login with the "Switch devices" right can switch a device from the Manager; it asks for the panel PIN where a panel would, every command goes on the Timeline, and doors can be locked from the Manager but never unlocked.
- **Bulk changes** - Change the room, how devices show, the PIN rule, whether panels may switch them, or hide and show many devices at once; export the list as CSV.
- **New devices found** - The Manager tells you when the hub has new devices and lets you review how each shows.
- **Groups / Rules** - Groups of devices with rules: the panel PIN, which panels may control them, a phone check, and the people who get them on their phones and their own panel.
- **Voice** - Pick which devices Skypane Voice may use: every device or only the ticked ones.

## Cameras

- **UniFi Protect and your own cameras** - Skypane reads your Protect cameras and live views, and plays other cameras from an RTSP, RTMP or MJPEG address with its built-in video.
- **Frigate** - Cameras from a Frigate recorder, next to your others. Skypane only looks and never changes anything there.
- **Live** - Every camera your login may see at once in the Manager, as Spotlight or Side by side, with recent motion.
- **Setup** - A table of every camera with its name, room, streams, the panels that show it and a test picture, plus camera details you can copy and "Pull cameras again".
- **Camera views** - Named tabs of a few cameras for the panels' camera page, from Protect or made in Skypane; each panel can order, rename or hide them.
- **Camera page on the panel** - Layouts Single, 2 x 2, 3 x 3, one big with five and one big with two, plus "My layouts" for 1 to 16 cameras.
- **Full screen with sound** - A tap opens a camera full screen, live with sound; it closes by itself after a while.
- **Live or stills** - A panel shows live video, or stills that refresh on their own and go live when tapped, which is lighter for slower tablets.
- **Hidden per panel** - A camera switched off for a panel never plays or shows its name there.
- **Smaller stream in grids** - Grids can use each camera's lighter stream.
- **Full camera support** - An optional download for cameras the built-in video cannot play.
- **Cameras from away** - In the Skypane app, cameras show refreshing stills and a tap plays up to a minute of live video (needs the Skypane app).

## Music

- **Music page** - The Music button on the room bar opens Sonos Panel, a separate page for Sonos players.
- **Music started anywhere** - Speaker cards notice music started from a phone or another app within seconds.
- **Album covers** - Covers show on cards, on the round Now playing page, on the music screensaver and in the Skypane app.

## Lists, notes, calendars, timers and alarms

- **Lists** - Shared lists with quantities: add, tick and remove items with Undo, "Remove ticked items", an icon or emoji per list and one-tap chips for usual items.
- **Shopping trips** - A list taken out on a shopping trip shows who got what, and ticked items clear when everyone who went out is home (needs the Skypane app).
- **Notes** - A note board; pinned notes show on the panels.
- **Calendars** - Subscribe to calendar links (iCal) with a name and color, checked every few minutes or on demand; each panel picks its calendars.
- **Event icons** - Rules put an icon on calendar events by their words.
- **Holiday calendars** - Holidays for any number of countries and states, with observances by kind, and an optional key for more.
- **Timers & countdowns** - House presets for every Countdown & timers card, up to 12 of each; running timers survive a restart.
- **Alarms screen** - Tap the time on any clock to see, add or change alarms, or swipe one left to delete it, with Undo; each alarm has its days, label, tone, volume that grows or starts full, and snooze, and can turn devices on or off as it rings.
- **Ringing alarm** - An alarm fills the screen with Stop and Snooze, and the next alarm shows under the panel's clocks.
- **Alarm tones** - 20 built-in tones, plus up to 10 of your own.
- **Alarms in the Manager** - See and edit each panel's alarms from the Manager too.

## Weather

- **Sources** - The built-in Open-Meteo forecast needs no key; add your own OpenWeatherMap key or a Hubitat weather device, and each weather card picks its source.
- **Place search** - Find a town for a weather card or the home location.
- **Warnings** - In the US, warnings can come straight from the National Weather Service for your whole county or only for your home's spot; you choose the alert level for extreme warnings, other warnings, watches, and advisories, or hide them.

## People and personal views

- **People** - Add the house's people from Hubitat presence devices or any device, and set each one's name, color, icon, order and when they count as home.
- **Personal views** - A per-person version of the Home page with their greeting, rooms, calendars, lists and favorites first.
- **A person's panel** - A wall panel can belong to one person; it then shows only that person's devices and follows that person's schedule.
- **Safety stays the same** - The alarm, the panel PIN and locks work the same in every view.

## Phones and the Skypane app

- **Needs the Skypane app** - Everything in this group and the next four needs the Skypane phone app for Android, a test build that is not on Google Play yet.
- **Add a phone** - Show a QR code in the Manager and scan it with the app on the home Wi-Fi.
- **Phones page** - Every phone with its model and Online or Offline, its facts, Portrait or Landscape, its name and who it belongs to.
- **Phone pages** - Each phone gets its own pages, made as List or Free in the same layout builder; a page can be copied to another phone and is fitted to its screen.
- **Away from home** - Paired phones reach their own pages from outside the house with nothing opened on your router, with a switch per phone.
- **Tailscale backup way in** - A second way in from away through your own Tailscale account, with a warning before its sign-in runs out.
- **Encrypted** - The app's requests to Skypane and the answers are sealed with a key made when the phone was paired, at home and away, and push notifications from your Skypane are sealed for each phone.
- **Home only** - The Manager and pairing are for use at home; away from home a phone reaches its own pages, and a live location link opens just that one page.
- **Unlink, replace or delete** - Stop a phone at once while keeping its pages, settings and trips, let a new phone take them over, or delete it to the Trash.
- **Re-trust and Reset app PIN** - An admin can trust a phone again after a key warning, or make it ask for a new app PIN. Both ask for the admin's password.
- **Where it is** - The last check-in, battery and paused state, with "Request location" and a request to share again; a paused phone is asked, never located.
- **Phone health** - Lists the phone settings that can stop location or alerts.
- **Live location links** - See the links a phone shared and stop one at once.
- **Map icon** - Pick the icon shown while driving and walking, a color, initials or your own picture.
- **Notifications** - A switch per kind of push for each person: Skypane alerts from a level you pick, family, Voice, Hubitat, cards and plugins, and Skypane itself; life-safety pushes are always on. A phone gets pushes only while "Away from home" is on for it.
- **Finish a notice from the phone** - A button on the notification marks a trash reminder as taken out, or dismisses an alert of level 1 to 3 or a Voice notice, on every panel and on the other phones (needs a newer Skypane app).
- **Quiet hours for phones** - Between two times, pushes below level 4 arrive silently; level 5 always rings.
- **Recent pushes** - A 30-day log of every push with its level, sender, text and how it went, plus "Send a test push".
- **One push per message** - When Hubitat and Skypane send the same text within seconds, the phone gets it once.
- **Skypane is offline** - Phones are told once when the house's Skypane has not answered for about 3 minutes; each person can turn that off.

## Family map, places and alerts

- **Family map** - One live map of everyone with the app, and a list of who is Home, Away, At a place or Driving, with battery and last heard.
- **Map layers** - Street, Terrain, Dark and Satellite; satellite pictures are free for US homes or come with your own Esri key.
- **Places** - Search an address or drop a pin, set the radius and the people, and get alerts when they arrive or leave, with a wait time so a quick pass sends nothing.
- **Home area** - Skypane's home spot can be moved and resized.
- **Trips** - A person's trips for any of the last 90 days with the route colored by speed, stops and driving events, and a replay with pause and a scrubber.
- **Driving alerts** - Hard braking, rapid acceleration, high speed, phone use, and a speed alert above a speed you set.
- **Crash alerts** - When a phone senses a crash, the chosen phones get a full-screen alert with the location.
- **"I need help" and "I'm safe"** - A help press in the app goes to the chosen phones as a level 5 push with the location; a later "safe" press tells the same people.
- **Notes and check-ins** - A quick note or a check-in from the app goes to the family's phones.
- **No Show** - An alert when a person is not at a place by a time on chosen days.
- **Low battery alert** - An alert when a person's phone drops below a set percent.
- **Severe weather where they are** - US weather service warnings for the place a person is, while away from home.
- **Weekly driving summary** - Each week every family phone gets a summary of the trips it may see.
- **Who gets alerts** - Pick the phones that get alerts about each person.
- **Privacy per person** - Approximate location, who can see a person and their trips and how far back, who may ask them to share, a notice when sharing is paused, and "Guest until" for a visitor.

## Trips & mileage

- **Mileage log** - Admins see anyone's trips; a login linked to a person sees their own.
- **Trips (90 days)** - Recent trips with Tag, What for, Vehicle, Passenger and a miles override, and a "Needs a tag" filter.
- **Trip log** - Every trip of a phone that belongs to someone, kept for good, by date range, with totals per tag in miles and dollars.
- **Lock and history** - A trip can be changed for 90 days, then it is locked; every change is listed with who made it.
- **Export** - A PDF mileage log, Excel or CSV, by dates such as tax year or quarter and by tag.
- **Tags** - Preset and your own tags with a color, counted as Business, Medical, Charity or Personal.
- **Vehicles** - One household list of vehicles and a default vehicle per person.
- **Asking and rates** - Set when the phone asks what a trip was for, and the dollars-per-mile rate per year and kind.

## Phone access and schedules

- **Phone access** - Who sees and controls what from the app; a new person gets nothing until given groups.
- **Groups for phones** - Device groups with an order, an icon, and a name and icon per device as phones show it.
- **Off, View or Control** - Each person gets each group as Off, View or Control, the same on all their phones.
- **Phone PIN required** - Marked devices ask for the phone's own fingerprint, face or screen lock before they turn on, open or unlock.
- **Mode and alarm rights** - Per person: change the mode, arm the alarm, disarm with their own keypad code, and "Only when home".
- **Watch list** - The locks, doors and windows that count for safety, shown on the phones' Home tab.
- **Monitor groups** - View-only groups of readings to watch, such as locks, smoke, water and batteries, with what counts as good and optional notifications.
- **Schedules** - Named, colored weekly schedules, such as kids' hours, shown on a month calendar.
- **What follows a schedule** - Per person: which groups go View only or Hidden outside the hours, and which rights work only in the hours.
- **Override** - For a while: allow everything, use another schedule or View only, with an optional message to the person's phone.

## Skypane Voice

- **Needs Skypane Voice** - Everything in this group needs a Skypane Voice server on your network; Skypane Voice is with a small group of testers today.
- **Let Skypane Voice join** - Voice shows a code, an admin types it in the Manager and confirms with their password; no key is shown or typed, and Voice can be disconnected at any time.
- **Voice status** - The joined Voice's name, version, when it joined and when it was last heard, with a link to its own page.
- **Devices it can use** - You pick the devices Voice gets; Voice's own safety settings decide what it will do by voice.
- **Alarms by voice** - An alarm set on a voice speaker rings on its linked panel with Stop and Snooze and shows on the Alarms screen.
- **Reminders by voice** - A reminder that is due shows as a quiet note on the panel where you asked until someone taps Done, and can go to a person's phone. It needs Skypane Voice 1.1.8 or newer.
- **Echo timers** - A timer said to an Echo that runs Skypane Voice shows in the corner of its linked panel, counts down full screen for the last 15 seconds in one of 8 styles, and rings there, with +1 min, Pause and swipe to delete.
- **Speakers and panels** - Each speaker is linked to the panel that shows its alarms and timers; a tablet with Skypane Satellite links by itself.
- **Voice in the app** - Per person: talk to Voice from the Skypane app, with "Control devices" and "Lists & info"; for a phone that counts as away, Voice does not unlock, open or disarm.
- **App chats** - Skypane's copy of what was said to Voice from the app and its answers, kept 30 days.
- **Lists to phones** - Ask Voice to send a list to chosen phones.
- **Notices on panels** - Voice's own notices, such as a low AI balance, show as a bar on the panels you pick and as a push on phones.

## Integrations

- **Integrations page** - One page with a tab per connection, a status for each and one "Save and restart" bar.
- **Add an integration** - Install only the integrations you use; turn one off or uninstall it later.
- **Hubitat and MQTT broker** - The hub link, and the built-in broker or your own.
- **UniFi Network** - Your console's address and key feed the network cards, the guest Wi-Fi and the UPS list, with a speed test.
- **UPS** - Battery backups from UniFi, a NUT server or the UPS's own network card; read only.
- **Printers** - Bambu Lab printers found and read directly on the home network, read only, with alerts for a finished or failed print.
- **Unraid** - Unraid servers (7.2 or newer) read with a read-only key.
- **Online photos** - Pictures for screensavers and backgrounds from Unsplash, Pixabay, Pexels and NASA; the first three need your own free key and NASA needs none, with a test and a count of requests left.
- **Satellite maps** - Free US aerial photos or your own Esri key for the map's Satellite layer.
- **General** - The sign-out timer and the time zone.

## Plugins

- **Install a plugin** - Install a plugin file after a trust screen that shows its author, version, fingerprint, what it may do and what it says it reaches on your network.
- **Nothing by itself** - Plugins are never downloaded or updated on their own; an update shows what changes first.
- **Installed plugins** - Switch a plugin on or off, update it, or remove it with or without its saved data; each shows Running, Stopped or Crashed.
- **A plugin's own tab** - Each plugin gets a settings tab that Skypane itself draws.
- **What a plugin can add** - Its own cards for the panels and alerts at levels 1 to 3 that can also go to phones.

## Libraries: backgrounds, icons, cards and pictures

- **Backgrounds, Icons and Cards** - Three libraries with Gallery and List views, uploads, what uses each item, and "Use on a panel".
- **Icons** - Browse by category and by still or animated.
- **Community cards** - Uploaded cards are checked before they are installed.
- **Picture folders** - An admin picks the folders, from the Pictures folder or a network share, that slide shows, backgrounds and screensavers may use.
- **Aerial videos** - A library of slow aerial video for the screensaver, by category, with no key needed.
- **Add-ons** - Import layout templates someone exported, and manage imported fonts.
- **In use** - Something that is still in use says where before it can be removed.

## For your Hubitat rules

- **Skypane Notifier** - A Hubitat device your rules use to show an alert on the panels, with a message, level, panels, heading, time and tag.
- **Tags** - Sending the same tag again updates that alert instead of adding another, and Dismiss clears it by name on every panel.
- **Any notification app** - Any Hubitat app that can notify a device can send text to the panels; a short code at the start of the text sets the level, panels, tag and time.
- **Show Camera and Show View** - A rule shows one camera, up to four, or a saved view full screen on chosen panels.
- **Speak** - A rule says text on all speaking panels or on named ones, and can set their speaking volume.
- **Buttons and states for rules** - Rules can react when an alert is dismissed or silenced, and read the highest level up now, how many alerts are up and who dismissed what where.
- **Is Skypane up?** - The hub hears a heartbeat and Skypane's health state, so a rule can tell you when the server is offline.
- **Skypane Phone devices** - Each phone can be a Hubitat notification device, a presence sensor and a "place" your rules can read.
- **Lists and timers from rules** - Rules can add to a list, tick an item, pin a note or start a timer.

## Health, logs and safe-keeping

- **Health** - Shows what Skypane can reach, checked every 30 seconds with 24-hour bars: the hub and its live events, the broker, cameras, UniFi, guest Wi-Fi, the Music page, calendars, the Notifier and the server clock.
- **Notice, Warning, Problem** - Every health problem has a severity and must be seen twice before it counts; parts your house does not use are never a problem.
- **Check now** - Run every health check at once.
- **Panel check-ins** - Each panel reports that it is connected, its version and the page it shows.
- **Timeline** - A log of problems, alerts, sign-ins and who changed what, with filters and export; admins choose whether it keeps 30, 90 or 365 days.
- **Logs** - With "Keep logs" on, the server and each panel keep the last 24 hours of key events to look at or download; passwords, keys, PINs and camera addresses are left out.
- **Trash** - Deleted pages, panels, pictures and templates wait 7, 14 or 30 days with Restore, Delete now and Empty Trash; when the disk is nearly full, the oldest things can be deleted early.
- **Last good copy** - Skypane keeps a last good copy of panel settings and of house files such as lists, alarms, timers and bins, and puts it back if one is damaged, with a line on the Timeline.
- **Automatic panel backups** - Copies of each panel's settings are kept on the server as they change; there is no screen for restoring one by hand.

## Help and feedback

- **Help & guides (F1)** - A searchable Help with 74 topics in 8 sections, "See also" links and buttons that take you to the page a topic is about.
- **Help where you are** - A "?" at the top opens Help, on most pages at the topic for that page, and some setting groups have their own "?".
- **Word help** - Words such as alias, bar, benchmark and quiet hours are underlined; a tap shows a short meaning, and Help has a glossary.
- **Alert level key** - A "?" beside the alert levels on the Overview and in a panel's settings shows the five levels in their colors.
- **Send feedback** - Any login can report "Something's wrong", "An idea" or "Confusing", sees exactly what will be sent, and can take lines out before sending.
- **Point at it** - From the top bar, point at a spot on the page, add a picture of it and mark it up with an arrow, box, pen or text; names of devices, rooms, panels, people and logins are blurred in a picture of a spot, and a report takes up to 4 pictures.
- **My reports** - Every report you sent with its status and the team's replies; you can answer, and admins can see the whole house's reports. When the team asks you a question, the report says so and your panels show a quiet notice.
- **Public issues** - Each report is posted as a public issue so it can be followed; pictures are kept 90 days.
- **Logs with a report** - With "Keep logs" on, an admin's report can carry the last 24 hours of logs. The box starts ticked and can be unticked. The logs name your devices, panels, pages and logins and the addresses they came from, are locked so only the Skypane team can open them, and are deleted after 30 days.

## Works with

- **Hub** - Hubitat Elevation, through the Skypane Helper, including Hubitat Safety Monitor, modes, lock codes, Hubitat Package Manager and any app that can notify a device.
- **Tablets** - Android tablets with FreeKiosk or the Skypane Satellite app, Amazon Echo Show and Echo Spot devices converted to run Skypane Satellite, and tablets with an LED strip.
- **Server** - Unraid, Docker Compose, plain Docker, Synology Container Manager and Docker Desktop on Intel or AMD hardware.
- **Other Skypane parts** - The Skypane app for phones and Skypane Voice with its Skypane Satellite tablet app; additional plugins are separate downloads.
- **Cameras** - UniFi Protect, Frigate, and cameras with an RTSP, RTMP or MJPEG address.
- **Network and power** - UniFi Network, and UPSes through UniFi, NUT or the UPS's own network card.
- **Music** - Sonos, through the separate Sonos Panel page.
- **Printers and servers** - Bambu Lab 3D printers and Unraid 7.2 or newer.
- **Weather and maps** - Open-Meteo, OpenWeatherMap, a Hubitat weather device, the US National Weather Service, OpenStreetMap, USGS and Esri.
- **Pictures and calendars** - Unsplash, Pixabay, Pexels, NASA, iCal calendar links, and holidays from Nager.Date with Calendarific as an optional extra.
- **Away access** - Skypane's own relay for the app, and Tailscale as an optional backup.

## Good to know

- **Still in development** - Skypane is under heavy development in private; there is no public download or install guide yet. It changes often, so do not rely on it yet for alarms, locks or safety.
- **You need a Hubitat hub** - Skypane shows and controls the devices you share from your hub.
- **Intel or AMD only** - The container runs on 64-bit Intel or AMD computers; there is no build for Raspberry Pi or other ARM computers.
- **English only** - The language settings are in place, but English is the only language today.
- **Up to 50** - A house can have up to 50 panels and phones together.
- **The phone features need the Skypane app** - It is a test build for Android and not on Google Play; away from home it uses a small relay run by the Skypane project that passes messages along without being able to read them.
- **The voice features need Skypane Voice** - Voice in guest mode is in testing and limits nothing unless your Skypane Voice has the matching update.
- **Skypane Satellite comes with Skypane Voice** - Without it, tablets use FreeKiosk or a browser, and the brightness and tablet buttons are not available.
- **Echo devices are not Alexa here** - An Echo works with Skypane only after it has been converted to run Skypane's own apps; Skypane itself has no link to Alexa.
- **Tested mostly on Android** - The guided install has steps for an iPad, but iPads have had far less testing.
- **US only** - National Weather Service warnings and the free satellite pictures cover the United States.
- **Read only on purpose** - UPS, 3D printer and Unraid cards only show; Skypane never sends them commands.
- **Music needs Sonos Panel** - Skypane has no player of its own.
- **Weather effects depend on the tablet** - Slower tablets play fewer effects and can show cameras as stills.
- **Plugins are programs** - A plugin runs its own program on your server, so install only plugins you trust.
- **Feedback is public** - Reports become public issues; check "What will be sent" before you send.
- **Help is a little behind** - The built-in Help does not yet cover all of the newest features.
