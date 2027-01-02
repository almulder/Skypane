# Skypane Manager — what's new

Skypane is developed in a private repository; this is the plain-words list of what each release added or fixed. Newest first.

## 3.1.161 · Jan 2, 2027
- **Serious alerts are always heard,** even with the panel's volume at 0 (unless that panel's alert sounds are turned off). Alarms and timers still follow the volume slider, and the panel now says so when it's at 0.
- **An alarm ringing during a serious alert:** the alert is on top, and the alarm is still there to stop afterward.
- **A finished timer closes the screensaver,** so you can see which one ended. During the panel's screen-off hours the screen stays dark and you only hear it.
- **Your settings are safer:** when a settings file can't be read for a moment, Skypane keeps using the last good one and doesn't save over it. The Health page says so if it lasts.
- **With Skypane app 0.47.0 or newer:** logging out ends that phone's notifications, "I'm safe" says whether anyone was told, a phone with location tracking off says so, and the person you ask for their location sees who asked.

## 3.1.160 · Dec 31, 2026
- **A volume slider on the music screensaver,** with a mute button. When rooms play together it sets the volume of the whole group. It shows with the other music buttons, except on round screens.
- **On an upright screen,** the music screensaver has more room for the song and its buttons.

## 3.1.159 · Dec 31, 2026
- **A calmer record:** the turning record on the music screensaver takes six seconds a turn on every panel.

## 3.1.158 · Dec 31, 2026
- **The Manager opens sooner:** the first page no longer waits for the layout builder.
- **Calmer on slow tablets:** small moving decorations stand still where a tablet has trouble with them; warnings keep moving. You can turn this on or off for each panel.
- **Lighter camera video in full screen** on smaller panels, for UniFi Protect cameras. Skypane turns on the medium video quality in Protect for this.
- **Busy sensors** such as power meters no longer keep a panel redrawing. Lights, locks and alerts still show at once.
- **A tablet's motion camera rests** while nothing uses it.
- **Dashboards on a phone** rest while you aren't looking at them; alarms, timers and alerts go on.
- **Less work for the server** when several phones are connected, and panel pages load again faster.
- **Fixed:** wrong theme colors on some older browsers.

## 3.1.157 · Dec 31, 2026
- **Update location (for the phone app):** a coming app version can ask a family member's phone where it is now, for people you already see on your family map.
- **Less work for the server:** a missing fast part is back, so pages, panels and updates need less of the processor.
- **Cameras rest behind a dark screen:** live pictures on a panel stop while its screen is off, and come back with it.
- **Alarms after a lost connection:** a panel reads its alarms again as soon as it is connected.
- **Safer after a power cut:** more of your settings are fully saved before the old copy is replaced.
- **Printers:** a printer connection that stops unexpectedly is tried again by itself.
- **Manager:** search boxes keep your place and letters while results load, and pages say so when something can't be read.

## 3.1.156 · Dec 31, 2026
- **The music screen's record turns more slowly on slower tablets**, in smaller steps. After a new
  benchmark the tablet gets another try at full speed.
- **Fixed: the note that video needs a benchmark** stayed in the Manager after a good benchmark.

## 3.1.155 · Dec 30, 2026
- **Less work for tablets:** the sky, moving theme backgrounds and the music screen's record are lighter to draw, and more
  rests while a screensaver is up or nothing in the house changed.
- **The room bar answers right away:** a button lights up as soon as you tap it.
- **Less work for the server**, and a much shorter log.

## 3.1.154 · Dec 30, 2026
- **Clocks and dates are less work for a tablet** on every page.
- **The tablet's camera rests** when the screensaver no longer wakes on it (FreeKiosk tablets).

## 3.1.153 · Dec 30, 2026
- **The music screensaver is lighter work for slower panels**, and most cards rest while a screensaver is up.

## 3.1.152 · Dec 30, 2026
- **Less work for the panel** while Sonos Panel is open in Skypane, and after you leave it.

## 3.1.151 · Dec 30, 2026
- **Fixed: Play, Pause and Next on the music screensaver** did nothing for some speakers. They now work for every room you
  pick for it, and rooms playing as a group are controlled together.
- **Less work for slower panels** while a screensaver is up.

## 3.1.150 · Dec 30, 2026
- **Lighter screensavers.** While a screensaver is up, the page behind it rests, which takes load off every panel. Wake the
  panel and it is up to date right away.
- **A smoother record** on the music screensaver, most of all on slower panels.
- **Fixed: a camera opened by the doorbell or a rule** could come up behind the screensaver. It now shows in front, and the
  screensaver comes back when the camera closes. In the screen-off hours the screen stays black.

## 3.1.149 · Dec 30, 2026
- **A record player that looks real.** The music screensaver shows a turning record with the album cover as its label. It
  gets up to speed, coasts to a stop on Pause, and turns more smoothly on slower panels. Tap it to see the cover big, tap
  again for the record. The blurred cover fills the background behind both.
- **More album covers.** Covers from a music library whose folder has parentheses or an apostrophe in its name now show.
- The Now playing cards show the new record too, for a song without a cover.

## 3.1.148 · Dec 30, 2026
- **Music screensaver buttons that keep up.** Play / Pause now changes the moment you press it, instead of staying on the
  old one until the next song, and your other panels with the same music follow quickly. Previous and next light up when
  pressed, and a song skipped while paused shows right away.

## 3.1.147 · Dec 30, 2026
- **When a camera notifies your phone.** For each camera you now also pick when it sends pictures to your phone: all the
  time, only while a guest mode is on (any of them, or the ones you pick), or only while no guest mode is on. Each
  person has their own choice, and cameras picked before keep sending all the time.

## 3.1.146 · Dec 29, 2026
- **A screen that is really dark.** On a wall panel with buttons next to its screen, "Screen on or off" now turns the
  screen fully off, without a glow. A touch or any button brings it back, and so do level 4 and 5 alerts, alarm clocks
  and Echo timers. Skypane Voice keeps listening.
- **Button lights to match.** Pick right there whether the button lights go off, to 1 %, dim, or stay on meanwhile. Their
  brightness now goes in steps of 1 %, and all the way to off in a dark room.

## 3.1.145 · Dec 29, 2026
- **Phone notifications open again with Frigate connected.** A phone's notification settings could not be read while
  Frigate's cameras were on; now they open, and you can pick Frigate's cameras for each person.
- **Camera notifications come back sooner** after your UniFi Protect console restarts.
- **The brightness you see is the real one.** For a wall panel whose real backlight Skypane sets, the Manager keeps
  "Now at …" current and notices when the panel didn't take a new brightness.
- **A tip for a wall panel that goes black by itself:** the Manager now says which setting on the panel to change.

## 3.1.144 · Dec 29, 2026
- **Guest panels, easier to set up.** The Guest panels page now looks like the regular panel settings, with a picture of
  each page. A button on Panels → Status opens it.
- **A theme and LED color for guests.** A guest panel can have its own theme, and on a panel with LEDs its own color and
  brightness. Alerts keep their own colors.
- **Calendar in guest mode, per panel.** Choose on each panel whether its calendar is blurred while guests stay.
- **Notices you can read.** Notices and pop-ups are readable in every theme, and older panels no longer show empty boxes
  where an emoji should be.
- **A tidier Manager.** Notices are on the Overview, new panel requests have their own page under Admin, the sidebar has a
  thin scroll bar, and the Save bar is much easier to see.

## 3.1.143 · Dec 28, 2026
- **One look for "microphone off".** When Skypane's page shows that a panel's microphone is off, it now looks the same as
  on the Echo devices: a soft red ring around the screen, and "Microphone off" for a moment.

## 3.1.142 · Dec 28, 2026
- **Button lights that keep up.** On a wall panel with buttons next to its screen, the lights behind the buttons now go off
  and on together with the screen. While the screen is asleep they can be off, dim or always on.

## 3.1.141 · Dec 28, 2026
- **Real screen dimming on some older wall panels.** On a panel with buttons next to its screen, Skypane can now dim the
  screen itself, not only the picture, and it goes fully dark when the screen is off. It needs the panel's own login.

## 3.1.140 · Dec 28, 2026
- **A sharper small picture of older wall panels** in the Manager. It was right but blurry; now it looks like every other
  panel's.

## 3.1.139 · Dec 28, 2026
- **Fixed: cards in the wrong place on some older wall panels.** On a wide page the cards could be too wide, too far
  right or missing. Now every card sits where you put it.
- **Fixed: the small picture of an older panel** no longer turns yellow in the Manager.

## 3.1.138 · Dec 28, 2026
- **Fixed: Screen & sleep opens again.** On a panel whose calm clock shows its own info lines, clicking the tab did
  nothing. No settings were lost.
- **Pages and the Music page fill the screen.** The margin around them is now 0 unless you set one, also on panels you
  already have. A page with its own margin keeps it, and a round Echo Spot looks as before. To get space back:
  Look & Feel → Spacing, and Content → Music.
- **Fixed: the button lights on a touch screen with side buttons** come back by themselves after the panel restarts.
- **Fixed: dragging the room bar with a mouse** shows the drag as it should.

## 3.1.137 · Dec 27, 2026
- **Camera notifications: each person picks their own cameras.** Phones has a new tab for it: turn it on, then pick
  people, packages, cars or animals for each camera you want. Everything is off at first, and a new camera stays off
  until you pick it. UniFi Protect and Frigate cameras are in one list with a search box.
- **Pick your cameras again after this update.** The earlier picks were for the whole house and don't carry over; until
  you pick, no camera notifications are sent.

## 3.1.136 · Dec 27, 2026
- **Reminders by voice show only where you asked.** Ask on the kitchen Echo, and only the kitchen panel shows the note,
  not every panel. If you ask on a speaker without a panel and nobody hears the reminder, every panel shows it, so it
  isn't lost. It needs Skypane Voice 1.1.8 or newer.

