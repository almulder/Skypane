# Skypane app — what's new

What changed in each version of the Skypane phone app, newest first.

The app is **still under heavy development, and we are making great headway.** It is not public yet and not on
Google Play. Some features need a matching Skypane update before they show up.

A note on the history: the early versions were not written down one by one, so they are **grouped** at the bottom of
this page. From 0.24.0 on, each version has its own entry. Dates are when the version was built.

---

## Coming next

Work in progress since 0.38.2. Mostly under-the-hood reliability work.

- **Stays connected more reliably.** If the phone's secure link with your Skypane gets out of step (for example, the
  app was closed at just the wrong moment), the app now quietly sorts it out instead of making you pair again.
- **Clear message if Skypane locks the phone.** If Skypane ever blocks a phone as a possible copy, the app says so in
  one plain message, and starts working again as soon as an admin re-trusts it in Skypane.
- **Help and crash alerts keep trying.** If Skypane has blocked the phone when you send one, the app tells you right
  away to call 911, and keeps trying in the background. "I'm safe" is never sent ahead of the help alert it answers.
- **Notifications are stored more safely.** A crash or a damaged file can no longer wipe your notification list.
- **Safer links and cookies on dashboards.** Links on a dashboard page open in your browser only when you tap them.
- **Logs you share are cleaned up first.** Locations, addresses and other personal details are removed from any log
  you share for troubleshooting.
- **"Set as Home" only when you're really home,** with a good GPS fix.
- **Bigger touch targets.** Cards, rows, stars and menus are easier to tap and show feedback when pressed.
- **Colors reach the screen edges** on Android 15 and newer, and the navigation bar matches the app on older
  versions.
- **Notification filters are remembered,** and if your filters hide everything, a line says so with a "Show all"
  button. "Yesterday" is now right on January 1.
- **Foldable phones and rotation:** the map icon editor keeps your unsaved choices when you rotate, fold or unfold the
  phone. Large screens get wider layouts with more columns.
- **Trip recording fix:** a trip that was still open when location tracking was turned off is now closed properly,
  so the next trip starts and records as it should.

## 0.47.0 · Jan 1, 2027

- **"I'm safe" keeps trying.** After a help alert, the app keeps sending "I'm safe" for up to an hour, even with the screen closed, and tells you whether your family was told.
- **Clearer help alert while sharing is paused.** It now says that your family can't follow where you go.
- **Tracking off means off.** With location tracking off, nobody gets your location unless you say yes to that request. This also goes for people you set to "Always allow".
- **See who asked for your location.** A quiet notice names the person and the time. Needs a coming Skypane update.
- **Camera pictures in notifications are your choice.** Turn them off under Settings > Notifications > Cameras to get text only, also on the lock screen.
- **Disarming at home is stricter.** The phone counts as home when it's on your home Wi-Fi or has a real location reading there. With Location turned off, an old "home" is no longer repeated.
- **Logging out is more reliable.** If the app closes halfway through, it finishes logging out the next time you open it.
- **Plainer words when something isn't done.** The app says why, and the widget tells you when Voice isn't available.
- **Open-source licenses** are now listed under Settings > About & diagnostics.

## 0.46.0 · Dec 31, 2026

- **Lists update faster, with less work for your phone.** A change someone else makes usually shows within a few seconds. Needs Skypane 3.1.158 or newer; with an older one, lists work as before.
- **Devices are quieter too.** A sensor that keeps reporting the same value no longer keeps your phone busy, and its card still shows when it was last heard from. This also needs Skypane 3.1.158 or newer.
- **Fixed:** opening a list from a notification while Skypane couldn't be reached left the old list on screen.
- **Clearer message** when you've asked for someone's location too often.

## 0.45.0 · Dec 31, 2026

