# Skypane Voice — what's new

This is the plain-words list of what each build added or fixed. Newest first.

Voice is **still under heavy development, and we are making great headway.** It is with a small group of testers
only and is not public yet. Build numbers ran from 0.3.0-dev.1 to 0.3.0-dev.100 (after earlier 0.1 and 0.2 work),
then 1.0.0.

A note on the history: exact records weren't kept for the early builds, so builds before dev.48 are **grouped** at
the bottom of this page and their dates are approximate (the date for dev.58 is approximate too). Builds not listed
had only small fixes.

---

## 1.1.17 · Jan 1, 2027

- **Whisper mode no longer keeps any sound.** Voice used to save the last few requests from speakers with this feature on, to tune it, and the page didn't say so. That has stopped, and saved files are deleted when this version starts. A backup of your server may still hold old copies.
- **Your reminder list starts with what matters.** First the ones that couldn't be delivered, then the coming ones, then the ones not done yet.
- **Old reminders end by themselves.** One that was said or shown goes away after a day. One nobody could hear or see stays for a week.
- **Clearer answers about reminders.** "Next Friday" is answered with the date, and Voice says why when it can't do one.
- **A timer that ended while Voice was off** is reported with how long ago it ended. After more than an hour, Voice stays quiet.
- **Only real locks count as locks.** A door or garage opener that has the same name as a lock you allowed can't be opened by that choice.
- **Several model downloads never fill the disk.** Voice keeps 10 GB free when more than one is waiting.
- **If your browser blocks the EchoMuse window,** Voice says so and shows a button to open it.

## 1.1.16 · Dec 31, 2026

- **Quicker answers.** There is less waiting after you've said something.
- **Fewer long waits** when speech to text runs on a graphics card. Unlocking, opening and the alarm are still double-checked.
- **The first question after a start** shouldn't take as long when the home AI runs on a graphics card.
- **Easier on small computers.** The home AI uses less memory, and speech to text is faster on small processors.
- **Find the best model starts with the best few.** Voice picks up to 4 models for your computer; the others are under "Test more".
- **Which models Skypane tested.** Each model on the Local AI page says how it did in our own test, or that we haven't tested it yet.
- **The speech test is simpler.** It shows whether speech to text works and how fast it is, without a score.

## 1.1.14 · Dec 29, 2026

- **Only one speaker answers.** When several speakers hear you, the one that hears you best answers, and the others turn off again. They may still light up or chime for a moment first.
- **You still get an answer** when that speaker didn't understand you: the next best takes over. Two people talking in two rooms normally each get their own answer.
- **Your choice.** It is on by default; turn it off on the Speakers page. The Log page shows which speaker heard you best.

## 1.1.13 · Dec 28, 2026

- **No more long talks with the TV.** When Voice doesn't understand what it hears, it asks once. If it still doesn't understand, it says so and stops listening. Say the wake word to try again. Real questions, quizzes and games still get as much time as before.
- **Easier to find out why a ring couldn't be stopped.** Voice keeps a short log around the latest rings on a reSpeaker or another ESP32 speaker. It stays on your own server, without spoken words or Wi-Fi names.

## 1.1.12 · Dec 28, 2026

- **Timers ring until you stop them,** also on a speaker without a wall panel. Up to 5 minutes, and only on the speaker you set them on.
- **Stop an alarm or timer at a reSpeaker or a Home Assistant Voice.** Say the wake word or just "Stop", or press the button. Some home-made firmware may need it twice.
- **Need more time?** On an Echo without a linked panel, say the wake word and "snooze" or "5 more minutes" while a timer rings. On a reSpeaker, say just "Snooze".
- **"Stop" in another room** no longer ends a timer that rings somewhere else.

## 1.1.11 · Dec 27, 2026

- **Fewer answers to the TV.** After a light or device command, Voice ignores talk that sounds like a TV or other people. For a general question right after a command, say the wake word again.
- **"Lights on" with the TV talking behind it is just "lights on."** Voice does the command and ignores the rest.

## 1.1.10 · Dec 27, 2026

- **Echo Dots answer more reliably.** A short command such as "turn on the lights" was sometimes ignored. Fixed.
- **Echo Dot settings in Voice.** Pick the Dot's wake word, how easily it wakes, a wake sound, interrupting an answer and noise clean-up, right on the Speakers page.
- **All other Dot settings are one press away.** "Open in EchoMuse" opens that Dot's own settings.
- **A remark is just a remark.** Saying "that's annoying" no longer changes your lights, timers or lists.

## 1.1.9 · Dec 27, 2026

- **Voice keeps listening when it asks you something.** Now also when it says more after the question. Just answer, no wake word needed. Say "cancel" to end it.
- **Set a reminder with the TV on.** Right after setting one, Voice still takes "no, 7 PM", "cancel that" and home commands, and ignores other talk in the room. For anything else, say the wake word first.

