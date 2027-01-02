# Skypane Voice - features

[Back to the Voice page](README.md)

What Skypane Voice can do as of version 1.1.17 (January 1, 2027).

Skypane Voice adds private voice control to a Skypane home. It runs as one Docker container on your own computer, turns speech into text and back at home, and controls your Hubitat devices through Skypane or directly, with no Home Assistant and no extra hub. Voice is still with a small group of testers and has no public download yet; this page lists what is in the product today.

## At a glance

- **Talk to your home** - Turn things on and off, set levels and colors, lock up, and ask how things are, using the devices you already have.
- **Speech stays at home** - Hearing and talking for your speakers run on your own machine, so the sound a speaker hears is never sent to the internet. Your words go to a cloud AI only if you turn one on.
- **Three brains** - Basic AI answers everyday requests instantly and free, an optional Local AI runs on your own hardware, and an optional paid Cloud AI works within limits you set.
- **Timers and alarms** - Set them by voice; in a Skypane home they show on your wall panels too.
- **Lists, weather, calendar and time** - Add to a list, send it to your phone, and ask what is coming up.
- **Routines** - Your own phrases that run a set of steps.
- **Careful with locks and doors** - Unlocking and opening by voice are off until you turn them on, and then Voice asks "Are you sure?" first.
- **Many speakers** - ESPHome voice speakers work directly, and converted Echo Show, Echo Spot and Echo Dot speakers get a guided setup.
- **Speaker and wall panel in one** - Skypane Satellite turns a converted Echo Show or Echo Spot into both.
- **Voice in the Skypane phone app** - Chosen people can type or talk to Voice at home and away.
- **Guest mode** - While guests stay, the speakers you choose keep to the guest devices.
- **See what happened** - The Dashboard and Log show what was asked and answered in words only, never audio, and History keeps daily counts.

## Getting started

- **One container** - Voice installs as a single Docker container; speech, the local AI and the add-ons all run inside it.
- **Create login** - On first start you make the owner login with a one-time setup code from Voice's log, a user name and a password of at least 8 characters.
- **Getting started** - The Dashboard shows five steps (create your login, download speech, connect your house, add a speaker, say the wake word), with Open buttons on the steps that have a page, until everything works.
- **Download speech** - One download of about 550 MB puts the hearing and talking models on your machine.
- **Sign in and Sign out** - The owner pages need your user name and password, and the sign-in ends by itself a while after you close the page.
- **Change password** - The Account page changes your password with a strength meter and signs out your other browsers and phones.
- **Forgot your password?** - The sign-in and Account pages show how to reset the login on your server; speakers, voices and settings are kept.
- **Updates keep your setup** - Your login, speakers, voices and settings stay in place when Voice is updated.

## The owner pages

- **Sidebar** - Pages are grouped under Main (Dashboard, Try it, Lists, Log, History) and Setup (Connect, Speech, Speakers, Routines, Local AI, Cloud AI, Devices, Safety, Add-ons, Account); Lists is hidden while Voice is linked to Skypane, because Skypane keeps the lists then, and "Pin the sidebar" keeps the menu open.
- **Tabs** - Tabs above each page jump to the other pages of the same group, and the top bar shows where you are.
- **Phone layout** - On a narrow screen the sidebar becomes a page list and bottom tabs.
- **Health pills** - House, Speech and Speakers pills in the top bar show whether each is working, and a click opens the page that needs attention.
- **Themes** - Light, Dark and Skypane night, remembered per browser.
- **Connection banner** - If a page can't reach Voice it says "Can't reach Skypane Voice. Trying again...", keeps retrying, and tells you what time the shown data is from.
- **Newer options** - A dot in the menu and a line such as "2 newer options for your NVIDIA card" appear when newer speech or AI models fit your machine.
- **Save notices** - If a change could not be saved, the page says which one and the Dashboard lists it.
- **Settings check** - If Voice ever can't read its saved settings, the Dashboard tells you, and unlocking by voice stays off until you save the Safety page again. You may need to set your other choices again.
- **Faces** - Pick one of 20 talking faces for each Echo Show, Echo Spot and tablet, and try it in your browser; screens keep the orb until a coming Skypane Satellite update, and the Echo Show 5 (1st gen) keeps the orb for now even then.
- **Words under the face** - An Echo Show or tablet that shows a face also shows what Voice says, "Listening…" and "Thinking…"; you can turn the words off for each screen.

## Dashboard

- **House, Speakers, Brain** - Three tiles show the house connection and device count, how many speakers are online, and the brain in use (Basic AI, or Basic AI plus a local model) with the voice Voice speaks in.
- **Who answered** - A chart for Today, 7 days or 30 days shows how many requests went to Basic AI, Local AI, Cloud AI or "Nothing to do", with a link to History.
- **Warnings with a button** - A low cloud balance shows "Open Cloud AI", and a local AI that often runs out of memory shows "Make it bigger".
- **Recent** - The latest requests with When, Where, You said, It said and By.
- **Speech notices** - The Dashboard tells you when hearing had a problem and whether it recovered.