- **New: Update location.** Tap a person on the family map and press Update location to ask their phone where it is right now. The app tells you if the phone couldn't be found or didn't answer. Needs Skypane 3.1.157 or newer; until then the button stays hidden.
- **Easier on your battery.** The map no longer keeps redrawing when nothing moves, the crash sensor only listens while you're moving, and the app checks in less often when there's nothing new. Tracking is as quick as before.
- **Dashboards rest when you're not looking.** A dashboard behind another tab goes quiet after a minute, and wakes up for its timers and alarms.
- **Smaller download.** 4.5 MB instead of 5.9 MB.
- **Fixed:** in a rare case, the app could open to a blank screen on older Android versions when the app lock was on.

## 0.44.0 · Dec 27, 2026

- **New: see who is at a camera without opening the app.** Turn on "Show the picture on screen" under Settings → Notifications → Cameras, and the camera's picture pops up over whatever is open. Tap it to see that camera live, or swipe it away. It closes by itself after about 10 seconds.
- **On a locked phone,** the picture shows right after you unlock, if it's no more than 5 minutes old. Nothing shows over the lock screen.
- **The picture stays away during quiet hours, Do Not Disturb and calls.** The normal notification still comes as before.
- **The app tells you where to choose your cameras:** in the Skypane Manager, under Phones → the phone → Camera notifications (Skypane 3.1.137 or newer).

## 0.43.0 · Dec 26, 2026

- **New: camera notifications with a picture.** When someone is at a camera, the notification shows the picture, and a tap opens that camera live. This works for Frigate cameras with Skypane 3.1.134 or newer, and for UniFi Protect cameras with 3.1.135 or newer. It's off until you turn on "Someone at a camera" for a person.
- **The pictures are in the app's notification list too.** Tap one there to open the camera.
- **Arming and disarming: the app tells you what happened.** It watches the alarm after you arm or disarm, and says so when the alarm didn't change.
- **Disarm as soon as you pull in.** If the alarm can only be disarmed at home, the app looks for up to 30 seconds whether you've arrived, then tries again by itself.

## 0.42.0 · Dec 26, 2026

- **Choose when the app asks for your PIN or fingerprint.** Settings › Security › When to ask now also has "Once per phone unlock" and "Don't ask", next to Always ask and 30 seconds to 10 minutes. "Don't ask" needs your PIN first, so nobody holding your open phone can simply turn the lock off.
- **All Voice settings in one place.** The new Settings › Voice page has Voice chat, voice replies, conversation, the floating mic, the home screen widget and when it asks, and Voice's notifications and sound.
- **Voice chat shows what you said through the widget.** Those messages now say "widget" instead of "floating mic".
- **Ready for reminders by voice.** Reminders have their own switch under Notifications and on the Voice page. They start when Skypane and Skypane Voice have them too.

## 0.41.0 · Dec 25, 2026

- **Finish a panel's reminder from your phone.** A trash reminder's notification now has the same button as the panel
  ("Taken out", "Emptied" or "At the curb"). One tap clears it on every panel and on the other phones.
- **Alerts of level 1 to 3 and Skypane Voice notices have a Dismiss button** that works the same way. Levels 4 and 5 have
  no such button.
- The same button is in the app's Notifications list, which then shows who did it and when.
- If an alert changed before you tapped, nothing is cleared: the phone shows the new text and asks you to look again.
- If your tap doesn't reach Skypane, the phone says so and you can try again. It is never sent later by itself.
- On a locked phone you unlock first. On Android 11 and older the button opens the app.
- Needs Skypane 3.1.131 or newer.

## 0.40.0 · Dec 25, 2026

- **New setting for the microphone widget** (Settings > Security > Home screen mic): Always ask, Once per phone
  unlock, or Don't ask. The widget never works while the phone is locked, and the rest of the app still asks.
- **The crash alert countdown now shows on the screen,** with "I'm OK" and "Send now", also when the phone is locked
  or dark. Before, you could only hear it.
- **Crash detection is less likely to miss a crash.** When in doubt, it now asks you.
- **Crash alerts and "I'm in trouble" carry on** if Android closes the app halfway, and are sent only once.
- **A help or smoke alert** is no longer covered by the app's PIN screen.
- **What you typed in a trip log stays** when you leave the app or turn the phone.
- **Thermostat buttons and sliders** send one command when you stop, instead of one per step.
- **List items added without a connection** are kept and arrive once.
- **A dashboard page that lost its connection** comes back by itself.

