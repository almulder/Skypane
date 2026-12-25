# Skypane Voice

<img src="../docs/branding/skypane-voice-lockup-horizontal-light.png" alt="Skypane Voice" width="360">

> **Status: still under heavy development, and we are making great headway.**
> Voice is in the hands of a small group of testers only. It is not public yet, and there is no public download.
> The Skypane API it uses is in beta.

**Skypane Voice** adds private voice control to Skypane. It's a separate install (one Docker container) that connects
to your home only through Skypane (plus any cloud AI you choose to turn on), so it controls your Hubitat devices with
no Home Assistant and no extra hub.

**Version:** 1.1.2 (Dec 24, 2026), a test version. 1.0.0 went to testers on Dec 20, 2026, after 100 development builds (0.3.0-dev.1 to dev.100) plus
earlier 0.1 and 0.2 work.

- **[FEATURES.md](FEATURES.md):** the full list of what Voice can do.
- **[CHANGELOG.md](CHANGELOG.md):** every build in plain words, newest first.

## What it does

- **Talk to your home.** Turn lights and other devices on and off, set levels, ask how things are, and more, using
  the devices you already have in Skypane.
- **Timers and alarms.** Set, check, change and cancel timers by voice. Set alarms for a clock time, including
  repeating ones ("every weekday"), and snooze them. Spoken alarms are real Skypane alarms, so they show up on your
  Skypane panels too.
- **Lists.** Add to your lists and send a list to the Skypane phone app.
- **Weather and calendar.** Ask about the weather and what's coming up.
- **Teach it your words.** Tell Voice what you call a device, for example "pot lights means the kitchen recessed
  lights".
- **Announcements.** Your hub can speak through your speakers in Voice's voice.
- **Pick a voice.** Choose from many free voices.
- **Keep talking.** After an answer, the speaker keeps listening for a moment so you can follow up without saying the
  wake word again. You can also chat with Voice from the Skypane phone app.
- **Routines.** Make your own phrases that run a set of steps. A routine can answer with a short reply, a simple "OK",
  or nothing at all. Routines you build yourself run their steps without asking. Use the Devices page to choose which
  locks and doors a routine may touch.
- **Whisper mode.** Whisper a command and the answer comes back quieter.
- **Choose what Voice can touch.** The Devices page lets you set each device to Use, Ask first, Off or Hide. Routines
  follow the same page.

## Speakers

Voice works directly with ESPHome voice speakers. No Home Assistant is needed. Voice secures the connection to each
speaker. A few speakers can't be secured this way; Voice tells you and asks before adding one.

### Tested by us on real hardware

- Seeed reSpeaker XVF3800
- Home Assistant Voice Preview Edition: tested, works great (no Home Assistant needed)
- Amazon Echo Show 8 (1st gen), converted to run our Skypane Satellite app
- Amazon Echo Show 5 (1st gen and 2nd gen), converted to run Skypane Satellite
- Amazon Echo Spot (2017), converted to run Skypane Satellite
- Amazon Echo Dot (2nd gen), through the EchoMuse add-on in Voice

Skypane Satellite is our Android app for converted Echo Shows and Spots. It is a voice speaker and a Skypane panel in
one app. Voice can set up a converted Show or Spot over Wi-Fi for you.

### Supported, not yet tested by us

These have setup steps in Voice, but we have not tested them ourselves yet:

- Seeed reSpeaker Lite
- M5Stack Atom Echo
- ESP32-S3-BOX

### Listed as "Untested with Voice"

Voice shows these with an "Untested with Voice" label. They may work, but no one has confirmed it yet:

- FutureProofHomes Satellite1
- M5Stack Voice Pyramid
- ThirdReality Voice & Music Assistant
- Seeed reSpeaker Flex XVF3800
- M5Stack Atom VoiceS3R
- MiciMike Home Mini board
- Echo devices converted with the community echo-dot-assist project (experimental)

Voice includes a speaker setup guide that walks you through each step and checks "Is this your speaker?" before it
adds one.

## The brains

Voice has three ways to answer. You choose which ones to use.

- **Basic AI (instant, free).** Built in. It handles everyday commands right away on your own machine, with no
  internet needed.
- **Local AI (optional).** A smarter brain that runs on your own machine: no cloud, nothing leaves your house. Voice
  checks your hardware, suggests models that fit, and can test a model against your own house before you use it. It
  works with NVIDIA, AMD and Intel graphics, or on the processor alone.
- **Cloud AI (optional, paid).** Claude, ChatGPT or another compatible service, using your own account. You set a
  monthly limit, and Voice stops when your balance runs out.

**You decide what may leave the house.** On the Cloud AI page you pick one of:

- your words, plus the room's devices only when needed
- questions only (no device information, and the cloud can't control anything)
- only when you ask for it ("Ask Claude...", "think hard...")

A separate switch decides whether your lists, timers and calendar may go to the cloud.

Speech is turned into text and back into speech on your own machine.

## Voice safety

- **Unlocking and opening by voice are off by default.** When you turn them on, you choose which locks, doors and
  speakers are allowed. When you ask directly, Voice always asks "Are you sure?" and needs a clear spoken yes. It never unlocks while you're
  away, and there are limits on how often it can unlock.
- **When you just ask, unlocks, opens and leaving an away mode always need a spoken yes.** If Voice isn't sure what it heard,
  it asks.
- **Routines.** Routines you build yourself run their steps without asking. Use the Devices page to choose which locks
  and doors a routine may touch.
- **The alarm system.** In a Skypane home, the alarm is never disarmed by voice, including Voice in the phone app.
- **Voice in the phone app.** Away from home it never unlocks, opens or disarms. At home, unlocking by voice from the
  app is off by default. For devices that need a PIN, the phone app asks for your PIN and your phone must have a screen lock set.
- **Whisper mode** can't answer "Are you sure?". That question is always played at normal volume.
- **Your settings are protected.** Cloud keys and passwords are stored encrypted. The owner pages are meant for your
  home network only; don't open them to the internet.

## Joining Skypane

Like a Skypane panel: Voice shows a code, and you enter it in **Skypane Manager → Skypane Voice**.

## Known issues

- Whisper mode sometimes misses whispers on the reSpeaker and on some Echo Show 8 tries. A fix is planned.

## What's new

See [CHANGELOG.md](CHANGELOG.md) for what each build added or fixed, newest first.

## Follow along

Follow progress and share ideas in the Hubitat Community thread: [Skypane Voice: coming soon](https://community.hubitat.com/t/skypane-self-hosted-wall-panel-dashboard-for-hubitat-work-in-progress-live-demo-feedback-wanted/167150/17).
