# Additional cards

Make your own card for the Skypane wall panels. A card is **one small file**: you write it, check it in the Manager,
and put it on any page. No programs to install and no server code.

A card shows the Hubitat devices you pick for it, your way: a big button, a battery bar, a list of open doors. It runs
sealed off on the panel: it can't reach the internet or your network, it only sees the devices you give it, and it can
only send the commands it lists.

**Needs Skypane 3.0.50 or newer** for everything in the guide.

## Try the example

[`example/battery-bar.json`](example/battery-bar.json) shows one device's battery as a bar that fills up, and turns
red under 20 %.

1. Download `battery-bar.json`.
2. In Skypane: **Manager → Cards → Install a card**, choose the file, and press **Check it**.
3. Read what it may do (it only reads `battery`), then press **Install**.
4. Open a page in the layout builder (**Manager → Pages → Edit layout**). In **Add cards → Your cards**, drag
   **Battery bar** onto the page, pick a device that has a battery, and save.

## Making your own

**[CARD-GUIDE.md](CARD-GUIDE.md)** is the full guide: what a card is, when to make a plugin instead, every field and
limit, the live values and buttons you can use without code, the `window.Skypane` bridge for script cards, colors and
sizes, a step-by-step example, installing, testing, updating, security and troubleshooting.

**Is a limit in your way?** The guide lists [every limit, why it's there and how to ask for
more](CARD-GUIDE.md#21-why-the-limits-are-there-and-how-to-ask-for-more). Tell us what your card needs in an
[issue](https://github.com/almulder/Skypane/issues/new).

Need something Hubitat doesn't have, like a device with its own app or an online service? That is a plugin:
see [Additional plugins](../additional-plugins/).
