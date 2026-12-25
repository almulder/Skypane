# Skypane Voice — what's new

Skypane Voice is developed in a private repository; this is the plain-words list of what each build added or fixed. Newest first.

Voice is **still under heavy development, and we are making great headway.** It is with a small group of testers
only and is not public yet. Build numbers ran from 0.3.0-dev.1 to 0.3.0-dev.100 (after earlier 0.1 and 0.2 work),
then 1.0.0.

A note on the history: exact records weren't kept for the early builds, so builds before dev.48 are **grouped** at
the bottom of this page and their dates are approximate (the date for dev.58 is approximate too). Builds not listed
had only small fixes.

---

## 1.1.4 · Dec 25, 2026

- **Model tests keep an eye on your graphics card's temperature.** "Find the best model" waits for the card to cool before each test, and shows the temperature. A test that gets the card close to its own limit is stopped and tried once more. If the card won't cool down, the run stops and asks you to check its fan and airflow. Works for AMD, NVIDIA and Intel cards that report a temperature; others get a 30-second break between tests.
- **See how hot each model gets.** Test results show the highest card temperature next to the card's limit.
- **Fixed: "Best so far" could skip your best model.** It now counts every result you already have.
- **Test results stay after you delete a model** on Skypane's list.
- **Failed tests show in red and stay,** with the reason, until you test the model again.
- **House, Tools and Speed follow real tests:** your own, or shared ones if you haven't tested that model. Good is green, so-so is orange and poor is red.
- **See everyone's shared test results** on the Local AI page: a green, orange or red result, and how many people tested it. Click Details for the numbers.
- **A tip on the Devices page:** hide the devices you never ask for by voice, so the AI answers faster and picks the right one more often.

## 1.1.3 · Dec 25, 2026

- **Fixed: Voice woke up, then missed your command.** It now hears many more commands said right after "Hey Jarvis", most of all with a TV on. With a TV on it can still miss some, and now and then it may answer the TV.
- **Muting ends the turn sooner.** If you mute an Echo Show while it's listening, Voice stops after about 4 seconds. It used to take about 15.

## 1.1.2 · Dec 24, 2026

More of what you say is now done at once, without the AI. That makes it faster, and it works with the AI turned off too.

- **All the lights:** "Turn off all the lights" is the room you're in. Add "in the whole house" for every room. Fans and blinds work the same way, and "Lock all the doors" is always the whole house.
- **The room can come last:** "Turn on the fan in the kitchen", "Close the blinds in the bedroom".
- **Thermostats:** "Set the thermostat to 70", "Set the thermostat to cool".
- **Questions about several things:** "Are any lights on?", "Which windows are open?", "Are all the doors locked?"
- **TVs and speakers:** "Volume up", "Set the TV volume to 30", "Mute the TV", "Pause", "Next song".
- **Brightness and color said another way:** "Set the bedroom brightness to 50 percent", "Change the color of the lamp to red".
- **Timers:** "Set a timer for 1 hour and 5 minutes", "Set a timer named pizza for 20 minutes", "Increase the timer by 5 minutes", "Pause the timer in the kitchen", "Cancel all timers".
- **Words under the face:** an Echo Show or tablet that shows a face now also shows what Voice says, and "Listening…" and "Thinking…". You can turn the words off for each screen on the Faces page. The small round Spot shows only the face.
- **"Voice orb" is now called "No face"** on the Faces page. It works as before.
- **The page updates itself:** if Voice's page is open while Voice is updated, it signs you out and loads the new version by itself. After updating to 1.1.2, refresh the page one last time with Ctrl + F5 if it was open.
- **Speaker settings:** "Face Status" and "Face Trial" are gone from Diagnostics.
- Fixed: "Cancel the 5 minute timer" or "Pause the timer named pizza" could say there is no such timer while it was running.
- Fixed: Stopping a timer that rings never stops another one that is still running.
- Fixed: "Turn off all the lights" leaves plugs for things like a freezer or a pump on, even with "light" in the name.

Voice is now also checked against test sentences from the Home Assistant Intents project (CC BY 4.0).

## 1.1.1 · Dec 24, 2026

- **Fixed: "Speech to text stuck, restart Voice".** A bug in the speech engine could make Voice stop hearing everyone
  until it was restarted, more often in homes with many device and room names. Voice now uses a newer engine without that
  bug. It is also less likely to hear a room name in plain noise. Its spoken voices may sound very slightly different.