## 1.1.8 · Dec 27, 2026

- **Reminders!** Say "remind me at 5 to call Mom", "remind me in 20 minutes to check the oven" or "remind me tomorrow morning to call the dentist". At that time every speaker in the room chimes and says it.
- **A note on your panel** stays up until you tap **Done** or say "got it". It shows on the panel linked to the speaker you asked. If nobody could hear the reminder, the note changes to "Missed".
- **Remind somebody else:** "Remind Alex at 5 to take out dinner" goes to that person's phone. A reminder you ask for in the Skypane app comes on that phone only.
- **Change your mind:** "no, 7 PM", "make it Wednesday" or "cancel that". Later, ask "what are my reminders?"
- **"Remind me in 20 minutes" is a real reminder now, not a timer.** Say "set a timer" for a countdown.
- **Reminders need Skypane Manager 3.1.132 or newer.** For the note on one panel only, use 3.1.136 or newer; with an older one it shows on every panel.
- **Did a speaker ignore you?** The Log page can now show how close it came to hearing its wake word. For Echoes and tablets with Skypane Satellite. No sound and no words are kept.

## 1.1.7 · Dec 26, 2026

- **Ask Voice about itself.** Try "Who created you?", "What is Skypane?", "What can you do?" or "Are you recording me?"
- **Easter eggs!** We won't list them all, but you could start with "Open the pod bay doors."
- **Quick games:** flip a coin, roll the dice, pick a number, or play rock, paper, scissors.

## 1.1.6 · Dec 26, 2026

- **Unlock a door by voice** in a home that uses Skypane Manager. It's off until you turn it on and choose the locks and speakers on the **Safety** page. Voice asks "Are you sure?" and needs a full answer such as "Yes, unlock it". It never works from a phone that's away from home.
- **Before you update, check the Safety page.** Locks you ticked there earlier had no effect until now. From this version they can be unlocked by voice.
- **Check your routines too.** A routine you built with an unlock step runs it without asking, even when unlocking by voice is
  off. The Safety page lists these routines. To stop them, set the lock's **Unlock** to **Off** on the Devices page.
- **Fixed: "Send the list to my phone" could take several tries.** If you have more than one list, Voice asks which one, and its name is enough.
- **Answer any question Voice asks,** also one from your cloud AI. "Yes", "no" or a few words are enough.
- **If you use a cloud AI only when you ask for it:** a short answer to its own question goes to it too.

## 1.1.5 · Dec 26, 2026

- **Fixed: a plain "Yes" was refused.** When Voice asks "Are you sure?" about locking a door or switching something, "Yes" is now enough. Unlocking, opening and changing guest mode still need more, such as "Yes, unlock it", and Voice tells you so. So do turning off the alarm and changing the house mode, which work only in a home linked directly to a Hubitat hub.
- **Fixed: new installs couldn't download speech.**
- **Lists:** say several items in one sentence, and take items off. In a home linked directly to a Hubitat hub, Voice can also make a list that isn't there yet.
- **Timers and alarms:** more ways to ask, and "Cancel that" right after setting one.
- **Two requests in one sentence** work more often, and Voice tells you if it left one out.
- **"Cancel" stops Voice** right away.
- **One bigger test for AI models,** with a single score of up to 10,000.
- **Download or delete several AI models at once.**

## 1.1.4 · Dec 25, 2026

- **Model tests watch your graphics card's temperature** (AMD, NVIDIA and Intel cards that report one). If the card stays too hot, the run stops and asks you to check its fan and airflow.
- **See how hot each model gets** in the test results.
- **Test results stay after you delete a model** on Skypane's list.
- **Failed tests show in red and stay,** with the reason, until you test the model again.
- **House, Tools and Speed follow real tests:** your own, or shared ones if you haven't tested that model. Good is green, so-so is orange and poor is red.
- **See everyone's shared test results** on the Local AI page, and how many people tested each model.
- **A tip on the Devices page:** hide the devices you never use by voice.
- Fixed: "Best so far" could skip your best model.

## 1.1.3 · Dec 25, 2026

- **Fixed: Voice woke up, then missed your command.** Listening is better, most of all with a TV on. With a TV on it can still miss some commands, and now and then it may answer the TV.
- **Muting an Echo Show while it's listening** ends the turn sooner.

## 1.1.2 · Dec 24, 2026

More of what you say is now done at once, without the AI. That makes it faster, and it works with the AI turned off too.

