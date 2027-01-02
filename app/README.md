# Skypane app

> **Status: still under heavy development, and we are making great headway.**
> The app is not public yet and is not on Google Play. Right now it is installed by hand on a small number of
> test phones. Features and screens are still changing from week to week.

The Skypane app is the Android phone app for **Skypane**, a home panel that runs on your own home server.

Think of it as **like Life360, except your family controls all the data.** It keeps your family connected on a map,
tells you when people arrive and leave, keeps a log of trips, and can send for help in an emergency. On top of that it
is a remote control for your home: your dashboards, your devices, your shopping lists and your home's alerts, all in
your pocket.

## Who it's for

- Households that run a Skypane home panel and want their phones to be part of it.
- Families who want location sharing, arrival alerts and safety alerts, without handing everyone's location history
  to an outside company.
- Anyone in the home who wants to check on the house, flip a light, or add milk to the shopping list from wherever
  they are.

The app needs a Skypane home panel to talk to. Each phone is paired with your Skypane once, by scanning a QR code,
and is tied to a person in your household. Who can see what, and who can control what, is set by the household's
admin in Skypane, not on each phone.

## Your family's data stays yours

- Locations, places, trips and alerts go from the phone **to your own Skypane server** at home.
- There is **no third-party location cloud**. No outside company keeps your family's location history.
- **Your data is never sold**, and there are no ads.
- Traffic between the phone and your Skypane is encrypted end to end, and the keys stay on your devices.
- Push alerts reach the phone through Android's standard push service, like every Android app's; their contents are
  encrypted, so that service only sees that something arrived.
- Each person can see who may view their trips, can pause sharing, and decides whether to answer a request to share
  their location.

## Family features (the Life360-style part)

**GPS map**
- See your family on a live map, each with their own map icon (a person while walking, a vehicle while driving).
- Tap someone to see where they are, their street address, when they were last seen, their battery level, and how
  fast they are going.
- A people list, a choice of map styles, and a dark map for night use.

**Places, arrivals and leaving alerts**
- Places such as Home, School or Work are set up once in Skypane and shared with the family's phones. A phone can
  also add its own places, for example a hotel on vacation.
- Get an alert when a family member arrives at or leaves a place. You are not alerted about your own comings and
  goings.
- Each place can wait a little before counting an arrival or a departure, so a quick drive past the edge doesn't set
  off an alert.

**Trips, trip log and mileage**
- Trips are recorded automatically, with the route, distance, speed and the places they started and ended.
- Driving events, such as high speed, are recorded with each trip. Skypane decides who gets alerted about them.
- A trip log: after a trip the app can ask what it was for. Tag it, pick the vehicle, mark passengers, and keep track
  of the miles.
- Choose who in the family can see your trips.

**Help and crash alerts**
- "I'm in trouble": one press sends a help alert to your family, with your location and street address.
- Crash detection: the phone watches for a likely crash while driving and, unless you cancel it, alerts your family
  and your chosen contacts.
- Help and crash alerts on the receiving phones are loud, full-screen alarms that get through Do Not Disturb.

**Locate a phone**
- An admin or family member can ask a phone where it is.
- If sharing is paused, the phone owner gets a request and chooses: share once, resume sharing, or not now.
  "Always allow" can be set for trusted people.
- If your sharing is paused and your phone is located, you see a note about who did it and when.

**Pause sharing**
- Pause location sharing at any time from the app, a quick-settings tile, or the tracking notification. Your family is
  told that you paused, so nobody worries.

## Your home, on your phone

**Dashboard pages**
- Open the same dashboard pages as your Skypane panel, on the phone. Swipe between pages.
- Pages you've seen are kept on the phone, so you still see the last copy when the connection drops.

**Home and devices**
- A Home tab with your favorite devices (up to 12), shown as buttons or rows.
- A Devices tab with your home's devices in groups: lights (including dimming and color), switches, locks, garage
  doors, thermostats, fans, home modes and the security system.
- A tap shows the result right away, while the house catches up.
- For sensitive devices, such as door locks, the app can ask for your fingerprint, face or phone PIN first.
- A Monitor view that shows at a glance whether everything you watch is OK, or what needs attention.

**Lists**
- Shared household lists, such as the shopping list, kept in step with Skypane.
- Shopping trips: mark what you got and how many, so the rest of the family knows what is still needed.
- Changes made with no signal are sent when the phone is back online.

**Notifications and push alerts**
- Alerts from Skypane, from your home automation hub, from the family, and from Voice, all in one list with filters.
- Five alert levels. The highest is for life-safety events, such as smoke, gas, a crash or a call for help.
- Per-person settings: choose which kinds of alerts you get, set quiet hours, and choose sounds.
- Long alerts can be opened to read in full.

**App lock**
- The app is protected by its own PIN, with fingerprint or face unlock if Android rates your phone's as strong.
- Choose how soon it locks again after you leave it, from "always" to "never".
- Forgot your PIN? An admin can reset it from Skypane, and your data and settings stay put.
- Help and crash alerts still work while the app is locked.

**Voice**
- Talk to your Skypane home assistant, Voice, from the phone: type or speak.
- Conversation mode: Voice answers out loud and then listens again, hands-free, until you say you're done.
- When Voice is asked to do something sensitive, such as unlocking a door, your phone checks it's really you first.

**Away from home**
- The app works at home and when you're out. Away from home it connects back to your own Skypane over an encrypted
  connection, so your dashboards, devices, lists and family map keep working.

## Status

- **Still under heavy development, and we are making great headway.** New versions often come out several times a
  week, sometimes several in one day.
- **Not public yet, and not on Google Play.** It runs on a small number of test phones, installed by hand.
- Some features need a matching update on the Skypane side before they light up. Until then the app says so, or
  hides the feature.
- Work is going on now to get ready for a Google Play release. No date is set.

## How many versions so far?

**About 90 builds so far (approximate),** from 0.1 up to 0.47.0. That number comes from the app's internal build
counter, which goes up by one with each version. Of those, we can still name about 46 versions individually; the
early ones were not written down one by one, so the [changelog](CHANGELOG.md) groups them.

## Every feature

See [FEATURES.md](FEATURES.md) for the full list of what the app can do.

## What's new

See [CHANGELOG.md](CHANGELOG.md) for the history of every version we could piece together, newest first.