- **Heaters and air conditioners just turn on.** Voice no longer asks "Are you sure?" first, and you can also turn them on
  by typing. The same goes for any other switch you marked to ask for the PIN in Skypane. Want a question for one of them?
  Set it to **Ask first** on the **Devices** page. Locks, doors, garages, gates and valves are as careful as before.
- **You choose if Voice asks before it changes the house mode** (Hubitat connected directly to Voice). The switch is on
  the **Safety** page, under unlocking and opening. Leaving an away mode still follows the unlocking rules and always
  asks, and so does a mode change while the alarm is set.

## 1.1.0 · Dec 24, 2026

- **Pick a face for each screen.** The new Faces page has a tab for each Echo Show, Echo Spot and tablet. Choose one of
  20 faces, its color and, for some, its background.
- **Try it first:** every face can talk in your browser, with Voice's own voice and your own sentence.
- **Screens need a coming update of the Skypane Satellite app to show faces.** Until then they keep the orb, and your
  choice is saved.
- **The first Echo Show 5 keeps the orb for now,** because it may have too little memory.
- The realistic faces are AI-made pictures, not real people.

## 1.0.12 · Dec 24, 2026

- **Cancel or change an alarm with the time at the end too:** "Cancel the alarm for 7:01 PM" or "Change my alarm at 7 to
  7:30". "Cancel the alarm I just set" works for 10 minutes on the same speaker.
- **A repeating alarm is safe when you name one day.** "Cancel my alarm in the morning" skips the next morning only.
  "Cancel my alarm on Mondays" leaves a weekday alarm alone and tells you how to skip a day.
- **"Change tomorrow's alarm to 8"** no longer moves every day of a repeating alarm.
- **Cancelling an alarm by its time or name while it rings** ends that ring only. It stays on for its other days.
- **"Cancel my evening alarm"** no longer picks a morning alarm.

## 1.0.11 · Dec 24, 2026

- **Setting an alarm works with more ways of saying it,** such as "Set an alarm for four o'eight PM", "Wake me up Monday
  at 7" and "Set an alarm for 7 AM and repeat it every day".
- **If you leave out the time,** or Voice can't make it out, it asks and listens. It remembers the day you already said.
- **An alarm and something else in one sentence** works: "Turn off the lights and wake me up at 7 AM".
- **When you ask for an alarm,** the AI can no longer say one is set when it isn't, or start a timer in its place.
- **"Cancel" ends a ringing alarm or timer right away,** also in its first seconds.
- **Not possible yet:** one alarm for two separate days ("Monday and Friday"). Voice sets nothing and tells you.

## 1.0.10 · Dec 22, 2026

- A speaker that still has an old encryption key now tells you how to remove it on an Echo Show or Echo Spot.

## 1.0.9 · Dec 22, 2026

- **A timer goes off only on the device you asked,** unless you name another one or say "everywhere".
- **Ask how long is left on a timer** and you hear hours, minutes and seconds.
- **"Set a 10-minute timer"** now works right away, without the AI.
- **Your local AI can answer questions and tell stories.** If you also use a cloud AI, choose which one answers on the
  Cloud AI page.
- **One Test for each AI model.** It runs on a practice copy of your home, so nothing real is switched. It also scores
  questions and stories. "Test with my house" is gone.
- **What is shared:** while sharing is on, the scores of this test are shared as before, with your hardware details,
  never your devices, rooms or names. Voice shows its updated notice before it sends a new result.
- **Find the best model** can test every model you've downloaded, or download and test all the options for your machine.
  You can stop and continue later.
- **Delete failed models** lists the models that did badly, so you can free up space.
- After the update, models show as not tested until you test them again.
- **If a long answer doesn't fit,** only the end is left out. Before, the whole answer was dropped.

## 1.0.8 · Dec 21, 2026

- **Nicknames you teach by voice** are now remembered after a restart. The Safety page lists them, says why one isn't
  used, and lets you remove them.
- **Saving the Safety page while your house isn't answering** no longer loses the locks and doors you picked. Names
  your house no longer has are shown so you can untick them.
- **If a saved file is damaged,** Voice now tells you what happened and what to do. Settings come back from the last
  good copy, with unlocking by voice off until you turn it on again.
- **If Voice can't read its saved keys or login,** it asks for a restart and never replaces them.
- **The Connect page** explains why a call from the Skypane app was refused, for example when the clocks are too far
  apart.
- **Guest mode:** a limited speaker is told no right away for devices that aren't on the guest list, and the AI only
  hears about the guest list's devices. The Speakers page shows which speakers are limited.