## Connect your house

- **One connection at a time** - Voice links to Skypane, or directly to a Hubitat hub.
- **Join Skypane with a code** - Type Skypane's address, Voice shows a code, and you enter it in Skypane Manager under Skypane Voice and press Accept.
- **You choose the devices** - Skypane Manager decides which devices Voice may use.
- **Connect Hubitat** - Voice shows a short code to type in on your hub, and it never asks for your hub's login; "Advanced: connect by hand" and "Test again" are there if you need them.
- **Hub status** - With a Hubitat link the Connect page shows the hub's devices and rooms, the house mode, the Safety Monitor state, what the hub allows, the phones picked for lists and when the hub last sent a change.
- **Switch with a review** - Changing from one link to the other asks "Switch?" first, turns unlocking and disarming by voice off, and lists what to check afterward.
- **Disconnect** - One button makes Voice forget the house.
- **Same machine** - When Skypane Manager and Voice run on the same server, the Connect page says "Skypane Manager runs on this same machine." and explains what that means.
- **Speakers shared with Skypane** - Voice tells Skypane each speaker's name and room and whether it has a screen.
- **AI status card** - Skypane Manager's AI status card can show Voice's local model, the cloud service, the money left and this month's spend.
- **Use this voice for Hubitat announcements** - In a home linked directly to Hubitat, your hub can speak its announcements in the voice you picked, using its own key (Show, Copy, New key).
- **Weather source** - In a home linked directly to Hubitat you pick Off, a weather device from your hub, or the Open-Meteo internet weather service (with an "I agree" tick and a town search), and Fahrenheit or Celsius.

## Speech: hearing and voices

- **Hearing (speech to text)** - What a speaker hears is turned into text on your own machine, with or without a graphics card.
- **More speech models** - Other speech models can be downloaded and chosen with Use; a download never switches by itself.
- **Recommended for your machine** - The list shows what fits your card or processor, with one model marked Recommended.
- **Speech runs on** - Choose automatic, the same card as the local AI, the processor only, or a named card; when speech and the local AI want the same card, you choose which one goes first.
- **Words to expect** - Add your own words and names ("Add a word or name") to help Voice hear them better, and turn this help on or off with a switch.
- **Clip test** - "Keep the audio of requests Voice didn't understand" is off until you turn it on; it keeps some of those requests for up to 7 days on your machine, and where your graphics card allows it you can compare how well two speech choices hear them. Only the signed-in owner can play them, whispers and answers to "Are you sure?" are never kept, and turning it off deletes them all.
- **Your voices** - Pick the voice Voice speaks with, press "Hear it" to try one, or delete one.
- **Get more voices** - Browse the free published Piper voices by language and name, download them, and "Refresh the list".
- **Import your own voice: From Hugging Face** - Search shared voices, play a sample, try one for a while with "Say it", and "Keep this voice" after agreeing to its terms.
- **Import your own voice: From files** - Upload a Piper voice file and its settings file after agreeing to the terms.

## Speakers

- **Direct to the speaker** - Voice works directly with ESPHome voice speakers; no Home Assistant is needed.
- **Speakers list** - Each speaker shows its name, room, status and when it was last heard, with Settings, Rename and Remove, and small labels such as "Echo Dot", "Update" or "not encrypted".
- **Room** - Each speaker gets a room from your house's rooms, so "the lights" means the lights where you are.
- **Set up a new speaker** - A guide asks "Which speaker is it?" (Ready-made speakers, Boards you build into a speaker, Converted Echos) and "Where is your speaker now?", then shows the right steps, the maker's installer and "All speaker guides".
- **Find new speakers** - Searches your home network and lists new speakers, blank boards, ones already added and speakers that belong to another system.
- **Add by address** - Enter the speaker's address, a name and a room, with "Test (optional)", "Add speaker", and an Advanced fold for firmware you built yourself.
- **"Is this your speaker?"** - Before adding, Voice shows what answered at the address (name, model, firmware) and asks "Yes, add it" or "No, that's not it".
- **Only one speaker answers** - When several speakers hear you, the one that hears you best answers and the others turn off again; a switch on the Speakers page, on by default.
- **Encrypted links** - Voice sets up encryption for each speaker that supports it, so you normally don't type a key.
- **Speakers without encryption** - A few speakers can't be secured this way; Voice tells you and adds one only after you tick "Allow without encryption for this speaker".
- **Use encryption** - A Skypane Satellite speaker that isn't encrypted yet gets a button for it, and keeps its name, room and settings.
- **Found again** - When a speaker gets a new address on your network, Voice keeps using it.
- **Set up again** - If a speaker was reset or swapped for another one, Voice tells you and offers "Set up again" (for an Echo Show or Spot, remove it and add it again).
- **Nothing lost** - Saved speakers that can't be used are listed in their own card with Remove, and the page tells you if the saved list has a problem.

## Speaker settings

