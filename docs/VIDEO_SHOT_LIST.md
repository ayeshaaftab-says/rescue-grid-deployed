# Demo video shot list (2 min 30 s) — RescueGrid by TheResque

Record the laptop screen with the narrator's voice (Windows: **Win + Alt + R** in Xbox Game Bar, or OBS). Film the two phones with a second phone, or screen-record them and cut them in.

**Before recording**
1. Open `<API_URL>/health` and wait until it loads (wakes the server).
2. Open `<LIVE_URL>/command/` and press **Reset demo**. You should see 3 incidents and Plan v1.
3. Phone A: open `<LIVE_URL>/report/`. Phone B: open `<LIVE_URL>/team/?id=boat-2`.
4. Turn on the "Show Google tech" box only when the script says so.

**Narration rules:** say only what is switched on. Lines in _[brackets]_ have two versions; read the one that matches the final setup (the team will confirm after deploy).

| Time | Screen | Say (exact words) | Do |
|---|---|---|---|
| 0:00–0:20 | Title / news photo | "In September 2025 the Ravi, Sutlej and Chenab flooded Punjab. About 4.29 million people were affected. Control rooms were buried in Urdu voice notes and photos, with no location and no shared priority." | Show a title card: RescueGrid · TheResque |
| 0:20–0:45 | Laptop `/command` | "This is RescueGrid. The blue area is the flood _[Earth Engine: 'mapped from Sentinel-1 radar with Google Earth Engine' / mock: 'from our flood layer']_. Three reports are already ranked. Number one is a family of six on a rooftop with two children." | Click incident #1: photo, "Satellite confirmed" badge, rationale |
| 0:45–1:00 | Laptop, incident #1 open | "Gemini read the photo and pulled out the facts. Python computed the score, and Gemini explained it in English and Urdu. The AI reads, the code decides." | Point at the English and Urdu rationale |
| 1:00–1:35 | Phone A `/report` | "A new call comes in, in Urdu." | Tap the mic and say: _"Assalam o alaikum, hum school ki chhat par hain, baara log hain, paani seene tak hai, do hamla aurtein hain."_ _[Live on: let the agent ask one question and confirm / Live off: tap "use voice note", record, send]_ |
| 1:35–1:55 | Laptop | "Within seconds it is structured, checked against the flood map, inside the flood, so it needs a boat. It is now number one, and OR-Tools re-planned every team. Watch the plan version change." | Point at the plan badge (v2), the new #1 pin and Boat-2's dashed route |
| 1:55–2:15 | Phone B `/team?id=boat-2` | "Boat-2's phone already shows the new stop _[Firestore + push on: 'and got a push alert']_. One tap opens Google Maps navigation. When the crew marks En route, RescueGrid re-plans the others again." | Tap **Navigate**, come back, tap **En route**; cut to laptop showing v3 |
| 2:15–2:30 | Laptop | "Every label here is a Google tool doing real work. RescueGrid: every report verified, ranked and routed in seconds, in the language people speak. We're TheResque." | Tick **Show Google tech**, click **Generate sitrep**, end on the dashboard |

**After recording:** send me the video file. I can trim it to length and add English captions with ffmpeg.