## 0.39.3 · Dec 24, 2026

- **Biometric unlock now accepts only fingerprint or face unlock that Android rates as strong.** If your phone's face
  unlock doesn't qualify, the Skypane app says so and asks for your PIN, which always works.
- **The check before a protected device,** such as a lock or garage door, follows the same rule, or takes your phone's
  screen lock. On Android 9 and 10, that check still accepts any biometric the phone offers.
- **Voice chat's Conversation mode** now has a switch in Settings too.
- **Device groups** have a visible button for changing their order.
- **The bell on Home** shows how many notifications are unread.
- **Distances and speeds follow your phone's region:** miles or kilometers. The trip log stays in miles.
- **Clearer wording** for home and away and for 911, and clearer messages when a page can't load or the camera isn't
  allowed, with a Try again button where it helps.
- **Filter chips** are easier to tap and work better with screen readers and large text.

## 0.39.2 · Dec 24, 2026

- **Pausing location sharing now holds back everything.** Trips and places recorded while you're paused stay on your
  phone, and aren't sent later either. Home or away is still shared, and so is your spot with a crash alert, an "I'm
  in trouble" alert, a check-in you send, or a location request you allow.
- **A trip that ends while you're paused** now finishes properly on Skypane, without showing where it ended.
- **Trips are no longer lost** when you turn sharing back on without a signal.
- **The People page** looks up street addresses only while you're looking at it.
- **The setup guide and the map** now say clearly which services your location is sent to, and those pages scroll when
  you use large text.
- **The wait after too many wrong app PINs** can no longer be skipped by changing the phone's clock.

## 0.39.1 · Dec 21, 2026

- **Pausing location sharing now needs your phone unlocked first,** from both the notification and the "Share location"
  tile in Quick Settings. On an unlocked phone it's still one tap.
- **"Stop allowing",** on the notice after someone located your phone, needs the phone unlocked too.
- **On Android 11 and older,** the buttons on the location sharing notifications open the app, so they can't be used
  from a locked phone either.

## 0.39.0 · Dec 21, 2026

- **A mic widget for your phone's home screen.** Tap it, speak, and Voice answers without opening the app. Add it from
  Settings > Display > Voice. Your app lock still comes first.
- **Trips and place alerts are no longer lost** when Skypane refuses one entry in an upload. The rest go through, and
  Diagnostics tells you if one could not be sent.
- **A trip that ends while it is being uploaded** now always gets its ending.
- **The round button on the GPS map** asks before it turns location tracking off, and has a clearer icon.
- **Notes and check-ins** now say what really happened: sent, not sent, or no answer.
- **"Call 911" on a received help alert** no longer closes the app on a tablet with no phone app.

## 0.38.5 · Dec 21, 2026

- **Reconnects away from home.** The app could stay disconnected away from home if it started fresh (after a phone
  restart or an app update, for example) and Skypane itself had restarted since the phone was last home. It now finds
  Skypane's new address by itself and reconnects.
- **Help and crash alerts use the same fix,** so they no longer have to wait until the phone is home in that situation.

## 0.38.4 · Dec 20, 2026

- The app's connection to your dashboard (its menu, settings and notifications buttons) now only answers Skypane's
  own page. Cards and other frames shown inside a dashboard can't reach it.
- A small hardening fix: a broken dashboard menu can no longer crash the app.

## 0.38.3 · Dec 20, 2026

- Turning location tracking off now ends the trip under way, and trips record again as soon as tracking is back on.
- If the app's phone key ever gets out of step with Skypane, the app fixes it by itself; if Skypane thinks the phone
  may be a copy, the app says so clearly, and help and crash alerts still go out.
- Home is only offered when you are really at home with a good GPS fix.
- Notifications are saved more safely, and a damaged notifications file no longer loses new ones.
- Links on dashboards open in your browser only when you tap them, and outside sites can't set cookies in the
  dashboard.