## 3.1.135 · Dec 26, 2026
- **New: phone notifications from your UniFi Protect cameras.** When a camera recognizes a person or a package, phones
  can get a notification, once per visit. You can add cars and animals for each camera. It's off until you turn it on
  for each person. The picture in it, and a tap that opens the camera, need a newer Skypane app, which isn't out yet.
- **A camera you have in both UniFi Protect and Frigate tells you once,** when it has the same name in both.
- **Arming or disarming from a phone:** when the hub gives no clear answer, Skypane now checks right away what the alarm
  really is.

## 3.1.134 · Dec 26, 2026
- **New: Frigate cameras.** If you run [Frigate](https://frigate.video/), a free camera recorder that recognizes people,
  packages, cars and animals, add it under Integrations. Its cameras then work like your other cameras.
- **A camera can pop up when someone is there.** People and packages to start with; you can add cars and animals per
  camera and pick the panels. It pops up once, until it's quiet there again. One switch turns this off.
- **New card: Last seen.** The newest pictures of people, packages, cars and animals. A tap plays the clip.
- **Phones can get a notification** when someone is at a camera, off until you turn it on for each person. The picture
  in it needs a newer Skypane app, which isn't out yet.
- **Skypane only looks at Frigate:** it never changes or deletes anything there.

## 3.1.133 · Dec 26, 2026
- **Fixed: an alert with a misspelled panel name is no longer lost.** When a Hubitat rule named only panels that don't
  exist, its alert showed nowhere, even a smoke alarm. Now it goes to every panel and phone.
- **The Manager tells you which name is wrong,** on the Overview and under Health, also when just one of several names is
  wrong. Speech, a camera or a volume sent only to a wrong name still goes nowhere, but now you're told.
- **Chats from the app's home screen widget** say "widget" on the Voice page.
- **Many outdated words fixed** in the Manager, its Help and the setup guides.
- **Smaller fixes:** a saved guest Wi-Fi password is hidden until you press **Show**, the time of an alert is no longer
  cut off on the Overview, and a switch that did nothing is gone.

## 3.1.132 · Dec 26, 2026
- **Reminders by voice, the panels' part.** When a reminder is due, every panel shows a quiet note until someone taps
  **Done** on any of them. A reminder no speaker could say shows as **Missed reminder**, with one short tone (never in
  quiet hours). It needs a newer Skypane Voice; until then nothing changes.
- **A reminder can go to a phone.** It rings in quiet hours too, unless that person has level 4 silent then. Each person
  has a **Reminders** switch.
- **Panels set to a higher "Lowest level shown" still show reminders.** Guest pages and phones never show the notes, and
  a reminder doesn't wake a dark screen.
- **Guest mode has a new tick**, "Set and read reminders", off until you turn it on.

## 3.1.131 · Dec 25, 2026
- **Finish a notice right from your phone.** A trash reminder can be marked **Taken out**, and an alert of level 1 to 3 or
  a notice from Skypane Voice can be dismissed, with a button on the phone's notification. It does what the button on a
  panel does, on every panel, and the notice comes down on the other phones too. It needs a newer Skypane app; until
  then your phones work as before.
- **Alerts of level 4 and 5 have no such button.** And a tap never clears an alert that got worse or changed in the
  meantime: the phone shows the new text first.
- **A louder alert now replaces the quieter one** on the phone instead of standing next to it.
- **The Timeline says who finished a notice** from which phone.

## 3.1.130 · Dec 25, 2026
- **Fixed: an alert that gets worse now reaches your phones again.** When a Hubitat rule raised an alert that was still
  up to a higher level, the panels showed and sounded it, but the phones got nothing new. Now it goes to the phones
  again, at once. Repeats at the same or a lower level stay quiet, and an alert that keeps jumping up and down rings the
  phones at most once every 5 minutes for a level they already got.

## 3.1.129 · Dec 25, 2026
- **Fixed: a panel now always shows your page the way you built it.** On an upright screen 600 pixels wide or less, such
  as a small tablet, the panel put the cards one under another, in a different order than the Manager showed. That
  stacking is gone, on every screen. Phones keep their own pages.
- **The builder tells you when a page is built for another screen size than the panel has**, because the cards look
  different there. **Use this panel's size** changes the page to fit; Undo takes it back.
- **Fixed:** the Manager said a page with another shape is shown "with bars" on the panel. It is stretched to fill the
  screen, and the Manager now says so.

## 3.1.128 · Dec 25, 2026
- **An Echo's app never updates by itself anymore.** A new version of the Skypane Satellite app waits for a yes. The Echo
  shows a quiet notice, **Update now** or **Later (6 hours)**: no sound, never on a dark screen, never over an alarm or
  alert, and not on guest pages.
- **Alarms come first.** When an alarm or timer rings within 15 minutes, Skypane says so before it updates, and you
  choose. While one is ringing, the update waits.
- **Update one Echo or all of them** on the Manager's Panels → Status, under the panels.
- **Wireless debugging from Skypane.** A switch in the Manager (the panel's Screen & sleep → Tablet app) and on the Echo
  (the gear → Tablet): on for 1 hour, then off by itself. It needs a newer Skypane Satellite app, which comes with
  Skypane Voice; until then the switch isn't there.
- **Android settings on FreeKiosk tablets.** The gear → **Tablet** → **Open Android settings**, behind the panel PIN. It
  needs FreeKiosk's MQTT connection.
- The help has a new page for setting up an Echo: updates and Wireless debugging.

## 3.1.127 · Dec 24, 2026
- **Remote control cards keep up with fast presses.** A card made only of buttons can now send 50 commands in 10 seconds
  (6 before), so quick volume presses all go through. Cards with their own code, and plugins' cards, can send 12.
- **On and Off always work on a remote** (a device with more than 8 buttons), even when Hubitat already shows it that
  way. Never to a garage door, a valve or anything that needs the panel PIN.
- **Button numbers up to 100** (20 before). Fixed: a card's numbered button was refused.
- **Devices with more than 12 buttons** show a list and one Press button on the Manager's Devices page.
- **FreeKiosk's settings open from the panel.** On a tablet that runs FreeKiosk: the gear → **Tablet** → **Open FreeKiosk
  settings**; FreeKiosk then asks for its own PIN. So you can pick **Corner Taps** in FreeKiosk (Security → Return to
  Settings, FreeKiosk 2.1.0 or newer), and tapping fast on a card, such as volume, no longer opens FreeKiosk. With
  Corner Taps the button needs FreeKiosk's MQTT connection. The tablet setup guide has the new step.
- The [card guide](../additional-cards/CARD-GUIDE.md#21-why-the-limits-are-there-and-how-to-ask-for-more) now says why
  each limit is there, and how to ask for more.

## 3.1.126 · Dec 24, 2026
- **After an update, an open Manager page signs out and loads the new version by itself.** Before, a tab left open kept
  running the old version until you refreshed it. If you are just signing in, or already signed in again in another tab,
  you stay signed in. A layout you were working on is offered again; other changes you hadn't saved are lost.
- Wall panels and phones aren't signed out. A tab opened before this version needs one last refresh by hand.

## 3.1.125 · Dec 24, 2026
- **"Who's here?" is off unless you switch it on,** also on panels you already have. It's the row of faces on a panel's
  Home page: Panels → the panel → General → Who uses it → Show the avatar row.
- **Never on phone pages:** a phone belongs to one person. A phone also no longer switches to someone else's view when
  they're the only one home.

## 3.1.124 · Dec 24, 2026
- **Changing an alarm or timer uses the whole screen,** with Delete, Cancel and Save always in view. On a small screen
  they were below the edge.
- **One column:** each alarm and timer is a row across the screen. The line that said where an alarm came from is gone; a
  name you gave it still shows.
- **Swipe left to delete** an alarm or a timer, with Undo for 5 seconds. Delete in the editor works the same way.
- **No PIN** to delete an alarm on a panel.

## 3.1.123 · Dec 24, 2026
- **Fixed:** Auto brightness, turned off in a panel's quick settings, came back on after a few seconds. It now stays off.
- **The panel and the Manager follow each other:** brightness, Auto brightness and volume are the same settings in both
  places. The volume is remembered after a restart.
- **Mute:** quick settings and the Manager can mute a panel. Alarms, timers and level 4 and 5 alerts still sound.
- **Microphone switch:** on Echo devices with Skypane Satellite 0.8.0 or later, quick settings can mute the microphone. It
  follows the device's own mute button.
- **Volume buttons:** the buttons on an Echo move the slider too.
- **No PIN** for any of these, also with child lock on. The Echo Spot's pull-down has them too.

## 3.1.122 · Dec 24, 2026
- **Quick settings on the Home page only (square panels):** the swipe down and its small handle are no longer on the other
  pages. Swipe up from anywhere, or tap beside it, to close it; the page behind it doesn't react.
- **Out of the way of a timer:** it closes when an Echo timer counts down its last seconds or rings.
- **Lighter to draw:** the page behind it is no longer blurred, meant for the slower Echo Shows.
- **Room bar at the top:** "Swipe in from the edge" is now for the bottom, left and right only, because a swipe down from
  the top opens quick settings. A bar at the top that was swiped in now shows folded; tap it to open.
- **Fixed on the Echo Spot:** the swipe down didn't open the pull-down on a page you built yourself.

## 3.1.121 · Dec 24, 2026
- **Quick settings on square panels:** swipe down from the top edge, or tap the small handle at the top center, for the
  speaker volume, the screen brightness and auto-dim. Round screens already had this. On a panel whose bar sits at the
  top, the bar keeps that edge. (New in 3.1.119; one swipe is enough since 3.1.121, where it could take several.)
- **Fixed:** that swipe no longer changes a light or scrolls a list it starts on.

## 3.1.117 · Dec 23, 2026
- **Measure a room's light:** Screen & sleep → Brightness now shows the panel's light reading live. Turn the lights off
  and press "This is dark", turn them on and press "This is bright", and the whole brightness range is spread over what
  that sensor sees in that room. You can type the two numbers too.
- **Only between:** a panel can follow the room's light only during the hours you pick (clock times, sunset or sunrise)
  and stay at one brightness the rest of the day.
- **Moved:** "Show the calm clock when the room is dark" is now under Brightness, next to the other room light settings.
  What you set stays.
- For tablets with the Skypane Satellite app; the app needs no update.
- **Fixed:** a tablet whose screen was black at night, or bright for an alert, could go back to its usual brightness for
  no reason.

## 3.1.115 · Dec 23, 2026
- **Timers next to Alarms:** a tap on the clock opens a screen with two tabs, Alarms and Timers. Set a timer with +, pause
  it, add a minute or cancel it; tap its card to change its length or name, or to delete it. Timers set by voice on an
  Echo linked to the panel show there too. Round screens have it as well.
- **As many timers as you need:** it was 4 at a time on each panel.
- **Stop takes a timer off the list.** A panel timer that rang while nobody was there stays, quiet, for a day.
- **Fixed:** "Time's up" could open behind the Alarms screen, where you heard it but couldn't see it.

## 3.1.113 · Dec 23, 2026
- **Wake when someone walks up:** one switch now ends the screensaver and the calm clock and wakes the screen in the
  screen-off hours, using the tablet's camera or a motion or presence sensor from Hubitat. If you never picked a wake
  sensor for a panel, the switch shows Off there; turn it on once (Screen & sleep → Screen off and waking).
- **The screen stays up while someone is there:** in a dark room, the calm clock waits until you stop moving in front of
  the panel. It has its own switch.
- **Fewer false wakes:** with the Skypane Satellite app, the screen's own light changing in a dark room no longer counts
  as someone moving.
- **Screensaver and calm clock:** a tap on the time only shows the panel now. Alarms open from the clock on your page.

## 3.1.112 · Dec 22, 2026
- **Brighter with touch:** touching a dim screen brings it halfway up to its highest brightness, and it goes back 10
  seconds after the last touch, also on the calm clock and the screensaver. On for every panel with the Skypane
  Satellite app or FreeKiosk; one switch per panel turns it off (Screen & sleep → Brightness).
- **The calm clock's own info:** it can show its own lines instead of the screensaver's: the date, next alarm, weather
  now, tomorrow's weather, alarm mode, open doors and windows, alerts, next event and one device. Panels you have now
  keep looking the same until you change it (Screen & sleep → Calm clock at night).
- **Alarms screen:** the X is gone. Tap anywhere that isn't an alarm to close it. Its buttons also work when your finger
  slides a little on the glass.

## 3.1.111 · Dec 22, 2026
- **Full screen opens right away:** a camera shown as pictures (MJPEG) now opens full screen with its small moving
  picture and turns sharp when the camera's main video arrives, about 5 seconds later. Until now you saw a still.
- **Smoother pictures:** up to 20 a second on a page and 15 in full screen, instead of 10. Cameras hidden behind full
  screen aren't drawn meanwhile, which saves the panel work.

## 3.1.110 · Dec 22, 2026
- **Cameras as pictures:** Video format has a new choice, Pictures (MJPEG), for a panel that shows every video as solid
  green. It plays 10 pictures a second, without sound. Automatic picks it on a Crestron touch screen, and on any panel
  whose playing video turns out to be solid green. It needs full camera support, and up to 12 cameras in the house can
  play this way at once. A 3D printer's camera shows as a refreshing still there.
- **Smoother start:** Android's big play button should no longer show over a camera that is still starting.
- **H.264 conversion:** each frame is now sent whole, which is easier for an older tablet's video chip.

## 3.1.109 · Dec 22, 2026
- **H.265 cameras on older panels:** a panel that can't play an H.265 camera (a Crestron touch screen, for example) now
  gets its video turned into H.264 while it watches; other panels keep the original. It needs full camera support
  (Integrations → Cameras), which can now be added at any time. Without it, the camera shows as a refreshing still.
- **Video format:** a new choice in a panel's camera options (Automatic, Original or H.264) and on each camera card,
  which follows its panel unless you change it. Converting uses the server's processor, so it is limited to 4 cameras
  at once on a page and 6 in the whole house.
- **Panel pictures:** a panel's small picture in the Manager is no longer sent when it comes out as one flat color, as
  the all-yellow one from a Crestron touch screen.
- **Screen size:** a panel whose browser reports a page wider than its screen now gives the Manager the smaller size.

## 3.1.108 · Dec 22, 2026
- **The right look on an older browser:** on a panel whose browser is Chrome 95 (Android 5.1), the clock, the thermostat,
  Now playing, the guest lockdown screen and the timers now have the sizes and colors they have on any other panel. A few
  themes still show small differences, such as a plain weather card in Ocean. Other panels don't change.

## 3.1.107 · Dec 22, 2026
- **Panels with an older browser:** on Chrome 95, the last one for Android 5.1, a panel showed an empty page with only
  the sky going from day to night over and over, and its benchmark stopped at 0 %. The page loads there now. Not
  everything looks right on such a browser yet: the clock is small, the thermostat dial and the Now playing buttons have
  the wrong size, and the guest lockdown screen doesn't hide the page behind it.

## 3.1.106 · Dec 21, 2026
- **Alerts on guest pages:** while a panel shows its guest pages, only level 4 and 5 alerts show and sound there, always
  with a Silence button. Dismissing one always asks for the panel's PIN. The other alerts are back with the panel's own
  pages. The doorbell and alert cameras still open.
- **Clear trips and routes** is the new name of "Delete trips" on a phone's Trips tab. It clears the trips shown in
  Skypane, their GPS routes and places visited; the trip log keeps every trip. A phone that belongs to nobody has no
  trips in the trip log, and Skypane says so before you clear them.
- **Reset app PIN and Re-trust** ask for your password first.
- **Connecting Skypane Voice:** the Manager now says that Voice shares its AI test scores, what is in them, and where to
  turn it off.

## 3.1.105 · Dec 21, 2026
- **Settings files are safer:** when a panel's settings, the schedules, the guest panels, the guest lockdown or Voice's
  guest mode can't be read for a moment, Skypane keeps using the last good settings and never saves over the file. A
  damaged file is put back from its last save, and the Manager's pages say when a file can't be read.
- **The safe side when there is no good copy:** until you restore a backup, people who aren't admins can only look on
  their phone, Voice speakers are limited while guest mode is on, and calendars stay hidden on the panels.
- **Guest lockdown** is remembered by each panel, also after a reload.
- **Alert levels in Hubitat rules** can be sent by their full name, such as "Life safety" or "Action needed". A level
  Skypane doesn't know now goes out at level 3 or higher, not as a silent note.

## 3.1.104 · Dec 21, 2026
- **Waiting alerts:** a level 4 or 5 alert that waits behind another one now always takes the screen, with its own
  sound, when the one in front ends or is dismissed. Before, it could stay silent in Notifications.
- **The family's places, privacy and alert settings are safer:** Skypane keeps a last good copy of that file and puts
  it back if the file is damaged, and never saves over it while it can't be read. Help alerts keep working meanwhile,
  and the family maps show no locations until it can be read.
- **Pages** now shows which guest panels use a page, and such a page can't be deleted until it is taken off the guest
  panel.

## 3.1.103 · Dec 21, 2026
- **Guest pages in the layout builder** now open on the guest panel's own panel, not the first panel in the list.
- **Guest pages get their own Look & Feel:** theme, background, sky and font, per panel using the guest panel.

## 3.1.102 · Dec 21, 2026
- **Skypane Voice in guest mode:** Devices → Voice has a new card. Pick the devices guests can use by voice, what
  else Limited speakers may still do (timers, alarms, weather, lists, calendars, where people are, announcements,
  chat history), and set each speaker to Full access or Limited.
- **While a guest switch is on,** Skypane refuses a Limited speaker's device that isn't on the guest list, and Voice
  says "That isn't available in guest mode." Full access speakers work as always. Needs a Skypane Voice update that
  says which speaker heard each request; until then nothing changes.

## 3.1.101 · Dec 21, 2026
- **Guest panels:** Panels → Guest panels lets an admin make a set of pages just for guests, built for one panel's
  screen size. Pick its pages, the room bar style, whether guests get Music, the guest switches that turn it on, and
  the panels of that size that use it.
- **While a guest switch is on,** those panels show the guest pages instead of their own. The gear asks the panel's
  own PIN; then its own pages show until nobody touches it for a minute (adjustable) or the lock button is pressed.
  The screensaver works as normal.
- **Panels → Status** is now a sortable list with a small picture of each screen (round for an Echo Spot) and its
  age. Opening Status asks every awake panel for a fresh picture. Tiles is still one click away.
- **Panels → Setup** folds the other panels when you open one. On an Echo Spot, Edit layout for the Spot itself
  opens the first page in its list.

## 3.1.100 · Dec 20, 2026
- **Skypane in a Docker bridge network:** the guided install now has a "Skypane's network" step. Give Skypane its
  own address on your network (recommended), or let phones through Docker's network count as home after ticking
  "I accept this risk" and entering the admin password.
- **Unlocking by voice from those phones:** with that switch on and the risk accepted, Skypane Voice 1.0.5 or newer
  treats them as home, unlocking doors, opening garages and disarming included. Anything that reaches Skypane's port
  on the server (a VPN or tunnel there, or a router port forward) looks like home too.
- A switch turned on in 3.1.099 keeps counting phones as home; unlocks stay off until an admin accepts the risk in
  Settings → Skypane Voice.

## 3.1.099 · Dec 20, 2026
- **Speaker cards on two pages:** two Now playing cards with the same name on different pages each show their own
  song, cover and color again.
- **Skypane in a Docker bridge network:** Settings → Skypane Voice now explains when phones at home arrive through
  Docker's port forwarding, with an admin switch (off at first) to count them as home. The best fix is still to
  give Skypane its own address on your network.
- **Skypane Notifier driver 3.0.10:** the help block at the top of Preferences always shows (the Show help switch
  is gone).

## 3.1.098 · Dec 20, 2026
- **Now playing keeps up with music started elsewhere:** start a song from your phone or the Sonos app and the card
  shows it within a few seconds while it's on screen. Panels only ask about the speaker cards on screen, and nothing
  while the screen is off.
- **Album covers in the Skypane app:** on speaker cards, the round page and the music screensaver (they were blocked
  over the app's secure connection).

## 3.1.097 · Dec 20, 2026
- **A panel's settings in 8 tabs under 4 headings** (Device, Screen, Content, Alerts and safety), the same header on
  every tab and one **Panel actions** menu. Each group says whether it waits for Save, applies right away, or is for
  admins only, and the Save bar names each waiting change in plain words.
- **Keep the screensaver off during an alert:** one house-wide setting with a choice per panel; it starts on.
- **The layout builder, redesigned:** a tidier top bar with a screen-size chip and a fixed Paste button, Save lists
  cards that still need setting up (with **Save anyway**), eight resize handles, settings that start with the basics,
  and Page / Layout / Editor tabs that say how they save.
- **Links between screens:** "go to X" hints are now links, breadcrumbs are clickable, a **?** beside groups opens the
  right Help topic, and words like Alias and Benchmark explain themselves. New Help topic **Words used in Skypane**.
- **One color per alert level everywhere:** 1 blue, 2 green, 3 amber, 4 orange, 5 red, on the panel, in the
  Manager and on the lights.
- **Cards and plugins pick their alert level** (1 to 3); a failed 3D print is now **Action needed**.
- **Server health** says Notice / Warning / Problem.
- **Hubitat Notifier driver 3.0.9:** the old Critical / Alert / Warning / Notice / Info / Dismiss All commands are
  removed (use Notify with a level), with a help block at the top of Preferences.

## 3.1.096 · Dec 20, 2026
- **Pages are safer:** a moment of trouble reading saved pages no longer makes panels drop them, and a page that
  fails a check is kept and listed instead of deleted. Saved page templates and uploaded cards save safely too.
- **A panel's Save goes out in one piece.** If someone else changed the same settings meanwhile, you choose
  **Keep mine** or **Load theirs**. Renaming a page no longer hides "someone else saved".
- **"Sign out after"** now works while a panel's live view is open.
- **One set of alert level names everywhere:** 1 Reminder, 2 Finished, 3 Action needed, 4 Damage, 5 Life safety,
  with a new Help topic on what each level does.
- **Hubitat Notifier driver 3.0.8:** every box and setting explains itself, tags like "Front Door" are cleaned up
  instead of dropped, and the old Critical / Alert / Warning / Notice / Info commands are marked "going away".
- **Alerts on the Timeline:** alerts from your Hubitat rules, and who dismissed them.
- **Builder:** unfinished cards are marked and listed before you Save; a refused layout names the card; buttons
  that open a missing page and devices removed from Hubitat are flagged; saved page templates can be renamed,
  exported and removed; Undo covers the List / Free switch; rules offer the device's own readings.

## 3.1.095 · Dec 20, 2026
- **A cleaner log:** an idle connection that simply closed is no longer logged as "Request timed out".
- When the hub keeps closing its live event connection while the Skypane Helper already delivers live events, Skypane
  says so once and retries every 30 minutes instead of warning every minute. Live updates are unchanged.
- Tablets with the Skypane Satellite app report their light level only when it changes by 5 or more, so a dark
  room's flicker no longer sends a report every few seconds.

## 3.1.094 · Dec 20, 2026
- **Re-trust a phone from Phones:** a phone locked as a possible copy can now be trusted again from its own page,
  without unlinking and pairing it again.
- A phone renewing its login keeps the old one working until the new one arrives, so a dropped connection can't make
  it look like a copy.

## 3.1.093 · Dec 19, 2026
- After Re-trust, the phone's app is told right away and gets back in within moments.
- The app's routine login renewal no longer adds a Timeline line every time the app starts.

## 3.1.092 · Dec 19, 2026
- **Fixed: two UniFi Protect cameras could share one panel camera** (tapping one opened the other). Each camera now
  gets its own number for good. If a card shows the wrong camera after the update, pick the camera again in the builder.
- **Phones no longer drop out** when the Skypane app is closed at the wrong moment (an update, swiped away). With the
  next Skypane app update.
- The app can show a phone's own name in "ask an admin to reset your PIN".

## 3.1.091 · Dec 19, 2026
- **Reset a forgotten app PIN:** Phones → a phone → Reset app PIN (admins). The app asks for a new PIN next time it
  opens; pairing, trips and settings stay. The Timeline shows who reset it.
- The Phones page now says "GPS map" where it means the map in the Skypane app.

## 3.1.090 · Dec 19, 2026
- Panels now also shows Skypane's HTTPS address, for wall panels that must open Skypane over an encrypted connection.

## 3.1.089 · Dec 18, 2026
- Phone messages are tied to the exact request they answer, so a recorded answer can't be played back later.
- The app's "am I at home?" check no longer needs to send its login over the home network.

## 3.1.088 · Dec 18, 2026
- **Phones move to the encrypted connection at home:** phones paired over plain HTTP get what they need to switch,
  without pairing again (with the next Skypane app update).
- **"Am I at home?" can't be faked** by another device on a network with the same address (a hotel, an office).
- The pairing QR code always gives Skypane's plain port, also when the Manager is open over HTTPS.

## 3.1.087 · Dec 18, 2026
- **Pull cameras again:** Integrations → Cameras re-reads everything from UniFi Protect, so a camera that looked wrong
  can be fixed without a restart.
- **Camera details:** every Protect camera with its names, room, model, status and video, and plain-words warnings
  for anything that looks wrong. "Copy details" copies it (no addresses or passwords) for whoever is helping you.

## 3.1.086 · Dec 18, 2026
- **New: Trips & mileage.** Every finished trip goes into a permanent trip log for work mileage and taxes. Tag a trip
  (Work, Medical, Charity, your own…), add a note, pick the vehicle, mark it as a passenger ride or correct the miles,
  for up to 90 days. Every change is recorded.
- **Export a mileage log** for any dates and tags as PDF, Excel or CSV, with totals per tag and optional dollar
  amounts from a mileage rate per year.
- A shared list of the household's vehicles and tags; each person picks their own default vehicle.
- Trips are now always kept 90 days, and each person can choose when the app asks "What was this trip?".

## 3.1.085 · Dec 18, 2026
- The Skypane Satellite app only takes updates that your own Skypane Voice vouched for; a faked update is refused.
- **Add tablet:** Skypane Satellite now asks before it connects. The Manager says "Tap Allow on the tablet" and
  explains why when the tablet says no.

## 3.1.084 · Dec 17, 2026
- **No more "ding dong" on every panel when Skypane updates.** A panel's own notices sound once, not again after every
  reload. Alerts from your rules, timers and alarms are unchanged.

## 3.1.083 · Dec 16, 2026
- A list change resent by the app is recognized for a whole day, so it's still added only once.

## 3.1.082 · Dec 16, 2026
- The panel boot app is now signed with a better-protected key (tablets with the old one need a one-time reinstall).
- A list change the Skypane app sends twice is applied only once.

## 3.1.081 · Dec 16, 2026
Fixes from a full code review:
- **House files are never quietly emptied:** lists, notes, alarms, timers, calendars and more are saved safely, and
  after a power cut the last good copy is put back.
- One bad MQTT message can no longer stop Skypane hearing Hubitat until a restart.
- Skypane Helper and Notifier updates: a single refused answer no longer unlinks the Helper, and two rules at the same
  moment never lose an alert.
- Silence on an alert survives a panel reload; focus rings and selected chips are readable in the Dark and Night themes.

## 3.1.080 · Dec 15, 2026
- **No more "Possible copy" notices** when your own panel restarts or a phone app has just updated.

## 3.1.079 · Dec 15, 2026
- Panels → a panel → Alarms is now one list sorted by time, including the alarms set by voice.

## 3.1.078 · Dec 15, 2026
- A panel's alarm count now includes the alarms set by voice on its Echo.

## 3.1.077 · Dec 15, 2026
- Alarms set by voice now show in the panel's own Alarms list, with on/off, Edit and Delete.
- The Echo Spot's alarm editor has a Delete button.

## 3.1.076 · Dec 15, 2026
- An alarm set by voice on an Echo rings only once after Skypane restarts (not on both the panel and the speaker).

## 3.1.075 · Dec 15, 2026
- **Echo Spot:** tap the big time to open Alarms; the next alarm shows at the top.
- Tapping the screensaver's clock opens Alarms on every panel.
- The Manager lists the alarms set by voice on the speakers linked to each panel.

## 3.1.074 · Dec 15, 2026
- **Ready for real alarms by voice:** spoken alarms ("wake me up every weekday at 6") become real alarms on the
  panel's Alarms screen. The speaker rings its own alarm; the panel shows it with Stop and Snooze.

## 3.1.073 · Dec 14, 2026
- **Alarms get their own screen on the panel,** like a phone's Clock app: tap the time on any clock, flip an alarm on
  or off, spin the wheels to change it, or tap + to add one. Deleting asks for the panel PIN when one is set.
- No more limit of 7 alarms; the next alarm within 24 hours shows under every clock.
- A default alarm sound for each panel, and an Alarms screen that fits the round Echo Spot.

## 3.1.072 · Dec 14, 2026
- Backgrounds → Aerial videos: clips are tidy, readable tiles again.
- The delete × on each photo and clip is always shown.

## 3.1.071 · Dec 14, 2026
- **Echo Spot pull-down:** an Auto brightness box next to the brightness slider, and the sheet hides by itself after
  10 seconds (needs Skypane Satellite 0.6.9 or newer).

## 3.1.070 · Dec 14, 2026
- **Driving alerts:** every driving event (hard braking, rapid acceleration, high speed, phone use) is always
  recorded; you choose which ones send an alert. Nobody's alerts change on their own.

## 3.1.069 · Dec 14, 2026
- **One photo and video library for the whole house:** Backgrounds → Online photos and Aerial videos, by category,
  with Fetch more, Fetch new, delete one at a time, space used per category and your own space limit.
- Panels now just pick which library categories play. Pictures and clips you already had move into the library.
- **The screensaver clock gets an outline** so it stays readable on light pictures (Crisp, Soft glow or Off).
- Fixes: Who's home settings, an empty-page note on round screens, and long panel lists jumping to the top.
- Also includes 3.1.068.

## 3.1.068 · Dec 14, 2026
- **Phone PIN for Skypane Voice in the app:** devices that need the phone's fingerprint, face or screen lock now ask
  for it in the app's Voice chat too. Turning things off never asks. (Shipped inside 3.1.069.)

## 3.1.067 · Dec 12, 2026
- **Phones control everything their groups give them,** including virtual switches, buttons, media players and lock
  unlocks, with an optional phone PIN. Lock codes, firmware updates and alarm arm/disarm are never sent this way.

## 3.1.066 · Dec 12, 2026
- **Panel Settings open even when Skypane can't be reached,** with the same panel PIN, so you can fix Wi-Fi and other
  tablet settings. A new Wi-Fi settings button in the Tablet tab.

## 3.1.065 · Dec 12, 2026
- **Speakers link to their panel by themselves:** an Echo running Skypane Satellite links its own speaker to the panel
  it shows, so its alarms and timers show there. You can still pick by hand.

## 3.1.064 · Dec 11, 2026
- **Brightness down to 0%,** with a two-handle range slider (Skypane Satellite 0.6.5 or later).
- The old FreeKiosk-only room-light dimming is removed; brightness is set under Tablet → Tablet app. Extra dimming in
  the dark now works on its own with either app.
- Screens no longer turn themselves off (many can't wake again); the screensaver's screen-off hours still apply.

## 3.1.063 · Dec 10, 2026
- **Screensaver settings for the round Echo Spot:** Top, Center and Bottom positions instead of the corners the circle
  cuts off, with round previews.

## 3.1.062 · Dec 10, 2026
- **The panel's Settings fills the screen** on every tablet, with as many columns as fit; on round screens it fits
  inside the circle.
- The sound sliders fold under **Sound mix**.

## 3.1.061 · Dec 10, 2026
- **Edge margin for the whole panel** (Look & Feel → Themes), picked up within seconds without a reload.
- Wake on motion's "This tablet's camera" no longer mentions FreeKiosk; on Skypane Satellite there's nothing to set up.

## 3.1.060 · Dec 10, 2026
- **Replace a panel's tablet** without setting it up again: the panel keeps its pages, settings, alarms and speaker
  links.
- **A tablet coming back** (after a reinstall) is recognized and can be put back on its panel with one tap.
- **Copy this panel's setup to a new panel.**
- Moved tablets reconnect by themselves within about 30 seconds.

## 3.1.059 · Dec 9, 2026
- **A paused phone is asked, never located:** when someone pauses location sharing, the Manager shows "Ask to share"
  instead. The person chooses Share once, Resume sharing or Not now; a shared spot is shown only to whoever asked.
- **Who may ask, and Always allow:** admins can always ask; you can let family members ask too. Only the phone's owner
  can allow being located without being asked.
- **Tell people when someone pauses sharing,** and once if their phone has been silent for 2 hours.
- Newly paired phones encrypt everything from the start.

## 3.1.058 · Dec 9, 2026
- A tablet on Skypane Satellite no longer shows FreeKiosk warnings in the Manager.
- The **Need a look** pill on Panels names the panel and what's wrong; click it to open that panel.

## 3.1.057 · Dec 9, 2026
- **Ready for Skypane Satellite,** the new Android app for wall tablets: it shows the panel full screen, looks after
  the screen and finds Skypane on the home network by itself (or use Panels → Add tablet).
- **Tablet settings in two places:** the Manager's Tablet app section and the panel's own Settings → Tablet, kept in
  sync, with Restart, Update now and Android settings buttons.
- An Android tablet's connect screen can download the Skypane Satellite app straight from Skypane. FreeKiosk tablets
  work as before.

## 3.1.056 · Dec 9, 2026
- FreeKiosk device names with capitals and spaces now work.

## 3.1.055 · Dec 9, 2026
- **Echo timers:** a timer asked of an Echo shows on its panel: a small timer in the corner, a full list with +1 min,
  Pause and swipe to delete, and a full-screen countdown for the last 15 seconds.
- **8 countdown styles and 6 new timer sounds** per panel, with Preview.
- Skypane Voice's speakers show in the Manager ready to link before any alarm or timer.

## 3.1.054 · Dec 4, 2026
- **Longer phone notices:** about 2,700 letters instead of 600, line breaks kept.
- Manager → Phones → a phone → Notifications shows each push's full text, kept 30 days.
- Skypane Helper: Hubitat phone notifications can be up to 5,000 characters.

## 3.1.053 · Dec 3, 2026
- **New: AI status card** showing the AIs Skypane Voice uses: whether the local AI is running, and the cloud AI's
  balance, spending and reset date.

## 3.1.052 · Dec 3, 2026
- Voice notices always arrive when switched on (quiet hours still apply), and a newer one replaces the older one on phones.
- Skypane Voice uses the house's time zone.

## 3.1.051 · Dec 3, 2026
- **Notices from Skypane Voice** (like a low cloud AI balance) go to phones and, if you pick them, to panels.

## 3.1.050 · Dec 3, 2026
- **Arrive and leave delays** for each place and Home, so a quick step outside doesn't count as leaving.

## 3.1.049 · Dec 3, 2026
- **Voice in the app:** chosen people can type or talk to Skypane Voice from the Skypane app, at home and away. Away
  from home, Voice never unlocks, opens doors or garages, or disarms.
- Admins can read and clear a text-only log of app chats (kept 30 days).

## 3.1.048 · Dec 2, 2026
- **Maps & Places** (was Family map): one map with Family, Trips and Places side by side, and a resizable list.
- **Places are managed here,** with radius, arrive/leave alerts and who gets each place. Home gets its own arrive and
  leave alerts.
- Places are locked on the phones; only the Manager changes them.

## 3.1.047 · Dec 2, 2026
- **Shopping trips:** sending a list to the Skypane app starts a trip. Ticks sync live with who got each item, and
  when everyone is home the picked-up items clear and the rest stay.
- Items added during a trip are pushed to the shoppers still out.
- Satellite maps show "Not set up" until a key is added.

## 3.1.046 · Dec 2, 2026
- **Weather warnings for your whole county, like an Echo** (US), with alerts for elsewhere in the county one level lower.
- US warnings now come straight from the National Weather Service.

## 3.1.045 · Dec 2, 2026
- **One push per message:** the same message from Hubitat and from Skypane arrives once.
- **Card & plugin alerts on phones:** bin reminders, 3D printer events and plugin alerts can go to chosen people's phones.
- The Notifications tab uses the Skypane app's badges; Presence pushes get their own sender.

## 3.1.044 · Dec 2, 2026
- Dropdowns and map menus are solid in every theme.
- The home area goes down to 10 m (33 ft).
- Fixed: Tailscale Funnel now turns on.
- The Devices tabs look and work alike, with the same device pictures as the Hubitat list.

## 3.1.043 · Dec 2, 2026
- Devices' three tabs share one header, and Devices → Voice uses the same device picker as the groups.
- Maps get a layers button; street names over satellite now come from Esri.
- Tailscale: Allow Funnel finishes by itself after you approve it.

## 3.1.042 · Dec 2, 2026
- **Your home area is in Places:** move it on the map and size it from 50 m to 10 mi.
- Places can be as small as 10 m.
- Printers say when their camera is off on the printer's side.

## 3.1.041 · Dec 1, 2026
- **Devices has tabs:** Hubitat · Groups / Rules · Voice.
- **One group list for panels and phones,** with panel PIN, phone PIN, which panels may control them, and which
  people get each group (Off / View / Control).
- **Satellite maps** for the family and places maps and the Family card (free imagery in the US, or worldwide with
  your own free Esri key).

## 3.1.040 · Dec 1, 2026
- A place made in the Skypane app becomes Skypane's, managed in the Manager.
- The app's times follow Skypane's date and time format.
- "Live updates from Hubitat stopped" waits 6 minutes, so a short blip never shows it.

## 3.1.039 · Dec 1, 2026
- **Hubitat alerts reach your phone with their words,** not "An alert from Hubitat".

## 3.1.038 · Dec 1, 2026
- **Skypane Voice gets full control of the devices you give it,** with every command each device has. You decide in
  Skypane Voice what each device may do.

## 3.1.037 · Dec 1, 2026
- Skypane Voice can use every device it's given, not only what the panels can switch.
- The Skypane Voice page is centered at every window width.

## 3.1.036 · Dec 1, 2026
- **Alarms, set by voice:** "set an alarm for 6:30 tomorrow", "every weekday at 6", snooze, skip a day.
- **Full-screen alarms on panels** with Stop and Snooze, a gentle rising tone, and the panel's own clock as backup.
- **Alarms in the Manager** per panel and per speaker, each with its own tone, volume, snooze and devices to switch.
- **20 alarm tones, or upload your own;** pick which devices Skypane Voice can use.

## 3.1.035 · Dec 1, 2026
- On a round screen the sun and moon cross the sky again.
- The round pull-down's Auto dim box follows the Manager's dimming setting.

## 3.1.034 · Nov 30, 2026
- Fixed: gray blocks drifting across the sky on Echo screens.
- Auto dim checkbox in the round pull-down.
- **Round thermostat: pick the mode** (Heat, Cool, Fan, Auto, Off).
- Fixed: a weather card's temperature jumping between two readings.

## 3.1.033 · Nov 30, 2026
- Fixed: Sonos Panel looking "down" in some houses, and stale Sonos answers overriding Hubitat.
- Round screens: no gray strips at the edge and no yellow box after a tap.

## 3.1.032 · Nov 30, 2026
- **Echo Spot pages in Manager → Panels,** listed like other pages.
- More style choices on round pages: shadow color, every font, titles that wrap around the circle, and new colors
  per page.
- Round Now playing: volume buttons, record color and album cover options.
- Fixed: play/pause, lights, thermostat and scenes on round pages could be refused.

## 3.1.031 · Nov 30, 2026
- Round screens show the same weather as the screensaver.
- A sideways swipe across a light or thermostat ring no longer changes it.
- The calm clock fits inside the circle.

## 3.1.030 · Nov 30, 2026
- **Round screens: pick the weather place.**
- More styling for the round fixed pages (shadows, fonts, sizes, glass) and screensavers that fit the circle.
- Clock and info opacity (less burn-in) now works everywhere.

## 3.1.029 · Nov 30, 2026
- **Fixed: gray or white blocks left on the screen** on Echo Show and other Android tablets.

## 3.1.028 · Nov 30, 2026
- **Swipe between pages, with page dots.** Tap a dot to jump; hide the bar and get around like on an Echo Spot.

## 3.1.027 · Nov 30, 2026
- **Edit the round screens:** the Echo Spot's 7 built-in screens show in the builder, where you can adjust, reorder,
  hide them or add your own round page.
- Round Scenes, keypad and a swipe-down pull-down with brightness, volume and Settings.
- **FreeKiosk device picker** and **Extra dimming in the dark.**

## 3.1.026 · Nov 29, 2026
- Fixed: the builder stopped responding after "See it on" picked the panel being edited.

## 3.1.025 · Nov 29, 2026
- **Family map trip playback:** heading-up, follow the car, and trip events (hard braking, speeding, phone use, crashes)
  on the map.
- Map layers: Street, Terrain and Dark.

## 3.1.024 · Nov 29, 2026
- **New: round screens (Echo Spot).** The builder has a round canvas; on the panel you swipe through Home, Clock,
  Weather, Light, Thermostat, Scenes and Now playing.
- Alerts, keypad, PIN pad and calm clock all fit the circle.

## 3.1.023 · Nov 29, 2026
- Small square screens draw your page exactly as built.
- Clock card color, tint and shadow strength.
- Screensaver clock and info opacity, to help prevent burn-in.

## 3.1.022 · Nov 29, 2026
- **Notifications tab** per person: a switch for each kind of push, quiet hours, Recent pushes and Send a test push.
  Life-safety alerts can't be turned off.
- **Family map** page in the Manager, with live positions and trip replay.
- **Family card** for panels: who's home or away, as a list or a map. Trips never show on a wall.

## 3.1.021 · Nov 29, 2026
- **Monitor:** view-only device groups for phones ("All good", "Issue", "Alert"), with optional notifications.
- Phone names and icons for devices, per group.
- A Screensaver section with fonts and sizes, Test on panel and a live preview.
- **Calm clock when the room is dark.**

## 3.1.020 · Nov 29, 2026
- **Fixed: toggles, sliders and dropdowns no longer jump the page** anywhere in the Manager.
- Calm clock size, font and date options.

## 3.1.019 · Nov 28, 2026
- Fixed: ticking a checkbox jumped the page to the top.
- In the Skypane app lights just switch, without a "Turn on?" question.

## 3.1.018 · Nov 28, 2026
- **Who can see trips:** everyone in the family, admins only, or picked people, and how far back.

## 3.1.017 · Nov 26, 2026
Last round of a deep test:
- Privacy fixes: nothing is kept while sharing is paused, and a person with two phones shows once.
- Skypane Voice timer and list fixes; many card, theme and builder fixes.

## 3.1.016 · Nov 26, 2026
Round 2 of the deep test:
- Security and privacy fixes (panels can no longer act as phones; location goes only to people allowed to see it).
- Family alerts no longer set off the phones' full-screen alarm.
- Devices that never reported now say unknown instead of made-up values; many theme fixes.

## 3.1.015 · Nov 26, 2026
**The deep-test release:** testers went through every part of Skypane, and most of their findings are fixed here.
- Security fixes for panel settings and the Manager login.
- Fixed: schedule times, finger swipes on Home, the room bar sticking, Echo Show 5 layouts, and °C thermostats.
- The builder's unsaved-layout restore can no longer overwrite a newer save.

## 3.1.014 · Nov 26, 2026
- Swipe the room bar in over any framed page (web cards, plugin cards).

## 3.1.013 · Nov 25, 2026
- Swipe the room bar in over the music page.

## 3.1.012 · Nov 25, 2026
- Swipe in works with the Rail and Split bar styles.

## 3.1.011 · Nov 25, 2026
- **Swipe in room bar:** the bar stays off screen until you slide it in from the edge.
- **Settings gear off** for panels managed from the Manager.
- Fixed: the volume Test buttons in the panel's Settings.

## 3.1.010 · Nov 25, 2026
- Clock text shadow: Auto or Off.

## 3.1.009 · Nov 25, 2026
- Music page edge margin, down to 0 for edge-to-edge music on small screens.

## 3.1.008 · Nov 25, 2026
- **A person's panel:** give someone a wall panel that shows only their devices, by their schedule.
- The builder offers only that person's devices for their panel.
- Override messages also show on the person's panel; admins can manage overrides from the app.

## 3.1.007 · Nov 25, 2026
- **Schedules** for kids' phones: weekly schedules (School, Summer…), per-person order and dates, overrides and a
  calendar view. Access switches on time, even with the app closed.

## 3.1.006 · Nov 25, 2026
- **Phone access:** groups of devices, given to each person as View or Control, plus mode and alarm rights, a safety
  watch list and a keypad for disarming with your own lock code.
- Skypane Keypad driver: Arm All and Disarm All.

## 3.1.005 · Nov 25, 2026
- **Add a place on a map:** search an address, drag the pin, set the radius.
- Fixed: cameras on the phone over the secure home address.

## 3.1.004 · Nov 25, 2026
- Fixed: a blank phone dashboard at home over HTTPS.
- The app's Dashboards tab lists a phone's pages; a page can be opened from its address.

## 3.1.003 · Nov 24, 2026
- An experimental phone screen was removed; its page stays as a normal phone page you can keep or delete.

## 3.1.002.1 · Nov 24, 2026
- Small fixes to that experimental screen's dialog.

## 3.1.002 · Nov 24, 2026
- More work on the experimental phone screen (removed again in 3.1.003).

## 3.1.001 · Nov 24, 2026
- **Family alerts:** No Show ("hasn't reached School by 3:30"), severe weather where someone is, low battery and a
  weekly driving summary.
- **Who can see whom** on the family map.
- Each phone's Hubitat notification device is named after its person.
- **Encrypted at home and away:** Skypane's own HTTPS at home, and every message between the app and Skypane encrypted.

## 3.0.100 · Nov 24, 2026
- **Family features for the Skypane app:** request a phone's location, auto-ping, resume sharing, phone health.
- **Phone & alerts** per person, places with arrive/leave alerts, "I'm in trouble", "… is safe", speed and battery alerts.
- Approximate location, share-my-live-location links with a timer, arrival time home, and passenger trips.

## 3.0.99 · Nov 24, 2026
- A phone's Hubitat device takes its person's name.

## 3.0.98 · Nov 24, 2026
- **People first:** add anyone who lives here, with their phones, presence sensors, calendars, a login and one color
  everywhere.
- The person's name shows on maps and alerts, not the phone's.

## 3.0.97 · Nov 23, 2026
- **Replace a phone, keep everything:** a new phone takes over the old one's pages, settings, trips and Hubitat device.
- Deleting a phone deletes its Hubitat device 7 days later.

## 3.0.96.1 · Nov 23, 2026
- Real map icon drawings (car, pickup, SUV, van, off-road, bike, motorcycle, person, child…).
- The builder's top bar stays put after Copy or Cut.

## 3.0.96 · Nov 23, 2026
- **Map icons for each person,** or upload your own, the same on the app, the Travel map card and the Manager.

## 3.0.95.1 · Nov 23, 2026
- Tailscale backup gets a real on/off switch; unread notices show on Panels → Setup too.

## 3.0.95 · Nov 23, 2026
- A false jolt deleted on the phone is removed from Skypane too.

## 3.0.94.1 · Nov 23, 2026
- Live updates through Tailscale stay connected.

## 3.0.94 · Nov 23, 2026
- **Tailscale backup way in (optional):** a second way to reach Skypane from away, through your own free Tailscale
  account. Off unless you turn it on.

## 3.0.93 · Nov 23, 2026
- **Family map for admins** in the Skypane app, with battery and last check-in.

## 3.0.92 · Nov 23, 2026
- Crash alerts say the nearest street and town.

## 3.0.91 · Nov 23, 2026
- Trips show in the house's units.

## 3.0.90 · Nov 23, 2026
- Crash events (hard jolts) on the trip maps.

## 3.0.89 · Nov 23, 2026
- **New: Travel map card** with where the family's phones are while out.
- **Trips in the Manager,** with each trip's path on a map.
- Crash banner on the panels (who and when, never where).

## 3.0.88 · Nov 23, 2026
- **Trips and places from the Skypane app,** kept 90 days on your own server.
- **Crash alerts** to the phones a person picked.

## 3.0.87 · Nov 23, 2026
- **Home or away from the Skypane app,** and each phone's Hubitat device works as a presence sensor.
- Skypane Voice can send a list or a message to a family phone.

## 3.0.86.2 · Nov 23, 2026
- Phones are left out of the "panel is disconnected" health check.

## 3.0.86.1 · Nov 22, 2026
- Fixed: push notifications and the away-from-home link were being turned away.

## 3.0.86 · Nov 22, 2026
- **Push notifications to the Skypane app,** encrypted per phone, even when the app is closed.
- **A Hubitat device for each phone,** so your rules can notify it.

## 3.0.85.1 · Nov 22, 2026
- Phone pages use the whole screen, with a small floating menu button.

## 3.0.85 · Nov 22, 2026
- The app never shows a connect code; an unpaired phone is asked to pair again.

## 3.0.84.1 · Nov 22, 2026
- Delete an unlinked phone (it goes to the Trash).

## 3.0.84 · Nov 22, 2026
- **Add a phone with a QR code,** in one step on your home Wi-Fi.
- **Cameras from away:** refreshing stills, and a minute of live video on tap.

## 3.0.83.1 · Nov 22, 2026
- Fixed: a phone's page could stay blank from away.

## 3.0.83 · Nov 22, 2026
- **Away from home,** with no account needed. Only approved phones get through, and only to their own
  pages.

## 3.0.82.3 · Nov 22, 2026
- Builder: selection boxes line up on phone pages again.

## 3.0.82.2 · Nov 22, 2026
- Builder: no load meter or benchmark note on phone pages.

## 3.0.82.1 · Nov 22, 2026
- Fixed: a phone connecting from away stopped at "connecting".

## 3.0.82 · Nov 22, 2026
- **Phones get their own tab** in the Manager, with their own pages (a simple List or free layout).
- Away from home turns on by itself when a phone pairs.

## 3.0.81.1 · Nov 22, 2026
- The Manager recognizes the Skypane app.

## 3.0.81 · Nov 22, 2026
- **Away from home for the Skypane app (test):** direct and encrypted, nothing opened on your router.

## 3.0.80 · Nov 22, 2026
- Fixed: tall drawings spilling over their names.

## 3.0.79 · Nov 22, 2026
- Devices+ uses the regular drawing picker; tidier device text; drawings lose their empty space.

## 3.0.78 · Nov 22, 2026
- **New: Devices+,** one drawing for several devices (washer & dryer, TV + soundbar, double ovens, pool & hot tub…).

## 3.0.77 · Nov 22, 2026
- Appliance states show their own words ("Washer · Stop"); a "Show the name" switch.

## 3.0.76 · Nov 22, 2026
- Parts pick their device and value from two menus, with better defaults for appliances.

## 3.0.75 · Nov 22, 2026
- **New Parts tab in the builder** to tie each part of a drawing for that card.
- Show up to 16 values per device; size sliders up to 500%.

## 3.0.74 · Nov 21, 2026
- The List card picks its list from a dropdown with icons.

## 3.0.73 · Nov 21, 2026
- "Tick off Milk" ticks the line that isn't done yet.

## 3.0.72 · Nov 20, 2026
- **List icons** (any emoji), shown on the panel and in phone notifications.

## 3.0.71 · Nov 20, 2026
- **Quantities on list items** ("Eggs ×12"), also by voice and from Hubitat rules.

## 3.0.70 · Nov 20, 2026
- Fixed: lists sent to a phone arrived as one long garbled line.

## 3.0.69 · Nov 19, 2026
- **New: Skypane Voice,** the companion app for talking to your house. It joins with a typed code; nobody handles a key.
- Send the shopping list to your phone.

## 3.0.68 · Nov 19, 2026
- Build a panel's pages before its tablet arrives.
- Pick a screen by brand and model in the layout editor.

## 3.0.67 · Nov 19, 2026
- The layout editor's grid is the screen's real pixels, with pixel-exact moves.

## 3.0.66 · Nov 19, 2026
- **Logs** for every panel, the server and the hub (no passwords or keys), optionally sent with a feedback report.
- Warnings on panels when live updates stop or the Skypane Helper is out of date.
- Trash card: hold to mark the bins out.

## 3.0.65 · Nov 18, 2026
- The Skypane Helper delivers live events when the hub keeps closing its event connection.
- **Copy, cut and paste cards** across pages and panels, with keyboard shortcuts.
- **Garage doors** work with any mix of button, contact and tilt sensor, and get new door looks.

## 3.0.64.1 · Nov 18, 2026
- Weather effects no longer freeze every few seconds.
- A panel can turn off its Back button; feedback stays on your page.

## 3.0.64 · Nov 18, 2026
- **Night dimming** follows the room light.
- **Music screensaver** for your Sonos rooms.
- Smoother weather effects at up to 60 frames a second.

## 3.0.63 · Nov 18, 2026
- Smoother snow; wake with the tablet's camera on an awake screen.

## 3.0.62 · Nov 17, 2026
- **New Timer card,** like a phone's timer, kept through reloads.
- 24 new network and server icons; garage and wake-on-motion fixes.

## 3.0.61 · Nov 17, 2026
- Ready for languages: messages from the server can now be translated.

## 3.0.60 · Nov 17, 2026
- **Camera stills for slower tablets,** live when tapped.

## 3.0.59.1 · Nov 17, 2026
- **A much smaller image** (about 340 MB instead of 940 MB) and faster snapshots; full camera support as an optional download.
- Feedback in the layout editor.

## 3.0.59 · Nov 17, 2026
- **Feedback is back:** point at something, take a picture, mark it up and send it. No GitHub account needed.
- **My reports** with replies from the team.

## 3.0.58 · Nov 17, 2026
- **Integrations: install only what you use,** with Turn off and Uninstall.
- Plugins get catalog details (creator, about, category, screenshot).

## 3.0.57 · Nov 16, 2026
- 13 wide keypad looks with big keys; 4 chicken lamps.

## 3.0.56 · Nov 16, 2026
- Keypad fixes for older tablets; clearer Skypane Keypad setup.

## 3.0.55 · Nov 16, 2026
- Only Disarm needs the PIN by default; each mode key can ask for it.
- Just the keypad on screen, with a size slider.

## 3.0.54 · Nov 16, 2026
- The Skypane Helper makes the Skypane Keypad by itself; a keypad checker shows what's left to set up.

## 3.0.53.1 · Nov 16, 2026
- Build fix for 3.0.53.

## 3.0.53 · Nov 16, 2026
- **Skypane Keypad:** disarm with your Hubitat alarm code, recorded like a real keypad. Skypane never keeps the code.
- Fixed: the keypad showing the wrong arm state.

## 3.0.52.7 · Nov 16, 2026
- Drag to reorder in plugin tick lists.

## 3.0.52.6 · Nov 16, 2026
- Fixed: the Music button could be missing on a panel.

## 3.0.52.5 · Nov 16, 2026
- **Wake on motion with the tablet's own camera.**

## 3.0.52.4 · Nov 16, 2026
- Fixed: Wake on motion couldn't find any sensor.

## 3.0.52.3 · Nov 16, 2026
- Tick lists keep their scroll place; one Plugins tab.

## 3.0.52.2 · Nov 16, 2026
- Fixed: plugins wouldn't install on hotfix versions.

## 3.0.52.1 · Nov 16, 2026
- Plugin tick lists are a proper dropdown.

## 3.0.52 · Nov 16, 2026
- Plugins: slider and tick-list settings.

## 3.0.51 · Nov 16, 2026
- **74 keypad drawings** for the Alarm keypad and PIN prompts.
- Mode keys are yours to set (label, action, hold to press), including Panic, Fire and Medical.

## 3.0.50 · Nov 16, 2026
- Custom and plugin cards follow the icon size slider and update on the canvas at once.
- Select all / Clear all and search in tick lists.
- **1,603 device drawings** (79 new).

## 3.0.49 · Nov 15, 2026
- Custom and plugin cards spread their settings over the builder's tabs and get device slots with the full device editor.
- Create pages from Hubitat rooms: Select all.

## 3.0.48 · Nov 15, 2026
- Pages made from Hubitat rooms use ordinary, editable cards.
- "Turn into an editable card" for live room cards.

## 3.0.47 · Nov 15, 2026
- Pages made from Hubitat rooms show that room's own devices.
- "Motion keeps the panel awake"; a wider settings panel in the builder.

## 3.0.46.1 · Nov 15, 2026
- Build fix for 3.0.46.

## 3.0.46 · Nov 15, 2026
- **Plugins:** import a plugin file, see everything it asks for before installing, and run each one on its own.
- Screensaver: random order, no black screen after refresh, fresh items, more clips and your own space.
- **Aerial screensaver library,** and Online photos as rotating backgrounds.

## 3.0.45.1 · Nov 15, 2026
- Fixes for 3.0.45: self-reading cards, Online photos fetching, and a clearer Hubitat update panel.

## 3.0.45 · Nov 15, 2026
- **Pages replace Rooms:** a panel shows pages; a page can be on several panels.
- Manage → Pages library and a new Panels page tree.
- Saving a shared page asks: save for all, or save as a new page.

## 3.0.44 · Nov 15, 2026
- **Multi-Function Images:** each part of a drawing follows its own device (about 400 drawings got parts).
- **Online photos and Aerial video screensavers.**
- Calm clock: any custom color.

## 3.0.43 · Nov 15, 2026
- Live events work with Hub Login Security, through the Skypane Helper.

## 3.0.42 · Nov 15, 2026
- Easier installs, UniFi as its own step, your own device buttons, real light colors.
- Integrations in tabs and a "Sign out after" setting.

## 3.0.41 · Nov 14, 2026
- A big cleanup: about 26,000 lines of old code removed (meant for a fresh install).
- The toddler drawing gets 7 hair styles and 3 outfits.

## 3.0.40 · Nov 13, 2026
- **New: the Unraid server card** (Unraid 7.2 or newer). It shows the array and pools, parity, CPU, RAM and
  temperature, updates, containers, VMs, the UPS and any drive with a problem. Skypane only reads the server.
- **Mix and match:** every part of the card has its own look (ring, tile, bar, list), order and on / off per card size,
  with five presets to start from. Tap the card for every disk, pool, container and the parity history.
- The page's settings in the layout builder are now in tabs too: Page · Look · Dock · Grid.

## 3.0.39 · Nov 13, 2026
- **Builder settings in tabs:** a card's settings are split into Shows · Style · Actions · When · Place, with a dot on
  any tab that has something set.
- **Searchable dropdowns:** every device picker is one dropdown with its search inside.
- 3D printers can now be added in the guided setup (Bambu Lab only for now).
- Save a single card or a whole page as a template.

## 3.0.38 · Nov 13, 2026
- **People & pets drawings:** people with outfits, hair, glasses, skin tones and mobility aids, who show home or away
  from a presence sensor; dogs and cats; reptile and pet habitats that show the temperature and turn amber or red
  outside the animal's range.
- **Chicken coops** with the auto door, heat lamp and waterer.

## 3.0.37 · Nov 13, 2026
- Device drawings bring their own scenery, so they never get a circle or square behind them.
- "No background" now really means none in every theme.

## 3.0.36 · Nov 13, 2026
- **About 1,500 new device drawings** in 16 groups: lights, fans, appliances, kitchen, laundry, media, heating and
  cooling, energy, security, garage, pool, plants, trees and more. Each one shows its device live (on / off, brightness
  and color, fan speed, shade position, door open or closed, a plant's moisture).
- **Pick a drawing per device** for the whole house, or per card, from a new Drawings tab with search.
- Per drawing: its colors, menus (model, style) and scenery on or off. Plant and tree builders let you pick the plant,
  the pot and the flower color.

## 3.0.35 · Nov 12, 2026
- 3D printer cards: the printer's camera can go full screen, and spools always show in a compact row.

## 3.0.34 · Nov 12, 2026
- A big 3D printer card grows its drawing, numbers and spools with its space; small cards show each spool's material.
- Smoother animations on older wall tablets.

## 3.0.33 · Nov 12, 2026
- 3D printer drawings stay smooth while printing: only the numbers change.
- Tap the printer to see its camera, and tap again for the drawing.

## 3.0.32 · Nov 12, 2026
- A 3D printer card can show the printer's **camera**: live video on the X1, H2 and H3, snapshots on the P1 and A1.

## 3.0.31 · Nov 12, 2026
- **Bambu Lab 3D printers:** a card per printer, drawn as its own model, with the toolhead moving and the part growing
  as it prints. Progress, time left, layer, temperatures, and every AMS with each spool's color, material and humidity.
- A **3D printers** card shows all of them at a glance.
- Panels can alert when a print finishes, fails or runs out of filament.
- Read only and local: nothing goes through the cloud, and nothing on the printer changes.

## 3.0.30 · Nov 12, 2026
- **Sonos groups** on the speaker card: each speaker's volume and mute, plus a group volume.
- A spinning **record player** shows when there's no album art.

## 3.0.29 · Nov 12, 2026
- Speaker card: Play and Pause respond at once, and the progress bar runs smoothly.

## 3.0.28 · Nov 12, 2026
- **Internet speed test** on the Internet card (UniFi): a live gauge for ping, download and upload, then the result
  and the last five tests. Can ask for the panel PIN first.
- The speaker card's background takes on the album cover's color.

## 3.0.27 · Nov 12, 2026
- **Real album art, glow and progress** on the speaker card, plus shuffle, repeat and crossfade, from Sonos Panel.
- Holiday calendars: pick the kinds of observances to show, and a **Popular only** switch for the well-known days.

## 3.0.26 · Nov 11, 2026
- **Holiday calendars** split into Federal, State, Observances and Religious, each with its own switch; the same
  holiday never shows twice.
- **Speaker card:** two new styles (Cover and Strip), big round touch buttons and a progress row.
- **Timers & countdowns** get their own page in the Manager; one button on the panel starts, pauses and resumes.

## 3.0.23 – 3.0.25 · Nov 11, 2026
- Fixes and polish: steadier bins, readable see-through network cards, solid pop-ups, speaker artwork back, and a
  choice of how soon personal views go back to everyone.

## 3.0.22 · Nov 11, 2026
- Bins: the pickup day is a simple dropdown, with an optional second day for twice-a-week pickups.

## 3.0.21 · Nov 11, 2026
- **Themes that draw their own cards,** and five premium themes: Lucent, Reach, Residence, Alpine Lake and Pine Mist.
- **Personal views:** the panel puts the person at it first, with their rooms, calendar, to-dos and favorites.
- Set the color of the panel's own notification lights when there's no alert.

## 3.0.20 · Nov 10, 2026
- Gave the Home page its own theme? Saving asks whether to use it for the whole panel.

## 3.0.18 · Nov 10, 2026
- **Kids theme characters come alive:** all 60 blink, wag, wave or flap, each on its own routine, and jump when tapped.

## 3.0.15 – 3.0.17, 3.0.19 · Nov 10, 2026
- Fixes and polish: kids theme characters now show on every page and on older tablets, and several themes look right
  on older wall tablets.

## 3.0.14 · Nov 10, 2026
- **Nineteen new themes:** Aluminum, Atelier, Clear and Remote, plus fifteen kids themes (Dinosaur, Ocean, Space
  explorer, Princess, Pixel quest and more) with characters peeking over the cards.
- **Every theme's background works with any theme.**
- Picking a theme turns on its whole look: card style, background and font.

## 3.0.13 · Nov 9, 2026
- **Five new themes** (Broadsheet, Hololine, Night Drive, Sunday Den, Pebble), each with Light, Dark and Night, its own
  variants and color palettes.
- **Theme templates:** a ready Home page and room page per theme, filled with your own devices.
- **Gates card:** up to four sets of gates in ten animated ways a gate opens.
- **Now playing** card with album art and glow, and a **picture screensaver** with a calm night clock.

## 3.0.12 · Nov 8, 2026
- **A tidier Manager:** live panel status, a snapshot preview of each panel, and a language choice.
- **Look & layout:** themes, backgrounds, rotating pictures, weather effects, a screensaver, and 20 built-in fonts
  (or import your own) per panel, page or card.
- **Your own camera layouts** from 18 templates for 1 to 16 cameras.
- **Holiday calendars** for any country and state, and a birthday cake icon for birthdays.

## 3.0.11 · Nov 8, 2026
- **Garage doors card** with a building look: roof, wall and door colors, windows; 1 to 4 doors.
- **Several UPSes** (UniFi, NUT or SNMP), each with a Connect test; Skypane only reads them.
- New animated bin drawings with lifting lids, and speaker and appliance drawings with real models and colors.
- A better icon picker with categories, search and still or animated icons.

## 3.0.10 · Nov 8, 2026
- **Pair your first tablet** as the last step of the guided setup.
- Simpler panel settings on the tablet; the weather card picks 1, 3, 5 or 7 days, and a tap shows a day's hours.
- UPS over SNMP, and guest Wi-Fi passwords that change at a time you pick.

## 3.0.9 · Nov 7, 2026
- **A guided setup** from the very first sign-in: home location, preferences, connecting Hubitat, the message broker,
  the weather and optional extras (people, calendars, guest Wi-Fi, cameras, UPS).
- Every connection has a **Test** and says in plain words what's wrong.
- **US weather warnings** from the National Weather Service, with no key needed.

## 3.0.6 – 3.0.8 · Nov 6, 2026
- **The Skypane Helper app** for Hubitat takes over from Maker API: one app, set up in a few guided steps.
- Fixes and polish.

## 3.0.5 · Nov 6, 2026
- **One blank card for everything:** devices, fans, text, values and pictures are pieces you place anywhere.
- **Undo and redo everywhere,** and a trash with Restore, so nothing in use can be deleted by accident.
- New cards: notifications, UPS / battery backup, doorbell and a UniFi activity feed.
- **Lists & notes** you can fill from Hubitat rules ("add to list: Shopping, milk").

## 3.0.4 · Nov 5, 2026
- **One Devices card** for lights, switches, readings, buttons, locks, fans and scenes, as a list, tiles, freeform or
  one big item.
- **Bins / Trash** with animated bins, real schedules, holiday shifts and a reminder.
- **Countdowns & timers** that can flash lights and speak on house speakers when time is up.
- **Nine UniFi network cards:** internet lines, a live network map, clients, PoE and more.
- House-wide units and date formats, and a 14-day forecast.

## 3.0.3 · Nov 4, 2026
- Weather fixes, cards that keep their text size as you resize them, and a soft PIN pad sound.

## 3.0.2 · Nov 2, 2026
- **Panels connect with a code** and only work on the tablet you approved.
- Integrations show their real status, and a press and hold on a light opens brightness, warmth and color.
- Calendar event icons matched on words.

## 3.0.1 · Nov 2, 2026
- Fixes and polish.

## 3.0.0 · Nov 1, 2026
- **The first release for testers.** Wall panels on any tablet with rooms, lights, locks, the thermostat, garage doors,
  cameras, calendars, the weather and an animated sky that follows the real one.
- **The Manager** on a computer or phone, with a drag-and-drop layout builder, accounts for the family, and health
  checks.
- Built in: a message broker, camera video and automatic backups. Secrets never reach a browser.
- Send feedback right from the Manager.