- **All the lights:** "Turn off all the lights" is the room you're in. Add "in the whole house" for every room. Fans and blinds work the same way, and "Lock all the doors" is always the whole house.
- **Thermostats:** "Set the thermostat to 70".
- **Questions about several things:** "Are any lights on?", "Are all the doors locked?"
- **TVs and speakers:** volume, mute, pause and next song.
- **Timers:** give a timer a name, add time, pause it, or cancel all of them.
- **Improved:** Voice understands more ways to ask, also for rooms, brightness and color.
- **Words under the face:** an Echo Show or tablet that shows a face now also shows what Voice says. You can turn the words off for each screen on the Faces page. The small round Spot shows only the face.
- **"Voice orb" is now called "No face"** on the Faces page. It works as before.
- **The page updates itself:** if Voice's page is open while Voice is updated, it signs you out and loads the new version. After updating to 1.1.2, refresh the page one last time with Ctrl + F5 if it was open.
- **Speaker settings:** "Face Status" and "Face Trial" are gone from Diagnostics.
- Fixed: canceling or pausing a timer by its length or name could say there is no such timer.
- Fixed: stopping a timer that rings never stops another one that is still running.
- Fixed: "Turn off all the lights" leaves plugs for things like a freezer or a pump on.

Credit: uses material from the Home Assistant Intents project (CC BY 4.0).

## 1.1.1 · Dec 24, 2026

- **Fixed: "Speech to text stuck, restart Voice".** Voice could stop hearing everyone until it was restarted.
- **Improved listening.** The spoken voices may sound very slightly different.
- **Heaters and air conditioners just turn on.** Voice no longer asks "Are you sure?" first, and you can also turn them on
  by typing. The same goes for any other switch you marked to ask for the PIN in Skypane. Want a question for one of them?
  Set it to **Ask first** on the **Devices** page. Locks, doors, garages, gates and valves are as careful as before.
- **You choose if Voice asks before it changes the house mode** (Hubitat connected directly to Voice). The switch is on
  the **Safety** page. Leaving an away mode still follows the unlocking rules and always asks, and so does a mode change
  while the alarm is set.

## 1.1.0 · Dec 24, 2026

- **Pick a face for each screen.** The new Faces page has a tab for each Echo Show, Echo Spot and tablet. Choose one of
  20 faces, its color and, for some, its background.
- **Try it first:** every face can talk in your browser, with Voice's own voice and your own sentence.
- **Screens need a coming update of the Skypane Satellite app to show faces.** Until then they keep the orb, and your
  choice is saved.
- **The first Echo Show 5 keeps the orb for now,** because it may have too little memory.
- The realistic faces are AI-made pictures, not real people.

## 1.0.12 · Dec 24, 2026

- **Improved:** Voice understands more ways to cancel or change an alarm, such as "Change my alarm at 7 to 7:30" or
  "Cancel the alarm I just set".
- **A repeating alarm is safe when you name one day.** "Cancel my alarm in the morning" skips the next morning only.
  "Cancel my alarm on Mondays" does not change a weekday alarm; Voice tells you how to skip a day.
- **Cancelling an alarm by its time or name while it rings** ends that ring only. It stays on for its other days.
- Fixed: "Change tomorrow's alarm to 8" moved every day of a repeating alarm.
- Fixed: "Cancel my evening alarm" could pick a morning alarm.

## 1.0.11 · Dec 24, 2026

- **Improved:** Voice understands more ways to set an alarm, also together with something else: "Turn off the lights and
  wake me up at 7 AM".
- **If you leave out the time,** or Voice can't make it out, it asks and listens.
- **"Cancel" ends a ringing alarm or timer right away.**
- Fixed: Voice could say an alarm was set when it wasn't, or start a timer in its place.
- **Not possible yet:** one alarm for two separate days ("Monday and Friday"). Voice sets nothing and tells you.

## 1.0.10 · Dec 22, 2026

- Clearer help when an Echo Show or Echo Spot still has an old encryption key that must be removed.

## 1.0.9 · Dec 22, 2026

- **A timer goes off only on the device you asked,** unless you name another one or say "everywhere".
- **Ask how long is left on a timer** and you hear hours, minutes and seconds.
- **Improved:** "Set a 10-minute timer" now works right away, without the AI.
- **Your local AI can answer questions and tell stories.** If you also use a cloud AI, choose which one answers on the
  Cloud AI page.
- **One Test for each AI model.** Nothing real is switched. "Test with my house" is gone.
- **What is shared:** while sharing is on, the scores of this test are shared as before, with your hardware details,
  never your devices, rooms or names. Voice shows its updated notice before it sends a new result.
- **Find the best model** can test every model you've downloaded, or download and test all the options for your machine.
  You can stop and continue later.
- **Delete failed models** lists the models that did badly, so you can free up space.
- After the update, models show as not tested until you test them again.
- Fixed: an answer that was too long was dropped. Now only the end is left out.

## 1.0.8 · Dec 21, 2026