- **After adding an Echo Show,** Voice tells you the wake word it starts with.

## 1.0.7 · Dec 21, 2026

- **Changed: AI model test results are now shared automatically.** Press Test or Find the best model, and if the model
  is on Skypane's list, its scores are sent when the test ends. There is no Share button and no second run any more.
- Voice shows a notice about this first, and sends nothing before you've seen it. You can turn sharing off on the
  notice, or any time on the Local AI page. If you had turned sharing off before, it stays off.
- What is sent: your graphics card, processor type, memory size, software versions, the models with their settings and
  scores, the time, and a random ID. Never names, rooms, your smart home devices or anything you say. Shared results
  are public and can't be taken back.
- Each model shows whether its result was shared, or is waiting to be sent. If the results server can't be reached,
  Voice tries again for up to 7 days.
- Test always uses a made-up house, so scores can be compared. Test with my house is a separate button, and that result
  is never shared.
- Fixed: a model that crashed during a test was given a score. The test now says it failed, with no score, and nothing
  is sent.
- Fixed: the AI model you use now comes back reliably after a test.

## 1.0.6 · Dec 21, 2026
- **New: guest mode.** When guest mode is on in Skypane Manager, speakers you mark as Limited only control the devices
  on your guest list, and only use what you allow for guests (timers, alarms, weather, lists, calendars, people,
  announcements, chat). Anything else gets a friendly "not in guest mode" reply. Needs Skypane Manager 3.1.102 or newer.
- **New:** the Speakers page shows which speakers are limited while guest mode is on, and the Safety page shows when
  guest mode is on.

## 1.0.5 · Dec 20, 2026

- New: when Skypane Manager runs on Docker's bridge network and its admin turns on "Phones through Docker's network
  count as home" (Skypane Manager 3.1.100 or newer), Skypane Voice treats those phones as at home, unlocking
  included. The admin accepts the risk when turning it on in Skypane Manager.
- New: while that setting is in use, the Safety page says so. If "Skypane app at home may unlock and open" is off in
  Skypane Voice, unlocking from the app stays off.

## 1.0.4 · Dec 20, 2026

- Fixed: when Skypane Voice and Skypane Manager run as two Dockers on the same server, using the server's address
  with different ports, phone chat, the AI status card and tablet app updates now work. Before, Voice refused the
  Manager's calls in that setup.
- New: in that setup the Connect page says "Skypane Manager runs on this same machine" and explains what it means.
  Every call from the Manager still needs the secret key the two share.
- Tip: to keep it stricter, give Skypane Manager its own address on your network (on Unraid: Custom: br0 with a fixed
  IP). The notice then goes away by itself.

## 1.0.3 · Dec 20, 2026

- A "yes" that speech-to-text writes with a question mark ("Yes, unlock it?") now counts. A reply that asks something
  back still refuses.
- Routine steps that unlock, open a door, gate or garage, or disarm need an "I understand the danger" tick before the
  routine can be saved. Routines saved earlier keep running as they are, and the Safety page lists every routine with
  such a step.
- Away modes are tick boxes for Skypane houses too, like Hubitat.
- If Voice can't read its settings file, changes it makes on its own now say "Done, but not saved" instead of failing
  quietly.
- The Add Echo Show page says plainly that Skypane Satellite 0.7.x pairs with its own key.
- Echo setup kit: the Echo Spot now installs Skypane's own Spot build, checks its checksum, and asks you to confirm a
  clean install first. The guide's Voice screenshots show the key-based Add.

## 1.0.2 · Dec 20, 2026

- Every page now loads its saved settings, however you open it. Safety and Cloud AI keep Save off until the settings
  have loaded, and show a Try again notice if loading fails.
- Damaged settings and key files are now kept aside, never written over. Voice runs on safe defaults and the
  Dashboard says so until you save the Safety page.
- Speakers Voice can't use are kept and listed on the Speakers page with a Remove button.
- Stricter "yes" before unlocking, opening or disarming: a reply that asks something back, or "sure" in the middle of
  a sentence, no longer counts.
- Voice checks a door or lock again before acting, so it never sends a second "open" to a door that is already open
  or moving.
- The Safety page checks your away modes against your house's real modes, and says plainly that routines skip its
  rules.
- Getting started now says to use your speaker's own wake word (most start with "Okay Nabu").
- The Echo setup guides now add each Echo with its own key, and list FreeKiosk as the optional alternative.