- **Wake word** - Pick the wake word a speaker listens for from the ones it offers; most start with "Okay Nabu" and some speakers can't change it from Voice.
- **Keep listening after answering** - The speaker can listen again for a few seconds after an answer, so you can follow up without the wake word. When Voice asks you a question, it always listens for your answer; if it keeps not understanding, it says so and stops.
- **Say when it's thinking** - The speaker says a short notice such as "Let me think." when an answer takes a moment, with "Test the notice" to hear it.
- **Quieter answer when I whisper (in testing)** - A whispered request gets a quieter answer, and you can adjust how quiet and how sensitive it is; quiet whispers may still be missed. Answer "Are you sure?" out loud, because a whispered answer may not count; that question is always asked at normal volume. No sound is kept for this.
- **The speaker's own controls** - Volume, mute, lights and other switches the speaker reports are shown in groups (Controls, Settings, Advanced for tinkerers, Diagnostics) while it is online.
- **Firmware** - "Check for updates" asks the speaker to get its maker's firmware; Voice never installs anything on its own, and this is not offered for speakers without encryption.
- **Sounds and announcements** - Voice plays timer and alarm sounds and spoken announcements on the speaker.

## Echo Show and Echo Spot

- **Add an Echo Show or Echo Spot (LineageOS)** - A guided setup over Wi-Fi for an Echo already converted to LineageOS.
- **Installs Skypane Satellite** - The setup puts the Skypane Satellite app on the Echo and adds it as a speaker with an encrypted link.
- **Model check** - Made for the Echo Show 8 (1st gen), Echo Show 5 (1st and 2nd gen) and Echo Spot (2017); for anything else Voice warns and asks before installing.
- **Panel app on this Show** - Choose "Skypane panel, built into Skypane Satellite" (the default), FreeKiosk, or None.
- **Mute button** - The setup gets the mute button working on the Show 5 (both generations) and the Echo Spot; the Show 5 may need one Android setting turned on first, and Voice tells you.
- **Red mute light** - On the Show 5 (1st gen) and Show 8 the red light follows mute; where it can't, the app shows a red ring on screen.
- **Android buttons** - Hidden (swipe gestures) keeps Android's buttons off the panel, and Shown brings them back.
- **Safe when done** - The setup switches off the Echo's setup access again unless you untick it.
- **Upkeep** - Update or reinstall Skypane Satellite, switch the panel, or pair again.
- **Plain problem messages** - Each problem has its own text, with "Try again" and "Start over".
- **Guides** - The Speakers page links step-by-step guides for the Echo Spot, the Show 5 (1st and 2nd gen) and the Show 8 (1st gen).

## Skypane Satellite

- **Speaker and panel in one app** - Skypane Satellite makes a converted Echo Show or Echo Spot a Voice speaker and a Skypane wall panel at once.
- **Wake words on the device** - "Okay Nabu" by default, or "Alexa", "Hey Jarvis" or "Hey Mycroft", two at once if you like, plus your own wake word files and your choice of wake, timer and error sounds.
- **Encrypted link only** - The app accepts only an encrypted link to Voice.
- **Finds Skypane by itself** - The tablet looks for Skypane on your home network ("Found Skypane", then "Tap to connect this tablet.") or takes a typed address, and the pairing is approved in Skypane Manager.
- **Always back to the panel** - The Skypane panel is the tablet's home screen with Android's bars hidden, and the app's settings have "Back to panel".
- **Screen care** - Brightness is set by you or adjusts to the room's light, and "Wake when someone walks up" can use the tablet's front camera to wake the screen; no picture from the camera is stored or sent.
- **Reconnects by itself** - If Skypane can't be reached the tablet tells you, and brings the panel back when it can.
- **Updates through Skypane** - The tablet gets newer versions of the app through Skypane Manager.
- **Tablet controls** - The panel's Settings has a Tablet tab (brightness, motion wake, restart the app, and Wi-Fi, Android and Satellite settings), and Skypane Manager can restart the app, start an update, open Android or Satellite settings and show the pairing code again; Skypane also sets the tablet's volume and speaks its announcements through it.

## Echo Dot (EchoMuse add-on)

