# Interval Timer

A nested workout and boxing interval timer that runs as a single web page in
Safari on an iPhone. It counts work and rest intervals aloud with sounds, shows
a large countdown that can be read from across a room, and can be driven by
voice as well as by touch.

**Use it here:** <https://glibertyreach.github.io/workout_timer/>

There is nothing to install, no account, and no build step. The whole app is
one file, [`index.html`](index.html).

| View | Link |
|---|---|
| Setup view | <img src="docs/setup-view.png" alt="Setup view: six adjustable values, the choice of sounds, the voice button, and Start, Pause, Stop" width="300"> |
| Timer view | <img src="docs/timer-view.png" alt="Timer view during a work interval: phase name, countdown, round and block, session time remaining" width="300"> |

(Screenshots are from an automated browser at iPhone 13 screen size.)

## Status: read this first

This is a personal project, built for one person's workouts. It is offered as
it is, with no promise that it works on your device.

- **Tested by hand** only on its owner's iPhone (an iPhone Air, iOS 27.2.1),
  in Safari.
- **Tested automatically** only in a desktop browser engine imitating a phone.
- **Not tested at all** on Android, on desktop browsers by hand, on iPad, or
  as a Home Screen app.

The sections [What it has been tested under](#what-it-has-been-tested-under)
and [Where it is expected to work](#where-it-is-expected-to-work) give the
details.

**A request, as a courtesy.** If you test the app on a different platform, or
change it so that it works on one, please leave a note saying so, so that
others may benefit. The simplest place is a new entry on this repository's
[Issues page](https://github.com/glibertyreach/workout_timer/issues): say
which device, system version and browser you used, and what did and did not
work. This is a request only; the license asks nothing of you.

## What it does

A session is built from three nested levels:

1. **Interval pair:** a work interval followed by a rest interval.
2. **Block:** a number of interval pairs, called rounds.
3. **Session:** a number of blocks, separated by a long rest.

Two rules shape the total:

- The last rest of each block is skipped, because a long rest (or the
  end of the session) follows it directly.
- There is no long rest after the final block.

With the default values (40 s work, 20 s rest, 5 rounds per block, 2:00 long
rest, 3 blocks) a session lasts 18:00. A get-ready countdown comes first and
is not counted in that total.

## How to use it

### Quick start

1. Open the link above in Safari on an iPhone.
2. Set the six values with the − and + buttons.
3. Choose a sound set (the group of audible signals that mark the start,
   the approach of the end, and the end of each interval): Musical or Boxing.
4. Tap **Start**.
5. Tap **Pause** to hold (the same button then reads **Resume**), and
   **Stop** to abandon the session and return to the setup view.

Keep the phone's ring/silent switch and volume where other apps' sound is
audible. Sound follows the phone's normal output, so it goes to earphones
when they are connected.

### The setup view

| Control | What it does |
|---|---|
| **Preset 1 / 2** | Two saved configurations. Tapping one loads it. Every change you make is saved at once into the selected preset, and the selected preset is remembered the next time you open the page. A preset holds the six values and the sound set. |
| **Work** | Length of each work interval. 0:05 to 60:00, in steps of 5 s. |
| **Rest** | Length of each rest. 0:03 to 60:00, in steps of 5 s. |
| **Rounds per block** | Work intervals in one block. 1 to 99. |
| **Long rest** | Rest between blocks. 0:00 to 60:00, in steps of 10 s. |
| **Blocks** | Blocks in the session. 1 to 99. |
| **Get ready** | Countdown before the first work interval. 0:00 to 2:00, in steps of 5 s. Not counted in the session total. |
| **Sounds** | The sound set: Musical or Boxing (described below). |
| **Session total** | The length of the session as configured, excluding the get-ready countdown. |

Changing a value:

- **Tap − or +** to change it by one step.
- **Press and hold − or +** to move a time quickly: after a little over half
  a second it jumps to the next whole minute, and keeps jumping minute by
  minute while held.
- **Tap the value itself** to type it. A time can be typed as seconds (`90`)
  or as minutes and seconds (`1:30` or `1.30`). Out-of-range entries are
  brought back into range.

At the bottom of the setup view:

- **Microphone button** (round): turns voice control on and off. It is blue
  while voice control is on, and grey with a red diagonal bar while it is off.
- **Text beside the microphone:** the words the phone heard, in quotation
  marks. A word that was obeyed as a command is shown larger for a moment.
  The words fade away after 15 seconds.
- **Version line** (small, right-aligned): the version of the app that is
  loaded. If the screen is *not* being kept awake, this line also says
  "Screen may sleep" and, where known, why.

### The timer view

While a session runs, the screen shows:

- the **phase** (Get ready, Work, Rest, Long rest, or Done), which also sets
  the background color: amber for get ready, green for work, blue for rest,
  purple for long rest, grey when finished;
- the **countdown** for the current interval, in minutes and seconds;
- **Round n of N** and **Block m of M**;
- **Session remaining**, the time left in the whole session.

While paused, the countdown blinks slowly.

**Start**, **Pause/Resume** and **Stop** stay at the bottom of the screen at
all times.

### Voice control

Voice control is a second way to press the buttons; everything works without
it. Turn it on with the microphone button and allow microphone access when
Safari asks. Commands are single English words:

| Say | Effect |
|---|---|
| "start" or "begin" | Starts a session, or continues a paused one |
| "pause" | Pauses |
| "resume" | Continues a paused session |
| "stop" | Abandons the session and returns to the setup view |
| "musical" or "boxing" | Switches the sound set, even mid-session |
| "one" or "two" | Selects that preset (setup view only) |

Notes:

- Only whole words count: "restart" is not "start".
- After a command there is a pause of 1.5 seconds before the next is accepted.
- "Start" on its own is sometimes missed by the phone; "begin" was added
  because it is heard more reliably.
- The quoted text beside the microphone shows what the phone actually heard,
  which is the quickest way to see why a command was not obeyed.
- **If you refuse microphone access by mistake,** the microphone button still
  works, but Safari will not ask again by itself. Reload the page and tap the
  microphone; if Safari still does not ask, allow the microphone for this
  site in Safari's website settings.

### The two sound sets

**Musical**

| When | Sound |
|---|---|
| Start of the get-ready countdown | Four quick notes, sounded twice |
| Start of work | Three short high notes |
| Start of a rest | One mid-pitched tone |
| Start of a long rest | A quick descending scale of five notes |
| Halfway through work (work of 20 s or more) | A wooden clapper |
| Last 5 seconds of work | Five chords, one per second, with a short melody that slows from five notes to one |
| 5 seconds before the end of a rest, long rest or get-ready | The clapper |
| End of the session | A single sustained chord |

**Boxing** (the conventions of a boxing timekeeper)

| When | Sound |
|---|---|
| Start of a round (work interval) | One strike of the bell |
| 10 seconds before the end of a round | The wooden clapper |
| End of a round | Three rapid strikes of the bell |
| 10 seconds before the end of a rest, long rest or get-ready | A buzzer |

When an interval is too short for all of its sounds, the less important ones
are left out so that no two sounds overlap.

### Things worth knowing

- **Keeping the screen on.** The app asks Safari to keep the screen awake.
  On the iPhone, Safari grants this only after you have tapped the page once.
  Until then the version line reads "Screen may sleep". Low Power Mode can
  also cause a refusal.
- **Leaving the page pauses the session; returning resumes it.** If you
  switch apps, lock the phone, take a call that fills the screen, or the
  screen sleeps, the session pauses at that moment. When the page is back
  in view it carries on by itself from where it paused (since Version 66).
  A session you paused yourself stays paused until you resume it. The
  timer cannot run in the background.
- **A phone call during a session.** A call that takes over the screen
  pauses the session, like any other departure from the page. When you
  return, the app does three things by itself, in this order: it resumes
  the countdown from where it paused; it brings the sound back, restarting
  its sound engine if that has come back silent; and, if voice control was
  on, it starts listening again, which takes a few seconds, during which
  the line beside the microphone button reads "Waiting for the
  microphone…". A signal that fell due while the sound was away is
  skipped, not played late.

  If the sound does not come back by itself:

  1. If the notice "Sound was interrupted. Tap anywhere to restore it."
     is showing, tap the screen.
  2. If no notice is showing, tap the screen once anyway, or press Pause
     and then Resume. Either gives the app a new sound engine.
  3. If even reloading the page does not help, the fault is in Safari and
     not in the page. Close Safari completely and open it again, and
     check that the earphones are still connected. This happened once in
     testing, with a version that has since been corrected.
- **Earbud presses do nothing.** A press on an earbud, such as the stem of
  an AirPod, does not pause or resume the timer; Safari may show a message
  of its own in response. An attempt to make a press pause and resume the
  session (Version 61) did not work on the iPhone it was tried on, and was
  withdrawn.
- **Music or a podcast alongside the timer.** Not possible, as far as is
  known. When the timer makes its first sound, the iPhone stops whatever
  another app is playing. An attempt to have Safari play the timer's
  sounds over other audio (Versions 56 and 57) did not work on the iPhone
  it was tried on, and was withdrawn.
- **Stale copies.** Safari may show an old copy of the page for up to about
  ten minutes after an update. The version line tells you which one you have.

## What it has been tested under

### By hand

Only on the owner's phone, an iPhone Air running iOS 27.2.1, in Safari, as an
ordinary browser tab, with and without wireless earphones. On that phone:

- A complete session has been run in both sound sets and the cues heard.
- Sound plays through earphones when they are connected.
- Presets, the steppers, and the display have been used routinely.
- Voice control works, with the caveat above that "start" is sometimes missed.
- The screen has been seen to stay awake for several minutes once the page
  has been tapped.
- After a phone call that took over the screen (Versions 70 and 71,
  several trials): the countdown resumed by itself, the sound came back
  without a tap, and voice control was listening again within a few
  seconds. With Version 70 the sound failed to come back in one trial of
  three and returned only when Safari was closed and reopened; the cause
  was corrected in Version 71, and the failure could not be produced
  again in several further trials.

Known loose ends from that use:

- On one occasion sound moved from the earphones to the phone's speaker
  mid-use. The cause was not found and it has not recurred.
- A call that arrives as a banner, without taking over the screen, has
  not been tried since the changes for phone calls were made.
- Playing music or a podcast alongside the timer, and pausing with an
  earbud press, were tried and do not work (see "Things worth knowing").
- Timing accuracy over a full-length session has not been measured against
  an independent clock on the phone.
- Whether tones stay at full volume, and on the same output, while the
  microphone is open has not been checked systematically.

### Automatically

The logic is exercised by scripts driving a headless Chromium browser that
imitates an iPhone 13 and an iPhone SE screen. These check, among other
things:

- the schedule and total time for the worked example;
- Start, Pause, Resume and Stop, including stopping mid-session;
- that each sound is scheduled within about 60 ms of its nominal time,
  including after a pause;
- that no two sounds overlap for any interval length from 1 to 40 seconds,
  in both sound sets;
- value entry, limits, and press-and-hold stepping;
- presets, including switching, saving and reloading;
- voice commands, using a simulated speech recognizer;
- behavior when the microphone or the screen wake lock is refused;
- recovery from interruptions, using stand-ins for what a phone call does:
  a sound engine that is stopped, or that runs with its clock standing
  still, and a microphone that is busy, fails at once, or hears nothing.

These tests **cannot** judge how anything sounds, and they do not exercise a
real microphone, a real iPhone, or Safari itself. The scripts are not part of
this repository.

## Where it is expected to work

| Environment | Expectation |
|---|---|
| iPhone, Safari tab, iOS 16.4 or later | The intended environment. Everything should work, subject to the notes above. |
| iPhone, Safari, iOS older than 16.4 | Timer and sounds should work. The screen cannot be kept awake; the app says so. |
| iPhone, added to the Home Screen | Not tested. Speech recognition and screen wake lock have a history of behaving differently there, so a Safari tab is recommended. |
| Other iPhone browsers (Chrome, Firefox, and so on) | Not tested. They use the same engine as Safari, so the timer and sounds are likely to work; voice control may not. |
| iPad | Not tested. Likely to work; the layout is sized for a phone held upright. |
| Android (Chrome) | Not tested. The timer and sounds use standard web features and are likely to work. Voice control may behave differently. |
| Desktop browsers | Runs in Chromium under automated test. Not laid out for a wide screen. |

Requirements in every case:

- The page must be served over **https** (as the link above is); voice
  control and the screen wake lock are unavailable otherwise.
- **JavaScript** must be enabled.
- For voice control, the browser must offer speech recognition and you must
  grant microphone access. Recognition is set to US English.

Where a feature is missing, the app is meant to carry on without it and say
so in plain words: the buttons always work.

## Privacy

- The app has no server of its own, no analytics, and no account. It sends
  nothing anywhere.
- Your settings and presets are stored only in the browser on your device.
- Voice control uses the speech recognition built into the browser. The
  browser's maker may process the audio on its own servers; that is outside
  this app's control. Voice control is off until you turn it on, and it is
  off again each time the page is opened.

### Privacy check

On 20 December 2026, Version 53 of the published page was checked as follows.
Nothing was found.

| Check | Result |
|---|---|
| Network requests while loading the page and running a complete short session (preset change, sound set change, start, pause, resume, finish, stop), recorded by an automated browser | One request only: the page itself. Nothing else was fetched or sent. |
| Independent scan of the published page by [urlscan.io](https://urlscan.io/result/01a290cf-c326-72f2-b4b2-77f098ff8e41/), which loads the page in its own browser and records what happens | Two requests, both to the address the app is published at: the page itself, and the browser's own automatic request for a site icon (there is none, so the answer was "not found"). One domain contacted, no cookies, no links leaving the page, no redirects. The file it received was byte for byte the Version 53 file in this repository. urlscan.io's verdict: "No classification", meaning nothing was flagged. |
| Cookies | None set |
| Data stored in the browser | One entry, holding the two presets |
| Search of the source for every common way a page can reach the network or load outside code (fetch, XMLHttpRequest, WebSocket, sendBeacon, external scripts, style sheets, images, frames, cookies, eval) | No matches. No web address appears anywhere in the file. |

What this check does not cover:

- It was run in Chromium, not Safari, and without voice control turned on.
  With voice control on, the browser's own speech recognition handles the
  audio, as described above; no check of the page can observe that.
- Apart from the urlscan.io scan, it was run by the app's author, not by an
  independent party. Anyone can repeat it: the app is a single file with no
  dependencies, and a public scanner such as urlscan.io will list every
  request the page makes.
- The urlscan.io scan loads the page and watches it; it does not press
  Start or run a session.
- A browser may make requests of its own to the publishing address that
  the page does not ask for, such as the request for a site icon noted
  above. Safari may ask for other icon files in the same way.
- It describes the version named above. Later versions may differ. One
  difference is known: since Version 55 the page carries its own icon,
  drawn inside the file, so that a browser has no need to ask for a site
  icon. In a check with Chromium the icon request no longer occurred;
  Safari was not checked. The icon's drawing names the standard
  `http://www.w3.org/2000/svg` format identifier, which is the one web
  address in the file; it is a name, and is not fetched.

## For anyone reading the code

- Everything is in [`index.html`](index.html): markup, styles and script
  inline, with no frameworks and no dependencies.
- The code is written for clarity. Every tunable number (durations, pitches,
  loudness, limits) is a named constant with a comment, near the top of the
  script.
- Time is taken from the browser's monotonic clock, and sounds are scheduled
  on the audio clock, so the countdown does not drift with dropped frames.
- All sounds are synthesized in the browser, except the boxing bell.
- The site is published by GitHub Pages from the `main` branch.

## Credits

- The boxing bell is "Boxing bell #1" (sound number 1926) by Joseph Sardin,
  from BigSoundBank.com, published there as CC0 (public domain). It was
  trimmed and re-encoded for this app.
- All other sounds, including the chord progression and melody, are original
  and generated by the page.

## License

The code is released under the [BSD Zero Clause License](LICENSE) (0BSD): you
may use, copy, change and distribute it for any purpose, with no conditions
and no need to give credit. It comes with no warranty.

The bell recording is not covered by that license; it is in the public domain
under CC0, as credited above.