## 1.0.1 · Dec 20, 2026

- History now shows one row per day, newest at the top, with a total for the days shown.
- Step back and forward through your history 7 or 30 days at a time, or pick any date range.
- History remembers the range you last looked at.
- Days with nothing on them show as grayed zeros, so every day is listed.
- Download saves just the days you're looking at.
- The speaker picker marks only the speakers we've really tested (reSpeaker XVF3800 and Voice Preview Edition). The
  others say "Untested with Voice".
- New guide: Echo Show 8 (2nd gen). Voice links to it from Add a speaker. It hasn't been tested by us yet.

## 1.0.0 · Dec 20, 2026

- **Released to testers.**
- Speech start-up is more reliable, and the "speech is stuck" notice is clearer.
- Models from the catalog are checked again, to make sure they are complete and genuine, before you use or test them.
- Sharing your local AI test results is simpler: one Share switch. (Not fully live yet.)
- Updated the local AI engine, which fixes a big slowdown on NVIDIA, AMD and Intel graphics.
- Echo Spot: the mute button step no longer needs extra access on the device. Setup guides are linked from Voice.
- Adding time to a timer now tells you how much time is left.
- Rename a timer by voice (Voice's own timers for now; Skypane timers will follow).
- Voice checks in with Skypane Satellite tablets more often. Includes Skypane Satellite 0.7.1.
- "Set up again" for a speaker that was reset.
- Better logging when a speaker hears nothing.

## dev.100 · Dec 19, 2026

- More speech recognition models to choose from.
- Speech recognition can run separately from the local AI, so both stay fast.
- First step toward sharing local AI test results.

## dev.99 · Dec 19, 2026

- Updated the local AI engine.

## dev.98 · Dec 19, 2026

- One install for every graphics card (NVIDIA, AMD and Intel).

## dev.96 – dev.97 · Dec 19, 2026

- **Model catalog:** downloads are checked to make sure they are complete and genuine, top-10 lists for each kind of
  graphics card, and your own custom models.

## dev.95 · Dec 19, 2026

- New "Converted Echos" tiles for the EchoMuse Echo Dot and converted Echo Show and Spot devices.

## dev.94 · Dec 19, 2026

- The sign-in page now matches Skypane Manager.

## dev.93 · Dec 18, 2026

- The EchoMuse add-on download is now checked to make sure it is complete and genuine.

## dev.92 · Dec 18, 2026

- Setup steps for the top 10 voice speakers (12 models).

## dev.91 · Dec 18, 2026

- **New speaker setup guide** with "Is this your speaker?".
- Speakers that can't be secured are added only after you agree.

## dev.90 · Dec 18, 2026

- NVIDIA graphics card support for local AI.

## dev.89 · Dec 17, 2026

- **Encrypted link to Skypane Satellite tablets** (with Skypane Satellite 0.7.0). New tablets need a tap on Allow.

## dev.88 · Dec 15, 2026

- Repeating alarms ("every weekday").

## dev.87 · Dec 15, 2026

- "Alarm 8:30 am" now works.

## dev.86 · Dec 15, 2026

- A speaker's alarms include the alarms on its linked panel.

## dev.85 · Dec 15, 2026

- Ask about your alarms, and snooze them.

## dev.83 – dev.84 · Dec 15, 2026

- More ways of saying alarms are understood, even when misheard.

## dev.82 · Dec 15, 2026

- **Spoken alarms are real Skypane alarms**, so they show up on your Skypane panels too (needs a recent Skypane
  Manager).

## dev.81 · Dec 14, 2026

- Includes Skypane Satellite 0.6.10.

## dev.80 · Dec 14, 2026

- Includes Skypane Satellite 0.6.9.

## dev.79 · Dec 14, 2026

- **Alarms at a clock time.**
- Includes Skypane Satellite 0.6.8.

## dev.78 · Dec 14, 2026

- Requests from the phone app need the phone PIN where a device requires it.

## dev.77 · Dec 12, 2026

- The red mute light works on the Echo Show 5 (1st gen) and Echo Show 8.

## dev.76 · Dec 12, 2026

- Voice finds speakers that moved to a new network address.
- Mute button on the Echo Show 5 (1st gen).

## dev.75 · Dec 12, 2026

- Speakers can be linked to their own Skypane panel.

## dev.74 · Dec 12, 2026

- Cancel timers the way people really ask.

## dev.73 · Dec 11, 2026

- Commands said during the wake chime are no longer lost.

## dev.72 · Dec 11, 2026

- Includes Skypane Satellite 0.6.5: screen brightness can go all the way down.

## dev.71 · Dec 11, 2026

- Includes Skypane Satellite 0.6.4.

## dev.70 · Dec 10, 2026

- Includes Skypane Satellite 0.6.3: soft screen off, touch to wake.

## dev.69 · Dec 10, 2026

- The Echo Show settings on the Speakers page keep your changes.

## dev.68 · Dec 10, 2026

- Pairing Echo Shows on any home network.

## dev.66 – dev.67 · Dec 10, 2026

- Android buttons hidden on tablets, and device list refresh.

## dev.65 · Dec 9, 2026

- **Includes Skypane Satellite 0.6.0:** voice speaker and Skypane panel in one app.

## dev.64 · Dec 9, 2026

- Skypane Satellite can update itself through Voice.

## dev.63 · Dec 9, 2026

- Timers you set on an Echo show up on its linked Skypane panel.

## dev.62 · Dec 9, 2026

- Voice sets up the mute button on the Echo Show 5 (2nd gen) for you.

## dev.60 – dev.61 · Dec 8, 2026

- Fixes for adding an Echo Show over Wi-Fi.

## dev.59 · Dec 8, 2026

- **Add a converted Echo Show or Spot over Wi-Fi.** Voice installs Skypane Satellite for you.

## dev.58 · Dec 8, 2026

- If speech recognition gets stuck, Voice shows a notice so you can restart it, then uses a simpler mode for a day.

## dev.57 · Dec 4, 2026

- Speech recognition on the graphics card.
- A list of words Voice should expect to hear.
- A way to test speech recognition with a recorded clip.

## dev.56 · Dec 3, 2026

- Voice reports its AI status to Skypane's AI card.

## dev.54 – dev.55 · Dec 3, 2026

- **Cloud balance tracking** (pay as you go or monthly), a low-balance notice, and a stop at $0.

## dev.53 · Dec 3, 2026

- Usage counts, a "Who answered" card and a History page.
- A gauge that shows how much memory local AI uses, to help you pick a model size.

## dev.52 · Dec 3, 2026

- Fixed long conversations running out of room.

## dev.51 · Dec 3, 2026

- **Chat with Voice from the Skypane phone app.**

## dev.49 · Dec 1, 2026

- **New Devices page:** Use, Ask, Off or Hide for each device. All devices are shown by default.

## dev.48 · Dec 1, 2026

- **Routines:** your own phrases, steps that can ask Voice, and a choice of reply.

## dev.33 – dev.47 · Nov 26 – 29, 2026 (grouped)

- **dev.46 – dev.47:** Whisper mode tuning and a whisper sensitivity setting.
- **dev.39 – dev.44:** Whisper mode: whisper a command and the answer comes back quieter.
- **dev.37:** Better at telling your voice from a TV in the room.
- **dev.36:** Listens for speech right after the wake word.
- **dev.34 – dev.35:** Messages to the Skypane phone app, timers and lists through Skypane, asking which timer to
  cancel when there's more than one, and fixes.
- **dev.33:** Fixes for Echo Shows running our earlier voice app (a repeated reminder on screen).

## dev.12 – dev.31 · Nov 21 – 25, 2026 (grouped)

- **dev.30 – dev.31:** EchoMuse add-on built into Voice (off by default) for the Echo Dot.
- **dev.28:** Echo Show 8 added as a speaker.
- **dev.27:** First Echo Dot (2nd gen) working through EchoMuse.
- **dev.20:** Cloud AI page: Claude, ChatGPT or compatible services, keys stored encrypted, and a monthly spend limit.
- **dev.19:** A page that shows what Voice is doing, for troubleshooting.
- **dev.16:** Voice lets you know when an answer is taking a moment.
- **dev.12:** Speaker updates and "Find new speakers".

## dev.1 – dev.11 · Nov 19 – 21, 2026 (grouped)

- One Docker container.
- Owner sign-in with a setup code.
- Joins Skypane with a code.
- ESPHome speakers work with no Home Assistant (first speaker test passed).
- Three brains: built-in instant commands, local AI and cloud AI.
- Voices to choose from (dev.9).
- Voice secures the connection to a reset speaker (dev.9).
- Settings for each speaker: wake word, light, volume and follow-up time (dev.9).
- Early fixes (dev.10 – dev.11).

## 0.1 – 0.2 · before Nov 19, 2026 (grouped)

- Early experiments and planning before the 0.3.0 development builds.