- **Turn on Echo Dot support** - The Add-ons page downloads EchoMuse (about 160 MB) and runs it inside Voice, so an Echo Dot (2nd gen) becomes a Voice speaker with no Home Assistant and no Amazon account (the page also names the Echo (2nd gen), which we have not tested); the page tells you which two ports to add to the container.
- **Set up an Echo Dot** - Four steps: unlock the Dot, let Chrome use USB, "Open the setup wizard", then "Approve and add to Speakers" with a name and room.
- **Echo Dots list** - The Dots EchoMuse sees are listed for you to approve or ignore.
- **Wake word settings** - Pick the Dot's wake word, how easily it wakes, a wake sound, whether you can interrupt an answer, and noise clean-up, for that Dot only.
- **Open in EchoMuse** - Opens that Dot's own page in EchoMuse, for every other setting.
- **Ring** - Pick the ring's look (Standard, Airy, Malevolent, Pride or Custom with your own listening and thinking colors), "Show the volume arc", and "Identify (30 s)" to flash the ring of one Dot.
- **Dot updates** - "Check for Dot updates" and "Install newest" put the newest Dot firmware or emOS from EchoMuse on a Dot after a question.
- **Set up a Dot again or repair one** - Written steps for a Dot that moved, lost its Wi-Fi or will not connect.
- **EchoMuse upkeep** - "Check for EchoMuse updates", "Go back" to the previous version, "Load a package file" or "Use inbox" when offline, "Remove downloaded files", "Reset sign-in" and "Delete EchoMuse's data".
- **EchoMuse's dashboard and expert tools** - A link opens EchoMuse's own dashboard already signed in, and its Dot terminal, SSH keys and uploads stay off until you turn them on with your Voice password.
- **Add an EchoMuse Echo Dot** - A Dot run by a separate EchoMuse controller can be added with "Find my Dot" or "Type its address".

## What you can say

- **On and off** - "Turn on the kitchen light" switches a named device, "lights off" switches the lights in the speaker's own room, and "turn off all the lights in the whole house" does every room.
- **Levels** - "Set the lamp to 40 percent" sets brightness, and the same works for shade position, fan speed and speaker volume.
- **Colors** - Name a color for a light that supports it, from red, blue or purple to warm white, cool white, daylight and soft white.
- **Lock and close** - Locking a door or closing a garage door happens right away, unless you set that device to "Ask first".
- **Unlock and open** - Off until you allow it on the Safety page (see Safety).
- **Thermostats, fans, shades and media** - "Set the thermostat to 70", "close the blinds in the bedroom", "volume up", "mute the TV", "pause" and "next song" work right away without an AI, on a device that offers the command; a Local or Cloud AI helps with less common wordings.
- **Ask about a device** - "Is the garage door open?", "are any lights on?" and "what's the temperature in the bedroom?" are answered from the house's current state.
- **Ask about earlier** - "How long has the oven been on?", "did I leave the iron on?" and "when was the front door opened?" are answered from the changes Voice has seen since it last started.
- **It, them, here** - After talking about a device you can say "turn it off", and "here" means the speaker's own room.
- **Everyday words** - Common other names, such as "TV" and "television" or "fridge" and "refrigerator", find the same device.
- **"Which one?"** - When several devices match, Voice asks and waits for your answer.
- **"Did you mean ...?"** - When Voice is unsure of a name it asks first.
- **Tells you if it didn't work** - Voice says so when a device didn't do what you asked, or when it isn't sure.
- **Stop** - "Stop", "never mind", "cancel", "no thanks" or "that's all" end the conversation, and also stop a ringing timer or a running routine.
- **Teaching nicknames by voice (in testing)** - On speakers you choose on the Safety page, say "pot lights means the kitchen recessed lights" and Voice remembers it once you agree; the Safety page lists the names and lets you remove them, and locks, doors and the alarm can't be given a nickname.

## Timers and alarms

- **Start a timer** - "Set a pizza timer for 10 minutes" starts a timer with an optional name, up to 24 hours long.
- **On a wall panel** - In a Skypane home, "set a timer for 5 minutes on the kitchen panel" puts it on that panel; with several panels Voice uses the one in the speaker's room or asks "Which panel?".
- **Shown on the linked panel** - A timer set on a speaker that is linked to a wall panel in Skypane Manager shows as a countdown on that panel, where it can be stopped, paused or given more time.
- **Manage timers** - Cancel a timer, pause and resume it, add time, or ask how long is left (in hours, minutes and seconds).
- **Where it goes off** - Only on the device you asked, unless you name another one or say "everywhere".
- **Stop the ringing** - A timer rings for up to 5 minutes on the speaker it was set on. Say "stop" or "ok thanks" there and it goes quiet; on a reSpeaker or Home Assistant Voice the wake word, "Stop" or the button does it.
- **Rename a timer (in testing)** - Works for timers Voice keeps itself, not for timers kept by Skypane.
- **Set an alarm** - "Set an alarm for 7 am", "wake me up at 6 tomorrow" or "every weekday at 7", with an optional name.
- **Real Skypane alarms** - An alarm set by voice shows on the panel's Alarms screen with Stop and Snooze.
- **Manage alarms** - Ask what alarms you have or when the next one is, and cancel, turn off or on, skip or move one; "delete all my alarms" asks first.
- **Rings on the speaker** - The alarm plays its tone on its speaker, can start quiet and get louder, and stops by itself after a while; a converted Echo Show that is also a panel rings it on the panel.
- **Snooze or stop** - While it rings say "snooze", "snooze for 10 minutes", "I'm up" or "stop".
- **Rings even if Skypane Manager is down** - Your alarms still go off when Voice can't reach Skypane Manager.
- **In a home linked directly to Hubitat** - Voice keeps the timers itself and rings them on the speaker they were set on until someone stops them there or presses "Stop ringing" on the Dashboard or Lists page; alarms there are one-time and up to 24 hours ahead.