- **Nicknames you teach by voice** are now remembered after a restart. The Safety page lists them, says why one isn't
  used, and lets you remove them.
- **Fixed: saving the Safety page while your house isn't answering** could lose the locks and doors you picked.
- **If a saved file is damaged,** Voice now tells you what happened and what to do. Unlocking by voice then stays off
  until you turn it on again.
- **If Voice can't read its saved keys or login,** it asks for a restart.
- **The Connect page** explains why a call from the Skypane app was refused, for example when the clocks of the
  two are too far apart.
- **Guest mode:** a limited speaker says no right away to devices that aren't on the guest list. The Speakers page shows
  which speakers are limited.
- **After adding an Echo Show,** Voice tells you the wake word it starts with.

## 1.0.7 · Dec 21, 2026

- **Changed: AI model test results are now shared automatically.** Press Test or Find the best model, and if the model
  is on Skypane's list, its scores are sent when the test ends. There is no Share button any more.
- Voice shows a notice about this first, and sends nothing before you've seen it. You can turn sharing off on the
  notice, or any time on the Local AI page. If you had turned sharing off before, it stays off.
- What is sent: your graphics card, processor type, memory size, software versions, the models with their settings and
  scores, the time, and a random ID. Never names, rooms, your smart home devices or anything you say. Shared results
  are public and can't be taken back.
- Each model shows whether its result was shared, or is waiting to be sent. If it can't be sent, Voice tries again for
  up to 7 days.
- Test with my house is a separate button, and that result is never shared.
- Fixed: a model that crashed during a test was given a score. The test now says it failed, and nothing is sent.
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

- Fixed: phone chat, the AI status card and tablet app updates now work when Skypane Voice and Skypane Manager run on the
  same server.
- New: in that setup the Connect page shows a notice and explains what it means.
- Tip: to keep it stricter, give Skypane Manager its own address on your network. The notice then goes away by itself.

## 1.0.3 · Dec 20, 2026

- Improved: Voice recognizes a clear "yes" more often when it asks before unlocking.
- Routine steps that unlock, open a door, gate or garage, or disarm now need you to accept the danger before the routine
  can be saved. Routines saved earlier keep running as they are, and the Safety page lists every routine with such a
  step.
- Away modes are tick boxes for Skypane houses too, like Hubitat.
- If a change can't be saved, Voice now says "Done, but not saved" instead of failing quietly.
- Clearer help for adding an Echo Show.
- Echo setup kit: the Echo Spot now installs Skypane's own Spot build, and asks you to confirm a clean install first.

## 1.0.2 · Dec 20, 2026

- Fixed: every page now loads its saved settings, however you open it, and tells you if loading fails.
- If settings or key files are damaged, Voice keeps them, runs on safe defaults and says so on the Dashboard until you
  save the Safety page.
- Speakers Voice can't use are listed on the Speakers page with a Remove button.
- Stricter check of your "yes" before unlocking, opening or disarming.
- Improved: safer handling of a door that is already open or moving.
- The Safety page checks your away modes against your house's real modes, and says plainly that routines skip its
  rules.
- Getting started now says to use your speaker's own wake word (most start with "Okay Nabu").
- Updated Echo setup guides, with FreeKiosk as the optional alternative.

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
- Models from the catalog are checked again before you use or test them, to make sure they are complete and genuine.
- Sharing your local AI test results is simpler: one Share switch. (Not fully live yet.)
- Fixed: a big slowdown of the local AI on NVIDIA, AMD and Intel graphics.
- Echo Spot: the mute button is easier to set up. Setup guides are linked from Voice.
- Adding time to a timer now tells you how much time is left.
- Rename a timer by voice (Voice's own timers for now; Skypane timers will follow).
- Improved the link with Skypane Satellite tablets. Includes Skypane Satellite 0.7.1.
- "Set up again" for a speaker that was reset.
- Easier troubleshooting when a speaker hears nothing.

## dev.100 · Dec 19, 2026

- More speech recognition models to choose from.
- Improved: speech recognition and the local AI both stay fast.
- First step toward sharing local AI test results.

## dev.99 · Dec 19, 2026

- Improved the local AI.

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

- Improved: Voice understands more ways to ask for alarms.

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

- Fixed: commands said right after the wake word could be lost.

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

- If speech recognition gets stuck, Voice shows a notice so you can restart it.

## dev.57 · Dec 4, 2026

- Speech recognition can use the graphics card.
- Add your own words, so Voice hears them better.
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

- **dev.46 – dev.47:** Improved whisper mode, with a whisper sensitivity setting.
- **dev.39 – dev.44:** Whisper mode: whisper a command and the answer comes back quieter.
- **dev.37:** Improved listening with a TV in the room.
- **dev.36:** Improved listening right after the wake word.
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
