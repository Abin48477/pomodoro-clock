OBS POMODORO — PREMIUM 3D CLOCK + SEPARATE CONTROL DOCK

FILES
- clock.html: premium gold/neon 3D clock overlay, with transparent background.
- controls.html: your separate timer control dock. It is preserved from the previous version.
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
6. Control the clock from the dock. The overlay shows the premium 3D clock only.

BLOT + POMODORO SYNC
The Blot scene is visual-only. Its title, badge, panel, hide button, timer, settings,
and text bubble are removed so the OBS scene stays clean.

For OBS, add these Browser Sources:

   Clock: https://abin48477.github.io/pomodoro-clock/clock.html
   Blot:  https://abin48477.github.io/pomodoro-clock/blot_3d_virtual_pet.html

Then in OBS, open View > Docks > Custom Browser Docks and add:

   Dock name: Pomodoro + Blot
   URL: https://abin48477.github.io/pomodoro-clock/controls.html

Drag the dock next to Audio Mixer or Media Sources. The dock controls both the
Pomodoro timer and Blot movements, actions, outfit, and speech. Keep the clock,
Blot, and dock on the same GitHub Pages origin. Do not mix localhost and GitHub
Pages URLs or different browser profiles, because browser storage is isolated
between origins and profiles.

AUTOMATION
In the controls dock, enable both "Automatically switch sessions" and "Auto-start next session" to keep focus and break sessions running without manual input. These toggles apply immediately; timer duration changes still require APPLY SETTINGS.

COMPLETION BELL
The controls dock rings locally when a timer completes; press START once to enable browser audio. For the stream, use OBS Browser Source > Interact and click "Enable stream bell" once after loading the clock. With "Control audio via OBS" enabled, both bells ring automatically when a focus or break session ends.

VISUAL DETAILS
The clock keeps the original gold, cyan and purple premium design, with a layered metallic case, dimensional sidewall, glass sheen and subtle 3D perspective movement. The face stays readable during the slow angle changes.

If OBS does not offer Custom Browser Docks, open controls.html in Chrome/Edge at the same local-server address and keep it beside OBS.

To stop the local server, press Ctrl+C in Command Prompt.