## Reminders

- **Set one** - "Remind me at 5 to call Mom", "in 20 minutes" or "tomorrow morning". Every speaker in the room chimes and says it at that time.
- **A note on the panel** - The panel linked to the speaker you asked shows a note until you tap Done or say "got it".
- **Missed** - If nobody could hear it, the note changes to "Missed".
- **For somebody else** - "Remind Alex at 5 to take out dinner" goes to that person's phone.
- **From your phone** - A reminder you ask for in the Skypane app comes on that phone only.
- **Change, list or cancel** - "No, 7 PM", "what are my reminders?" or "cancel the reminder about Mom". A reminder you heard but never cleared goes away after a day.
- **Works without an AI** - Reminders need Skypane Manager. Daily and weekly reminders aren't there yet.

## Lists, weather, calendar and time

- **Add to a list** - "Add milk to the shopping list" adds it, with an amount if you say one ("a dozen eggs").
- **Hear or tick off a list** - Reading a list out or ticking an item off is done by the Local or Cloud AI.
- **Send a list to the phone** - "Send the shopping list to my phone" sends it to the phones picked under "Send lists to" in Skypane Manager (in a home linked directly to Hubitat, the phones picked on the hub), or only to your own phone when you ask from the app. With several lists, Voice asks which one.
- **Skypane's lists** - In a Skypane home Voice uses the household lists kept in Skypane, where new lists are made.
- **Voice's own lists** - In a home linked directly to Hubitat, Voice keeps the lists itself: say "make a garden list", or use the Lists page (New list, add items with a quantity, tick, Clear ticked, Send to phones, Rename list, Delete list).
- **Weather** - Ask about the weather and your Local or Cloud AI answers from Skypane's forecast, or from the weather source you picked on the Connect page.
- **Calendar** - In a Skypane home, ask what is on the calendar; your Local or Cloud AI answers.
- **Time and date** - Ask the time or the date; this is always answered.

## Questions and the three brains

- **Basic AI (instant, free)** - Built in; it handles everyday requests right away on your own machine with no internet.
- **Local AI (optional)** - A smarter brain on your own machine for requests Basic AI doesn't handle.
- **Cloud AI (optional, paid)** - Harder requests can go to the cloud service you chose, if you allow it.
- **General questions and chat** - Questions that are not about the house, stories, poems and jokes are answered by your Local AI or your Cloud AI; with both, you choose which one on the Cloud AI page.
- **Answer any question** - When Voice asks you something, "yes", "no", a name or a few words are enough.
- **About itself, and some fun** - Ask "Who created you?" or "What can you do?", flip a coin, roll the dice, or go looking for easter eggs.
- **Ask for the cloud** - Start with "Ask Claude ..." or "Ask ChatGPT ..." to send one question to the cloud, or "think hard ..." to use its stronger model.
- **Honest answers** - Voice is built not to say it did something when it didn't.
- **Protected from outside text** - Voice is built so that words in a calendar, a list or a name can't make it unlock, open or disarm anything. After reading one out, it may ask you to say an unlock request again.

## Local AI

- **This machine** - Shows the processor, memory and graphics cards Voice found, with "Scan again" and advice when a card can't be used.
- **Run on** - Choose automatic, a graphics card (NVIDIA, AMD or Intel) or the processor alone.
- **Recommended for your hardware** - A list of models with fit labels such as "Fits", "Works, but slower" and "Won't fit", and one marked Recommended.
- **Download** - A download is checked when it arrives, can continue after a dropped connection, and can be stopped.
- **Use and Turn off** - Use starts the model inside Voice on your own machine, and Turn off stops it at any time; it recovers by itself from most problems.
- **Test** - One test for each model shows how well it does with house requests, questions and stories; nothing real in your home is switched.
- **Find the best model for this machine** - Tests every model you've downloaded, or downloads and tests the best few for your machine (or as many as you tick), one after another, and ranks them; you can stop and continue later, and Voice keeps working with Basic AI.
- **Tested by Skypane** - Each model says how it did in our own test, or that we have not tested it yet.
- **Heat check during tests** - "Find the best model" keeps an eye on your graphics card's temperature, on AMD, NVIDIA and Intel cards that report one, and each result shows how hot the card got.
- **Results that stay** - Results are kept after you delete a model on Skypane's list, and a failed test stays in red with the reason until you test again.
- **House, Tools and Speed** - Ratings follow real tests, your own or shared ones: green is good, orange is so-so and red is poor.
- **Delete failed models** - Lists the models that did badly, so you can free up space.
- **Memory** - Pick how much the local AI can keep in mind.
- **Your other models** - Model files already on your machine are listed with size, fit and test result, and a downloaded model can be deleted when it is not in use.
- **Install a model not listed** - Behind your owner password, paste a model's Hugging Face page and accept a warning; you do this at your own risk.
- **Share my test results** - On unless you turn it off, and nothing is sent before Voice has shown you its notice; when a test of a model on Skypane's list ends, the scores are published together with your graphics card, driver, processor and memory details, software versions, the model, and a random id that links this Voice's results to each other but not to a person. Your devices, rooms and names are never included.
- **Also test speech** - Ticked unless you clear it, this adds speech numbers to a shared result.
- **See what was sent** - The latest results you shared can be read and copied.
- **Shared test results** - See everyone's shared results as green, orange or red, with how many people tested each model; Details shows the numbers.
- **Check for newer options** - The model list is refreshed about once a day and on this button; it still works offline, with the options Voice already has.
- **Technical details** - A fold-out with the local AI's own last messages when something goes wrong.