- Bigger touch targets and press feedback on cards, rows, stars and buttons.
- The tab bar color runs to the bottom edge on newer Android, and the PIN screen keeps the Unlock button above the
  keyboard.
- Lists' Undo sits above the add bar; filters are remembered, and a line tells you when filters hide everything.
- "Yesterday" is right on January 1.
- My map icon keeps your choices when you rotate or fold the phone; wider layouts on tablets and foldables.
- Logs you share are scrubbed of locations, addresses and names.
- Behind the scenes: tidier code and less unused stuff, so the app is a little smaller.

## 0.38.2 · Dec 19, 2026

- New **Lock after** setting: choose how soon the app locks again after you leave it, from "Always" to "Never".
  Coming back within a couple of minutes from something the app opened itself (a map, a share screen) doesn't ask
  again.
- Fingerprint and face unlock are now one simple **Biometrics** choice, alongside the PIN. If nothing is set up yet,
  the app offers to take you to the phone's setup screen.

## 0.38.1 · Dec 19, 2026

- **Forgot your PIN?** An admin can now reset your app PIN from Skypane. Your pairing, trips and settings stay put.
  Then you pick a new PIN.

## 0.38.0 · Dec 19, 2026

- New **GPS** tab for the family map, people, trips and places. Trip settings moved to Settings > GPS & Family.
- The app lock now always has a PIN. Phones without one are asked to set a PIN on the next open.
- **Voice conversation mode:** tap the mic, talk, and Voice answers out loud, then listens again on its own. Say
  "stop" or "that's all", or just stay quiet, to end.

## 0.37.0 · Dec 19, 2026

- **Trip log:** after a trip, the app can ask "What was this trip?" Tag it with one tap, or add details: what it was
  for, which vehicle, passengers and miles. Tagged trips show up in Skypane.
- Trips that still need a tag are marked in the list.

## 0.36.2 · Dec 19, 2026

- A much **smaller app**: about 5.6 MB instead of 12.5 MB. It updates in place and keeps all your data.

## 0.36.1 · Dec 19, 2026

- A **Voice mic button** in the top bar of every tab (when Voice is set up for you), for one-tap access to Voice chat.

## 0.36.0 · Dec 19, 2026

- **A whole new look.** Five tabs along the bottom: Home, Devices, Dashboards, Lists and Family. Notifications (the
  bell) and Settings (the gear) are on every tab.
- Settings are now in clear groups: Connection, Notifications, Location & family, Security, Display, and About.
- Light and dark themes follow your phone.
- **Notification sounds** you pick now really change. (If you picked a sound before that never took, open it and
  press Save once.)

## 0.35.2 · Dec 15, 2026

- **Voice checks it's you:** when Voice is asked to do something sensitive, like unlocking a door, the phone asks for
  your fingerprint, face or screen lock first. A spoken or typed "yes" alone is not enough.
- **Instant icons:** when you tap a device, its tile shows the result right away while the house catches up.
- **Driving events are always recorded** with each trip. Skypane decides who gets alerted.

## 0.35.1 · Dec 12, 2026

- **Phone PIN for sensitive devices:** for devices an admin marks as needing it (such as door locks), the app asks
  for your fingerprint, face or screen lock before anything but making it safe (turning off, locking, closing).
  Once checked, small changes within 30 seconds don't ask again.

## 0.35.0 · Dec 9, 2026

- **Pause sharing until you turn it back on.** Your family is told when you pause, and again when you share again.
- **Location requests:** when someone wants to see where a paused phone is, its owner gets a request with Share once,
  Resume sharing or Not now. Nothing is shared without the owner's say.
- **Always allow:** let trusted people see where you are, even while paused. You can stop allowing at any time.
- Every time your phone is located while sharing is paused, you see who did it and when.
- **Pause alerts about family,** with an "Ask to share" button.

## 0.34.0 · Dec 9, 2026

