JARVIS · Alto K10 dashboard (installable web app)

Why host it?  The street map, weather, in-app directions and Google Drive sync all need
internet access that the preview link blocks. Hosted over HTTPS they all work.

Install on your Android tablet/phone
1. Upload this whole folder to a free HTTPS static host, e.g.
   - Netlify Drop: app.netlify.com/drop (drag the folder in)
   - GitHub Pages or Cloudflare Pages
2. Open the https link in Chrome on the tablet.
3. Chrome menu (three dots) -> Install app / Add to Home screen.
   It opens full screen with its own icon; visited map areas and your songs work offline.

Move data between two devices
- Setup -> Sync: Export backup (choose Drive in the share sheet), then on the other device tap
  Import backup and pick the file from Drive. Tick "Include songs" to carry the music too.
  No Google Cloud account is needed for this.

Optional APK: paste your hosted link into pwabuilder.com and choose Android.
Map data (c) OpenStreetMap contributors. Weather by Open-Meteo.

Voice tips
- For the most JARVIS-like voice install a British male voice: Android Settings -> System -> Languages ->
  Text-to-speech -> Google engine -> Install voice data -> English (UK), then pick it in Setup -> Voice.

Male voice
- Setup -> Voice -> "Find male voice" cycles through voices labelled male on your device. If none exist the app deepens the pitch.
  A real male voice: Android Settings -> Text-to-speech -> Google engine -> Install voice data -> English (UK) -> choose a male variant.

OBD tip
- Setup -> Data source & OBD: untick "Full diagnostics scan" for the fastest speed/RPM refresh. Auto mode uses OBD when connected, else GPS.

Routes & places
- Routes -> Saved places: set Home/Work here, or say "navigate home". Saved places also appear first in the destination drop-down.
- GPS tracks only record while the app is on screen. Use the 🛣 button on a saved trip/route to snap it to roads and fill any gaps (needs internet).


SUIT MODEL: put iron_man.glb next to index.html (included). It loads automatically and is cached on the device.
Model "Iron Man" by Grant Riley (https://sketchfab.com/3d-models/iron-man-69dde1ad49e94852984e3d83928efd65), licence CC BY-NC 4.0 - non-commercial use only, attribution required.

SPEEDOMETER REACTOR: "Arc Reactor Assembled" by OPREXT (https://sketchfab.com/3d-models/arc-reactor-assembled-d68a4e60d38f491f978f9a8ac2f05974), CC BY 4.0. Geometry is baked into index.html; the original GLB is not needed at runtime.

VOICE PACK: clips from "J.A.R.V.I.S." by FlynnCruse (https://github.com/FlynnCruse/openpeon-jarvis), CC BY-NC 4.0 - non-commercial use only. A curated subset is embedded in index.html.
COMBAT MODE: triple-tap the speedometer, or say "combat mode on/off".

v31: faster combat transition, self-healing voice recognition, fixed voice lab + Gemini key test, sharper metallic suit with moving lights, Iron Man garage backdrop (reference art (c) Marvel, personal use), stronger Drive watermark.

v32: 47 real J.A.R.V.I.S. movie lines (greeting, acknowledge, error, approval, spam, combat, idle, music start). Lines (c) Marvel/Disney, voiced by Paul Bettany; personal use only.

v33: switchable suit models (Iron Man, Mark 85, Mark 1, Hulkbuster slots; files chosen from device in Setup, cached in IndexedDB), all 197 JARVIS movie lines wired to events.

v34: Mark 1 (unrigged) support via auto-skinning.

v35: Hulkbuster fit-to-stage scaling for bulky unrigged models.

v36: dance off for Mark 1 + Hulkbuster, 8 new moves, play button in front on custom suits, moving garage background, new music bars, sharper metal shader, plasma button effects.

v37: removed spinning plasma ring, ZAP Industries branding.

v38: multiple Google Gemini API keys with automatic rotation on rate limits.

v39: GPS toolkit (live stats, speed limit, break reminder, park/find car, share, GPX, nearby search, arrival alerts, map styles, voice commands).

v40: keypad/recents/quick messages/SOS, trip stats + fuel log + service reminders + CSV, multi-stop route planner, sound studio (EQ, reverb, presets), searchable collapsible Setup.