## Cloud AI

- **Cloud service** - Choose None, Claude, ChatGPT or Other service (OpenRouter, Google Gemini, Groq or Mistral), using your own account.
- **API key** - Save key, Remove key and Test; the key is kept encrypted and never shown again.
- **Everyday model and For hard questions** - One model for normal requests and a stronger one for hard questions or when you say "think hard".
- **Monthly limit** - "Stop at" sets a dollar limit per month with this month's estimated spend; at the limit Voice says it can only help with the house until the 1st.
- **What may go to the cloud** - Pick one of three choices, plus a separate tick for "Lists, timers and calendar may go to the cloud":
  - your words, plus the room's devices only when needed
  - questions only (no device information, and the cloud can't control anything)
  - only when you ask for it ("Ask Claude ...", "think hard ...")
- **Agreement** - The cloud is used only after you tick "I agree", which spells out who receives what and is asked again when the service or what is sent changes.
- **Balance** - Track your cloud credit as Off, Pay as you go, Monthly allowance or OpenRouter (read automatically), with "Warn me at", "I added credit", "Correct the balance" and "Check now"; the cloud stops at $0.
- **Low-balance notice** - When the balance reaches your line, the Dashboard says so and, in a Skypane home, Skypane sends a notice.
- **Prices** - A table of prices per million tokens that you can type yourself or fill with "Check prices (OpenRouter)".

## Routines

- **When you say** - Pick a ready-made phrase or type your own, and say it by itself to run the routine.
- **Or if you say** - Other wordings can start the same routine.
- **Works on** - "Every speaker" or "Only these speakers", so the same phrase can do something else in another room.
- **Do this** - Steps run in order: "+ Say", "+ Device", "+ Ask Voice" and "+ Wait", each with move up, move down and remove.
- **When it has nothing to say** - Choose "Confirmation tone", Say "OK." or "Nothing".
- **Routine list** - Every routine shows its phrase, variations and steps, with an on/off switch, Edit and Delete.
- **Test** - Shows step by step what the routine would do as if a chosen speaker heard it; nothing is sent to the house.
- **Run now** - Really runs the routine from the page after a question, and never takes the house out of an away mode.
- **Runs without asking** - Routines you build run their steps without asking, and the Devices page decides what they may touch: a device set to Use runs, while Ask first, Off and hidden devices are skipped.
- **Warning for risky steps** - Voice warns you, and you must agree, before you save a step that unlocks, opens or disarms; there is also a limit on how often such steps run.
- **Made only on the page** - Nobody can add or change a routine by voice.
- **From the phone app** - At home, typing a routine's phrase in the app runs its ordinary device steps; steps that need a yes and speaker-only steps are skipped, and Voice tells you.

## Devices

- **Use, Ask first, Off, Hide** - For each device choose: use it, ask "Are you sure?" first, know it but never control it, or act as if it is not there.
- **Two choices for locks and doors** - A device that can unlock or open has one choice for "Close and the rest" and a separate one for "Unlock, open and other protected".
- **Find devices** - Search by name and filter by room or kind, or show only changed or hidden devices.
- **Set all shown to..** - Sets every device on screen to Use, Ask first or Hide after a question.
- **Refresh list** - Reads the devices from the house again and says how many are new or gone.
- **Reset everything** - Puts all changed devices back to Use after a question.

## Safety

These rules cover what people ask for by voice or in the app. Routines you build yourself follow the Devices page instead (see Routines).

- **Allow unlocking and opening by voice** - The main switch, off by default; while it is off a spoken request never unlocks a lock or opens a garage door, gate, door, window or valve.
- **Only what you tick** - "Locks that may be unlocked" and "Garage doors, gates, doors, windows and valves that may be opened" list the only devices voice may unlock or open.
- **Speakers that may do it** - Only the speakers you tick may be asked to unlock or open.
- **"Are you sure?"** - A plain "yes" is enough for locking and switching; for unlocking, opening and changing guest mode, say what you want along with it, such as "Yes, unlock it". The same goes for turning off the alarm and changing the house mode, which work only in a home linked directly to a Hubitat hub.
- **At most, per hour** - A limit you can change on how often voice may unlock or open; the Safety page shows the number.
- **Away modes** - Choose the house modes that count as away; a spoken request never unlocks or opens in them.
- **Careful listening** - If Voice isn't sure it heard you right, it asks you to say it again before it unlocks or opens anything.
- **Already open or locked** - Voice tells you when a door is already the way you want it.
- **Routines that unlock, open or disarm** - A read-only list of every such routine step, each with "Open routine".
- **One Save** - The page has one Save button with an "Unsaved changes" hint.

## House mode and alarm

These work only in a home linked directly to a Hubitat hub. In a Skypane home, the alarm is never disarmed by voice.

- **Change the house mode** - "Set the house to night" changes the hub's mode; a switch on the Safety page decides if Voice asks first. Leaving an away mode follows the unlock rules and always asks, and so does a change while the alarm is set.
- **Arm the alarm** - "Arm the alarm", "arm the alarm for the night" or "set the alarm to away" arm your hub's Safety Monitor.
- **Allow disarming by voice** - Off by default; when on, it works only from the speakers you choose, after "Are you sure?", and only so many times an hour.
- **No unlocking while armed** - A spoken request to unlock or open is refused while the alarm is armed away or night, or when Voice can't tell.
- **What your hub allows** - The Safety page shows the hub's own switches, and anything they do not allow can't be done by voice.
- **Treat as protected** - Tick a device that opens something but does not look like it, and Voice handles it like a garage door.
- **House mode in a routine** - A routine can set the house mode when the hub allows it; leaving an away mode needs the tick "Allow this step to take the house out of away".

## Skypane phone app

- **Chat from the Skypane app** - People chosen in Skypane Manager can type or talk to Voice in the app, at home and away, and one switch on the Safety page turns every app request off.
- **Away from home** - From a phone that is away Voice never unlocks, never opens garages, gates, doors, windows or valves, never touches cameras and never disarms.
- **Skypane app at home may unlock and open** - Off by default; when on, the app at home follows the same rules as a ticked speaker and needs a yes in the chat.
- **House network (optional)** - Fill in your home network for an extra check before Voice unlocks from the app.
- **Phone PIN devices** - For a device marked "Phone PIN required" in Skypane Manager, the app first asks for the phone's own fingerprint, face or screen lock before Voice acts, so the phone must have a screen lock set.
- **Guest mode from the app** - Skypane's guest mode switches can be turned on or off from the app, even away, after a yes in the chat.
- **"Which room?"** - The app has no room, so when a request needs one Voice asks, and it never acts on the whole house instead.
- **Fair-use limits** - Limits per phone and per person keep one app from flooding Voice.
- **Phones through Docker's network** - When Skypane Manager's admin has turned on "Phones through Docker's network count as home", Voice treats those phones as at home and the Safety page says so.
- **The phone's own hearing** - The app uses the phone's own speech to text (part of Android, not of Voice), so Voice only gets the words; Voice does the understanding and the answer.

## Guest mode

- **Limited speakers** - While guest mode is on in Skypane, a speaker marked Limited in Skypane Manager can only use the devices on the guest list.
- **Guest features** - Skypane Manager's checklist decides what else a Limited speaker may do: timers, alarms and weather unless you untick them, and lists, calendars, reminders and chat only if you tick them.
- **Refusal words** - A refused request gets Skypane's own words, by default "That isn't available in guest mode."
- **Always works** - Stop, "never mind", stopping or snoozing a ringing alarm or timer, and the time and date.
- **Never for a guest** - A Limited speaker cannot run a routine or teach a nickname.
- **Shown on the pages** - The speaker's row says "Limited while guest mode is on (set in Skypane Manager)", the Safety page shows a guest mode line while it is on, and the Log marks a refused request "Not in guest mode".

## Try it, Log and History

- **Try it** - Type what you would say, pick the room it is "as if said in" and press Ask; "What happened" shows the answer and the details, and four sample phrases fill the box for you.
- **Practice mode** - While on, Voice only says what it would do; locks and doors can never be unlocked from Try it, only from a real speaker or the app.
- **Log** - Recent requests step by step with times (what was heard, which brain answered, the reply), kept up to 7 days, with addresses, links and keys masked.
- **Log filters** - Filter by speaker, by brain (Basic AI, Local AI, Cloud AI, Problems only, Typed on Try it) or by words, while new entries wait behind a "new: show" button so the page doesn't jump.
- **Possible wake word tries** - For Echoes and tablets with Skypane Satellite, see how close a speaker came to hearing its wake word. No sound and no words are kept.
- **Wake words with no speech** - A line under the log shows how often each speaker woke up and heard nothing after it.
- **Download and Clear** - Download saves the log as a text file, and Clear removes it together with the Dashboard's Recent list.
- **History** - Requests per day by who answered for up to 90 days (7, 30 or 90 days, Previous and Next, or two dates), with Requests, Basic, Local, Cloud, Ran out and Cloud cost; only counts and costs are kept.
- **Download these days (CSV)** - Saves the days on screen as a spreadsheet file, and "Clear history" deletes the kept counts.

## Privacy: what stays home and what goes online

- **Stays home** - Hearing, talking, Basic AI and the Local AI all run on your machine, and the Log and History are kept there in words and numbers, never audio; audio is kept only by the Clip test, at home, and only if you turn it on.
- **Keys and passwords** - Cloud keys and the house link key are stored encrypted, and your password itself is never stored.
- **Goes online** - Voice uses the internet only for:
  - downloads (speech, voices, AI models, the Echo Dot add-on)
  - a daily check for the newest model list and the shared test results summary
  - the voices list and Hugging Face searches when you look for voices or an unlisted model
  - the Echo Dot add-on's daily update check while it is installed
  - AI model test results, sent when a test ends, unless you turned sharing off
  - the Cloud AI when it is used, which gets the words and house details you allowed (with OpenRouter, also its balance and prices)
  - the internet weather service, if you chose it

## Works with

- **Hubs** - Hubitat, through Skypane Manager, or directly through a companion app on the hub.
- **Skypane** - Skypane Manager and its wall panels (devices, timers, alarms, lists, weather, calendar, guest mode, the AI status card), the Skypane phone app, and Skypane Satellite.
- **Speakers tested by us**
  - Seeed reSpeaker XVF3800
  - Home Assistant Voice Preview Edition (no Home Assistant needed)
  - Amazon Echo Show 8 (1st gen), Echo Show 5 (1st and 2nd gen) and Echo Spot (2017), converted to run Skypane Satellite
  - Amazon Echo Dot (2nd gen), through the EchoMuse add-on
- **Supported, not yet tested by us** - Seeed reSpeaker Lite, M5Stack Atom Echo and Espressif ESP32-S3-BOX (Voice labels these "Untested with Voice" too).
- **Listed as "Untested with Voice"** - FutureProofHomes Satellite1, M5Stack Voice Pyramid, ThirdReality Voice & Music Assistant, Seeed reSpeaker Flex XVF3800, M5Stack Atom VoiceS3R, MiciMike Home Mini board, and Echos converted with the community echo-dot-assist project (experimental).
- **Other speakers** - Other speakers running ESPHome voice firmware can be added by address; they are untested.
- **Graphics cards** - NVIDIA, AMD and Intel cards for the Local AI and speech, or the processor alone.
- **Cloud AI services** - Claude, ChatGPT, OpenRouter, Google Gemini, Groq and Mistral, each with your own account and key.
- **Other services** - Piper voices, Hugging Face (voices and unlisted models), Open-Meteo weather, EchoMuse for Echo Dots, and FreeKiosk as another panel app on an Echo Show.

## Good to know

- **Status** - Voice is with a small group of testers; there is no public download yet.
- **What you need** - A computer in your home that runs Docker and stays on; a graphics card helps the Local AI and speech but is not required.
- **Home network only** - The owner pages are meant for your home network; don't open them to the internet.
- **English** - Voice's pages and understanding are in English.
- **One house link at a time** - Calendar, wall-panel timers and real Skypane alarms need the Skypane link; house mode and alarm control by voice need the direct Hubitat link.
- **Skypane Manager versions** - Alarms set by voice need Skypane Manager 3.1.074 or newer, phones through Docker's network need 3.1.100 or newer, and guest mode needs 3.1.102 or later.
- **Converted Echos** - An Echo Show or Echo Spot must be converted to LineageOS before Voice can add it; converting wipes the Echo and it no longer works with Alexa.
- **Skypane Satellite** - Tested only on the Show 5, Show 8 and Spot; other Android tablets are untested.
- **Scenes** - Voice does not run scenes by voice in this version.
- **Whisper mode** - Quiet whispers may be missed.
- **With a TV on** - Voice ignores most TV talk after a command, but it can still miss some commands, and now and then it may answer the TV.
- **Alarms** - A date given by number is not understood, and one alarm can't cover two separate days, such as Monday and Friday.
- **Earlier device changes** - "How long has it been on?" is answered from what Voice has seen since it last started.
- **Local AI problems** - If the Local AI keeps stopping, it stays off until you start it again on the Local AI page.
- **Cloud costs** - The Cloud AI is billed by your own provider, and the spend Voice shows is an estimate.
- **Shared test results** - They are public and permanent, and include hardware details of your machine.

## Credits

- **Speech recognition** - The NVIDIA Parakeet model, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Home Assistant Intents** - Uses material from the [Home Assistant Intents project](https://github.com/home-assistant/intents), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with changes. The project does not endorse Skypane Voice.
- **Piper** - The voices; each voice has its own license.
- **ESPHome** - The voice speakers Voice works with.
- **EchoMuse** - The Echo Dot add-on (MIT License).
- **Ava** - Skypane Satellite is based on [Ava](https://github.com/brownard/Ava), licensed under the Apache License 2.0, with changes.
- **LibriSpeech** - Short test clips from the [LibriSpeech](https://www.openslr.org/12) recordings, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
