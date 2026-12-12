OBS POMODORO — PREMIUM 3D CLOCK + SEPARATE CONTROL DOCK

FILES
- clock.html: premium gold/neon 3D clock overlay, with transparent background.
- controls.html: Pomodoro timer control dock.
- blot_controls.html: separate Blot movement, action, outfit, and speech dock.
- blot_3d_virtual_pet.html: Blot scene with a badge that syncs to the Pomodoro clock.
- README.txt: setup instructions.

IMPORTANT
Both pages must use the SAME local web-server address. Do not open them by double-clicking (file://), because the dock and clock need a shared local web origin to communicate.

SETUP
1. Extract the ZIP to a folder, for example D:\OBS-Pomodoro.
2. Open Command Prompt in that folder.
3. Run: python -m http.server 8000
   Keep the command window open while streaming.
4. In OBS, add a Browser Source:
   URL: http://127.0.0.1:8000/clock.html
   Width/Height: 900 x 900 (adjust to your overlay).
   Enable "Control audio via OBS" to route the completion bell to the mixer.
   Turn OFF "Shutdown source when not visible".
5. In OBS, go to View > Docks > Custom Browser Docks...
   Dock name: Pomodoro Controls
   URL: http://127.0.0.1:8000/controls.html
   Click Apply, then drag the dock beside Audio Mixer or Media Sources.
6. Control the clock from this dock. The overlay shows the premium 3D clock only.
7. To control Blot locally, add another Custom Browser Dock named Blot Controls with URL:
   http://127.0.0.1:8000/blot_controls.html

BLOT + POMODORO SYNC
The Blot scene is visual-only. Its title, badge, panel, hide button, timer, settings,
and text bubble are removed so the OBS scene stays clean.

For OBS, add these Browser Sources:

   Clock: https://abin48477.github.io/pomodoro-clock/clock.html
   Blot:  https://abin48477.github.io/pomodoro-clock/blot_3d_virtual_pet.html

Then in OBS, open View > Docks > Custom Browser Docks and add:

   Dock name: Pomodoro Controls
   URL: https://abin48477.github.io/pomodoro-clock/controls.html

Add a second Custom Browser Dock named Blot Controls with URL:

   https://abin48477.github.io/pomodoro-clock/blot_controls.html

Drag each dock next to Audio Mixer or Media Sources. Keep the clock, Blot scene,
and both docks on the same GitHub Pages origin and in the same browser profile.

AUTOMATION
Use the Pomodoro Controls dock for timer actions and the Blot Controls dock for
pet actions. The Blot scene receives commands from its dock through BroadcastChannel.

POMODORO OPTIONS
The Pomodoro Controls dock can start, pause, reset the current timer, start a new
cycle (resetting progress to Session 1), skip, or add/remove 1 or 5 minutes from
the current session. Set focus, short break, and long break lengths
in minutes or seconds, choose how often to take a long break, and enable automatic
session switching or automatic starts. Auto-start runs the full focus-to-break-to-focus
cycle and automatically enables session switching. The sound toggle controls the
local controls dock sound only; it does not mute the stream bell.

POMODORO CYCLE
The default cycle is 25 minutes of focus, a 5-minute short break after each focus, and a 15-minute long break after every fourth completed focus. Automatic switching and auto-start are enabled by default, so the full cycle continues after you press START. Turn either automation toggle off to pause between sessions. Timer duration changes still require APPLY SETTINGS.

COMPLETION BELL
In the clock Browser Source properties, enable "Control audio via OBS". Make sure
the Pomodoro Clock source is unmuted in the OBS Audio Mixer. Then use Browser
Source > Interact and click "Enable stream bell" once after loading the clock.
The stream bell is independent of the controls dock's Local Sound toggle. Use
Test Bell to check the local preview and send a test to the clock source.

VISUAL DETAILS
The clock keeps the original gold, cyan and purple premium design, with a layered metallic case, dimensional sidewall, glass sheen and subtle 3D perspective movement. The face stays readable during the slow angle changes.

If OBS does not offer Custom Browser Docks, open controls.html and
blot_controls.html in Chrome/Edge at the same local-server address and keep them beside OBS.

To stop the local server, press Ctrl+C in Command Prompt.