- The dashboard can use the microphone and camera only for your own Skypane's pages.
- Your app PIN is stored more securely. Your existing PIN keeps working.
- After several wrong PINs, the app makes you wait before trying again, even after a restart.
- Voice speech recognition works offline when the phone supports it.
- Logging out now also removes the phone's saved trips and places.

## 0.33.0 · Dec 9, 2026

- Ready for **Android 16**: screens fit edge to edge, the back gesture works everywhere, and location tracking
  restarts reliably after the app is swiped away.

## 0.32.3 · Dec 4, 2026

- Notifications in the phone's notification shade now **expand to show the full text,** line breaks included.

## 0.32.2 · Dec 3, 2026

- A newer alert of the same kind (for example, a repeated warning) **replaces the older one** instead of piling up.

## 0.32.1 · Dec 3, 2026

- A new switch for **Voice's own warnings** in notification settings.

## 0.32.0 · Dec 3, 2026

- **Leave wait:** each place, and Home, can wait up to a minute before counting you as gone. A quick step outside
  the edge no longer sends a "left" alert.

## 0.31.1 · Dec 3, 2026

- In Voice chat, "Unlock" and "Open" buttons go away after 20 seconds, so an old question can't be answered by
  mistake.

## 0.31.0 · Dec 3, 2026

- **Voice in the app:** chat with your Skypane home assistant by typing or speaking, and hear its answers.
- An optional **floating mic** to talk to Voice from anywhere on the phone.

## 0.30.2 · Dec 2, 2026

- You no longer get an alert about your **own** arrivals and departures, only your family's.
- Switches now read "Alert my family when I arrive" and "Alert my family when I leave."

## 0.30.1 · Dec 2, 2026

- An **arrival counts once you've stayed** a short while (set per place in Skypane), so driving past doesn't count
  as arriving.

## 0.30.0 · Dec 2, 2026

- **Home comes from Skypane:** one shared Home for the whole family, with arrive and leave alerts.
- Places set up in Skypane open on the map when tapped. They are managed in Skypane, not changed on the phone.
- Arrivals now count after 30 seconds instead of a minute.

## 0.29.0 · Dec 2, 2026

- **Shopping trips:** while a list has an open trip, press and hold an item (or tap its number) to say how many you
  got and how many are still wanted. The list shows "2 of 6" and who got what.

## 0.28.9 · Dec 2, 2026

- Family alerts in the notification list open the map on that person. List alerts open Lists.
- A ringing life-safety alarm's entry opens its alarm screen, and opening the family screen no longer stops a ringing
  alarm by mistake.

## 0.28.8 · Dec 2, 2026

- **Tap a cut-off notification** in the list to read all of it. Tap again to close it.
- Also includes everything from 0.28.7.

## 0.28.7 · Dec 2, 2026

(Built, then sent out as part of 0.28.8.)

- "Skypane AI" is now called **Voice** everywhere, with a mic badge.
- Family alerts get their own badge in the notification history.
- When the same alert arrives from two sources, you get it once.
- A new read-only "Card & plugin alerts" section in notification settings.

## 0.28.6 · Dec 2, 2026

- **Faster arrive and leave alerts:** within about 30 seconds instead of 2 minutes.
- Places can now be as small as about 33 feet (10 m) in radius.

## 0.28.5 · Dec 1, 2026

- The place editor gets map layers.
- Fixed hard-to-see white map buttons, and edits to a place survive rotating the phone.

## 0.28.4 · Dec 1, 2026

- Places made in Skypane are shown read-only on the phone, with a clear message if a place name is already taken.

## 0.28.3 · Dec 1, 2026

- No more double "Arrived at Home" alerts.
- Alert times can show the date under them.
- A filter for family alerts in the notification list, and the list now updates live.

## 0.28.2 · Nov 30, 2026

- OpenStreetMap credit on OpenStreetMap maps. Zoom with pinch or double tap.

## 0.28.1 · Nov 29, 2026

- Fixed a problem that could make Skypane think a phone had been copied.

## 0.28.0 · Nov 29, 2026

