<p align="center">
  <img src="assets/skypane-header.png" alt="Skypane — Dashboard Designer for Hubitat" width="360">
</p>

<p align="center">
  <a href="https://buymeacoffee.com/almulder"><img src="assets/buy-me-a-coffee.svg" alt="Buy me a coffee" height="44"></a>
</p>

# Skypane

Skypane turns wall tablets and phones into a beautiful, easy home dashboard for a Hubitat home: lights, locks, the
thermostat, cameras, calendars, the weather, a live animated sky, your family's whereabouts and your voice, all set up
from one web page, the **Manager**. Skypane was designed to be so easy that even a Jeremy could use it.

> 🚧 **Still under heavy development, and making great headway.** Skypane is built in private repositories, which is
> why this page doesn't change often: the work happens behind the scenes, sometimes several releases a day. There are
> no public downloads or install guides yet. This page shows where the project is and everything it can already do.

## The three parts

| | What it is | Where it's at |
|---|---|---|
| **[Skypane Manager](manager/)** | The heart of Skypane: a server that runs on your own network, the web Manager where you set everything up, and the dashboards on your wall tablets. | **3.1.108**, more than **220 releases** so far (180 of them since this page was last updated at 3.0.40). |
| **[Skypane app](app/)** | The phone app: your home's pages on your phone, plus a private family locator in the spirit of Life360, where **your family keeps all of its own data**. | **0.39.3**, about **90 builds** so far (a test build on a few phones; not on Google Play yet). |
| **[Skypane Voice](voice/)** | Private voice control: talk to your house through your own voice speakers, with instant offline commands and an optional AI. | **1.0.11** (Dec 24, 2026), a test version, after **100 development builds** and 1.0.0, with a small group of testers. |

Each part has its own folder here with a README and a **CHANGELOG** in plain words. From now on, whenever any of the
three parts ships something, its changelog here is updated too.

**Everything each part can do, feature by feature:** [Manager features](manager/FEATURES.md) ·
[App features](app/FEATURES.md) · [Voice features](voice/FEATURES.md)

## Your family, your data

The Skypane app does what family-locator apps do (a live family map, places with arrive and leave alerts, trips and
driving alerts, "I'm in trouble" and crash alerts, finding a phone) but **everything stays on your own Skypane
server at home**. No location company in the middle, no account with a third party, nothing sold or shared. You decide
who can see whom, who sees trips, and when someone shows only an approximate location. Away from home, the app reaches
your Skypane without opening anything on your router, and only phones you approved get in, encrypted all the way.

## What's been built since the last update here

A short list of the biggest pieces. Every release is in the [Manager changelog](manager/CHANGELOG.md), and the full
grouped list is in [Manager highlights](manager/HIGHLIGHTS.md).

**Panels and pages**
- Pages instead of rooms: one page can be on several panels, all of them in one page library.
- Swipe between pages, a room bar that hides until you swipe it in, and round pages for round screens (Echo Spot).
- Replace a panel's tablet without setting it up again, or build a panel's pages before its tablet arrives.

**Cards and drawings**
- More than 1,600 device drawings, about 400 of them with parts that each follow their own device (a fridge's doors,
  a washer and dryer), and one drawing for several devices (TV + soundbar, pool + hot tub).
- A timer card, family and travel map cards, an alarm keypad with 74 keypad drawings, and garage doors drawn to look
  like yours.

**Phones and family**
- People first: everyone in the house with their phones, calendars, a login and their own color.
- A family map, places, family alerts (No Show, speed, low battery, severe weather, crash), schedules for kids'
  phones, shopping trips that sync live, and a permanent trip log with mileage exports for work and taxes.
- Push notifications to the app, encrypted per phone, with quiet hours.

**Voice**
- Skypane Voice joins with a typed code; you choose which devices it may use.
- Alarms and timers set by voice show on the panel; chosen people can talk to Skypane Voice from the phone app.

**Security and remote access**
- Away-from-home access for the app with nothing opened on your router, an optional Tailscale backup, and Skypane's
  own HTTPS at home.
- App PIN (fingerprint, face or screen lock), reset a forgotten PIN, and re-trust a phone from its page.
- A full deep test and a full code review, with many security and privacy fixes.

**Plugins, setup and looks**
- Plugins you import yourself, with everything they ask for shown before you install; install only the integrations
  you use.
- Feedback from inside the Manager: point at something, take a picture, mark it up, and follow the replies.
- Photo and aerial video screensavers, an alarms screen like a phone's Clock app, a calm night clock and night dimming.
- A much smaller install (about 340 MB instead of 940 MB) that saves house files safely through power cuts.

## What Skypane could already do

**Panels and layouts:** a drag-and-drop layout builder with templates, room pages that fill themselves in, a blank
card you fill with your own pieces, and card and page templates you can save and reuse.

**Cards:** lights, fans, shades, switches, locks, garage doors and gates; thermostat, scenes, power and energy flow, UPS;
calendars, to-do lists, a family note board, countdowns and timers; trash day with animated bins; Sonos with album
art; UniFi network cards; live cameras from UniFi Protect or any RTSP camera; 3D printers (Bambu Lab); an Unraid
server card.

**Looks:** nearly 30 themes, including premium ones and playful kids themes; any background, your own pictures and
slide shows; an animated sky with the real sun, moon, clouds and weather.

**Built for real homes:** runs entirely on your own network. Device rules stay in Hubitat; Skypane shows, commands and
runs your Hubitat scenes. Works on older wall tablets as well as new ones.

## More

- **[What's in Skypane](https://almulder.github.io/Skypane/)**: browse features by category (up to 3.0.40 for now).
- **[Device drawing gallery](https://almulder.github.io/ha-device-art/)**: the drawings built into Skypane.
- **[Additional plugins](additional-plugins/)**: integrations you download and install yourself: a Narwal robot
  vacuum with its own map, an NVIDIA Shield TV remote, and Commute (drive time, leave-by and a live traffic map).
- **[Additional cards](additional-cards/)**: make your own card for the panels: one small file, no server code, with a
  step-by-step guide and a ready-to-install example.

## Feedback

Ideas, questions and feature requests are very welcome: please
[open an issue](https://github.com/almulder/Skypane/issues), or use Feedback inside the Manager.

## Demo

The live demo is offline for now and will be back at a later date.
