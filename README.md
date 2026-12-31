<div align="center">

<img src="icon.png" width="128" alt="Crew Chief">

# CREW CHIEF

**Your ground crew for DCS World.**

It gets your PC ready before you fly, and puts back what it closed when you land.

**[Download Crew Chief](https://github.com/NullsetForge/CrewChief-rls/releases/latest)**

</div>

---

## What it does

Overlays and monitoring apps can make DCS stutter or crash, most of all in VR. Crew Chief handles
them for you. Press **LAUNCH** and it:

1. Closes the overlays and monitoring apps you chose
2. Checks your headset, mods and DLSS files
3. Switches off the Steam and Discord overlays
4. Starts your radio, force feedback, voice and headset apps
5. Stays quiet while you fly
6. Puts back what it closed

You see the plan before anything closes. If DCS crashes, you get a report, and the next start offers
to put things back.

## Install

1. Download `CrewChief-v….zip` from the [latest release](https://github.com/NullsetForge/CrewChief-rls/releases/latest).
2. Extract it to a normal folder, such as `C:\Games\Crew Chief`. Not `Program Files`.
3. Run `NullsetForge.CrewChief.exe`. Do not run it as administrator.
4. If Windows SmartScreen warns you, click **More info**, then **Run anyway**. We have not bought a
   Microsoft signing certificate.
5. Follow the setup. It downloads about 28 MB of extra files.

You need Windows 10 or 11 (64-bit), DCS World, the
[.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) and
[WebView2](https://developer.microsoft.com/microsoft-edge/webview2/), which most PCs already have.

## Everything it can do

You choose all of this in setup, and you can change it later in Settings.

**Clears the way**

| Feature | At first | What it does |
|---|---|---|
| **Overlays and monitors** | On | Closes RivaTuner, MSI Afterburner, NZXT CAM, ASUS GPU Tweak, PresentMon, CapFrameX, FPS Monitor, Fraps and Duet Display for the flight. Afterburner can stay open for your fan curve |
| **Steam and Discord overlays** | On | Blocks only the overlay. Steam and voice chat keep working |
| **ASUS GlideX** | Off | Stops its virtual screen for VR flights |
| **Music and video** | Off | Offers to pause what is playing, and starts it again after the flight |

**Starts what you need**

| Feature | At first | What it does |
|---|---|---|
| **VR headset** | You choose | Starts Varjo Base, Pimax Play, the Meta Quest software or Virtual Desktop before DCS |
| **Radio, stick and voice** | You choose | Starts SimpleRadio (SRS), VPforce TelemFFB and VoiceAttack, and closes them after the flight |
| **Head and hand tracking** | Off | Starts opentrack, TrackIR or Ultraleap |
| **Music player** | Off | Starts Spotify, TIDAL or YouTube Music |
| **Shared Steam PC** | Off | Waits until you have signed in to your own Steam account |

**Sets up your PC for the flight**

| Feature | At first | What it does |
|---|---|---|
| **VR or 2D** | You choose | You can fly a single flight in 2D without changing your settings |
| **Windows HDR** | Off | Turns HDR off for VR and back on afterwards |
| **Sound devices** | Off | Sets your headset and microphone before DCS starts, then puts the old ones back |
| **Windows theme** | Off | Switches to light or dark for the flight |
| **DLSS** (Nvidia) | On | Puts a newer DLSS file in DCS, keeps the original and sets preset M |
| **Resizable BAR** (Nvidia) | Off | Turns it on for DCS. Only with a Varjo headset on driver 566.36 |
| **Shader cache** | Always | Clears old shaders after a driver or DCS update |

**Adds to DCS**

| Feature | At first | What it does |
|---|---|---|
| **[SharkPlanner](https://github.com/okopanja/SharkPlanner)** | Off | Quick waypoints for targets and navigation, in VR and 2D. Pick them on the F10 map with a few clicks, and it enters them into the aircraft for you. For the Ka-50, F-16C, JF-17, SA-342 Gazelle and UH-60L, plus Combined Arms |
| **Empty VR hangar** | On in VR | Swaps the 3D hangar behind the DCS menus for an empty scene |
| **Smaller UI text** | On in VR | Makes the message and radio panels smaller |

**Looks after you**

- **Crash reports.** If DCS crashes, you get a report with the DCS log and a ready prompt for any AI chat.
- **Puts back what it closed**, even if the power goes out in the middle of a flight.
- **Warns you once** about PC settings that can cause stutter, such as Windows GPU scheduling.
- **Six languages:** English, French, Italian, German, Spanish and Brazilian Portuguese.

## Good to know

- **DLSS, the empty hangar and the smaller text change files in your DCS folder.** Some multiplayer
  servers check for that. To undo them, switch them off and repair DCS.
- **No account, no telemetry.** It goes online for updates and the files it needs.
- **The logbook is a rough guess for now.** Do not rely on its hours.
- **Crash reports can show your Windows user name and folders.** Check them before you share them.

## Uninstall

1. Let Crew Chief finish any open flight. Switch off **Launch with Windows** if you use it, then quit
   from the tray icon.
2. Delete its folder and desktop shortcut.
3. Repair DCS if you used DLSS, the empty hangar or the smaller text.

## Credits

[SharkPlanner](https://github.com/okopanja/SharkPlanner) by okopanja ·
[NVIDIA Profile Inspector](https://github.com/Orbmu2k/nvidiaProfileInspector) by Orbmu2k ·
UI text mod based on work by BadSegfault and Taz1004 · DLSS by NVIDIA

---

<div align="center">

<sub>Free for personal use, closed source · [Licence](https://github.com/NullsetForge/CrewChief-rls/blob/HEAD/EULA.txt) · Built by [Nullset Forge](https://nullsetforge.com) · Not affiliated with Eagle Dynamics</sub>

</div>