- **Notification settings per person:** choose which kinds of alerts you get, from which level up, and set quiet
  hours (the most urgent alerts still ring).
- See the recent alerts sent to your phone and whether they arrived.
- Alerts Skypane marks as quiet arrive without sound or vibration.

## 0.27.1 · Nov 29, 2026

- Monitor no longer says "All good" when nothing is being watched yet, or when nothing has reported in.

## 0.27.0 · Nov 29, 2026

- **Monitor** on the Home tab: green "All good", orange for an issue, red for an alert, live. Tap for details.
- Device groups get icons, and admins can give a device its own name and icon per group.
- The full set of Skypane panel icons in the app.

## 0.26.3 · Nov 29, 2026

- Color and color temperature controls for lights that support them.
- Reorder device groups by pressing and holding a group name.
- Up to 12 favorites on Home, shown as buttons or rows.

## 0.26.2 · Nov 2026 (day not recorded)

- A small update. Its details weren't recorded.

## 0.26.1 · Nov 28, 2026

- **Family trips:** see trips of family members who share them with you, with filter buttons per person.
- **Who can see my trips:** everyone in the family, or only the people you pick.

## 0.26.0 · Nov 28, 2026

- New **Home** and **Devices** tabs: control your home's devices from the phone, in groups, with favorites and search.
  What each person sees and controls is set in Skypane.

## 0.25.3 · Nov 26, 2026

- The Lists tab now works properly, including changes made offline.
- Low battery, "hasn't arrived" and fast-driving alerts no longer set off the full-screen alarm. That stays for true
  emergencies like a crash, a call for help, gas or smoke.
- A phone that Skypane no longer knows asks to connect again, instead of trying forever.
- Clearer messages when Skypane can't be reached from away.
- Arrivals and departures at Skypane's places now reach Skypane's history.

## 0.25.2 · Nov 25, 2026

- Pairing with a different Skypane now starts clean, with nothing carried over from the old one.

## 0.25.1 · Nov 25, 2026

- **Dashboard pages are kept on the phone,** so you see the last copy when there's no connection.
- Places can be up to 10 miles (16 km) in radius.

## 0.25.0 · Nov 25, 2026

- **New layout** with a bar along the bottom: Home, Devices, Dashboards, Notifications, Lists and a Menu.
- **Full-screen life-safety alarms** for the most urgent alerts.
- The app always opens, even before it's paired, and pairing happens only when you choose it.
- A short splash screen while the app connects.
- Log out from the Menu.

## 0.24.0 · Nov 24, 2026

- Family arrive and leave alerts are grouped into one notification.
- No "left" alert for a place you never arrived at.
- Crash and help screens show the street address and the GPS position together (handy on a 911 call).
- The "Share location" tile now pauses sharing for an hour instead of turning tracking off. Crash detection and help
  keep working while paused.
- Trip uploads retry more steadily after a failure.
- Groundwork on the phone for features that also need a Skypane update, such as places managed in Skypane, locating a
  phone, and requests to share.

## 0.20 – 0.23 · Nov 2026 (grouped)

These versions were not recorded one by one, so they are grouped here.

- **More reliable location tracking:** bad GPS readings are filtered out, arrive and leave alerts don't flicker at the
  edge of a place, home is detected by home Wi-Fi as well as GPS, and tracking restarts after the app is swiped away.
- **Better family map:** tap a person for their address, last seen time, battery and speed; a people list; a dark map
  at night; and person and vehicle map icons.
- A "Pause tracking" quick-settings tile, long-press shortcuts, a setup guide for the phone's permissions, and a
  Diagnostics screen.
- Ready for the newest phones' memory layout.

## 0.1 – 0.19 · 2026 (grouped)

The first versions, built before version-by-version notes were kept. Grouped here.

- The first version showed your Skypane dashboard on the phone, after pairing with your Skypane.
- Access to your Skypane from away from home.
- Push notifications from Skypane and from your home automation hub, with a notification list.
- Shared household lists.
- The family side: location sharing, a family map, places, trips, crash detection and the "I'm in trouble" help alert.
