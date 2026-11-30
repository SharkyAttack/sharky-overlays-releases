# SHARKY Overlays: user manual

*Covers version **0.4.171** of the public test version. Settings → About and help → What's new lists every change.*

SHARKY Overlays shows live iRacing information on your monitors while you race: Relative, Standings, Inputs, Fuel, a Track map and more. The overlays sit on top of iRacing, you click straight through them, and they **never take the keyboard from iRacing**. If you stream, the same overlays can go into your own OBS scenes.

It's a test version. Please tell 76SHARKY what works and what doesn't (see **Sending your logs** at the end).

---

## 1. Install, update, uninstall

### Install
1. Download **SharkyOverlays-win-Setup.exe** from the releases page: https://github.com/SharkyAttack/sharky-overlays-releases/releases/latest
2. Run it. Windows may say **"Windows protected your PC"**, because the app isn't signed yet. Click **More info**, then **Run anyway**.

3. It installs for your Windows user only (no admin needed) and opens. You'll find **SHARKY Overlays** on your Desktop and in the Start menu, with a shark-tooth icon.

### Updates
- The app looks for a new version as soon as it starts (if there's no internet yet, it tries again shortly), then every 4 hours, and downloads it quietly. **Never while iRacing runs:** it looks again 10 minutes later.
- When one is ready, **Update ready** appears at the top of the app window and in the tray menu (the tray icon's tooltip says so too). **Settings → About and help → Updates** shows how the last check went ("You're up to date"); **Check now** looks for a new version right away. Click **Restart now** when you're not driving. The app never restarts on its own; it comes back with its window open.

![The Update ready band with Restart now](images/update-ready.png)

### Uninstall
Windows **Settings → Apps → Installed apps → SHARKY Overlays → Uninstall**. Your settings stay in `%LOCALAPPDATA%\76SHARKY\SHARKY Overlays`; delete that folder too if you want them gone.

---

## 2. Starting out

- **Opening the app:** the SHARKY Overlays shortcut, or click the **shark tooth** in the tray (bottom right of the taskbar). Right-click the tooth for a menu: open the app, Arrange, Hide overlays, Units, Simulate, Quit.
- **Closing the window** doesn't stop your overlays; it just tidies the window away. **⏻ Quit** (top bar, Home or tray) stops everything.
- **Start with Windows** (Settings → App) starts the app quietly in the tray when you sign in.
- **The first time,** the app opens on **Home** and suggests **▶ Simulate** while iRacing isn't running. Home's **Get set up** list offers Simulate, administrator mode and this manual.
- **When overlays show:** only while you're in an iRacing session. They hide 8 seconds after you leave. To see them without iRacing, use **▶ Simulate** (section 5).

### The app window
The icon bar on the left has the places:
- **Home:** is everything ready (iRacing, overlays, recording), a **Health** line ("✓ All good" or what's wrong, with a button that fixes it), this session's position, best lap, iRating change and incidents, quick buttons, recent sessions and a short set-up checklist.
- **Overlays:** your monitors drawn to scale with every overlay on them, the **Looks**, one page per overlay with all its settings, and **+ Add overlay**.
- **Stream:** only once you switch the stream tools on (section 8).
- **Race data:** your sessions, fuel and distance, driver tags (section 7).
- **Tools:** **Rig health**, **Self-test** and **VR** (sections 9 and 10).
- **Settings:** hotkeys, administrator mode, Start with Windows, units, race positions, monitors, and **About and help** (this manual, What's new, Send logs).

The **top bar** has the Layout picker, the Car picker, **▶ Simulate**, **✎ Arrange on monitors**, **Hide overlays**, **Units** and **⏻ Quit**.

![The app window on Home](images/app-home.png)

---

## 3. Placing your overlays

### Arrange
Press **Alt+Shift+B**, click **✎ Arrange on monitors**, or click the round **pencil** button on your main monitor.
- Every overlay shows with a dashed yellow frame, with made-up numbers if iRacing is off.
- **Drag** to move (it snaps to monitor edges and other overlays). Drag the **right edge**, **bottom edge** or **corner** to resize; the text grows or shrinks to fit.
- **×** removes an overlay. The bar at the top has **Undo**, **Redo**, **Revert** (back to how it was when you started) and **Done**. Every change is saved straight away.
- You arrange with the mouse only, so iRacing keeps the keyboard.
- Finish with **✓ Done** (beside the pencil), Alt+Shift+B again, or the tray.

### Adding overlays
**Overlays → + Add overlay**: pick the monitor at the top (Centre, Left, Right, Top), then **Add Overlay** on the one you want. It appears in the middle of that monitor and its page opens.

![The Add overlay page](images/add-overlay.png)

### Layouts and per-car layouts
- **Layouts:** keep different arrangements (say "Triples" and "Single screen") and switch with the **Layout** picker in the top bar. The **⋯** beside it makes, copies, renames and deletes layouts.
- **Per car:** while arranging, **Save for this car** keeps this arrangement for the car you're in; that car loads it by itself from then on. **Save as default** makes it your default for every other car. With iRacing closed, pick a car in the top bar's **Car** picker to set up its layout in advance.
- **Back to default ×** (while arranging in a car with its own layout) deletes that car's layout.

### Units
The **Units** button in the top bar (and the tray) sets **Metric**, **Imperial** or **Both** on every overlay at once. The first click on **Both** keeps your current unit as the big one; click Both again to swap them. Choosing Both on one overlay's page works the same way. A new install starts in **Imperial**; your own choice is always kept.

### Looks
Five looks; each overlay can have its own, or pick one and press **Use for all** on **Overlays → Looks**.

| Look | Like |
|---|---|
| **Pit Wall** (standard) | A calm timing screen: dark graphite, white numbers, colour only where it means something. |
| **SHARKY** | 76SHARKY's brand: soot panel, bone, blood red, lime and orange, a checker strip, the shark tooth. Choose its title font and checker size on the Looks page. |
| **SHARKY Bone** | The same on a bone (paper) panel. |
| **Kerb** | A broadcast timing tower: every row its own capsule. |
| **Worn Out Racers** | Navy glass with red, white and blue stripes. |

![The five looks on the Looks page](images/looks.png)

---

## 4. The overlays

**Every overlay** has, on its page: its **Look**, **Text size** (60–160 %), **Width** and **Height**, **Background** (how see-through; text stays bright), **Units**, **Colours** (the look's, or any colour you pick) and **When it shows** (**Only while driving**: in the car on track; or **In & out of the car**: the garage and menus too). Hover any setting for help, or type in **Find a setting**.

![An overlay's page: preview and settings](images/overlay-page.png)

| Overlay | What it shows |
|---|---|
| **Relative** | The cars just ahead of and behind you on track, with gaps; lap-ahead and lap-behind colours; who's talking on the radio; iRating coloured against yours. |
| **Standings** | Every class with its SOF and laps; live race positions; pit stops, gaps, fastest laps; every driver, fitted to its monitor. |
| **Inputs** | Pedal trace and bars, a wheel that turns with yours, gear, speed, pit limiter, tyre temperatures and wear, clickable tyres and pit icons, a pit box strip, a shift-lights strip. |
| **Fuel** | Fuel and how many laps it lasts, race laps left, what to add at the next stop, the pit window, average / last / last 5 / last 10 rows, min / max, goals. |
| **Fuel laps** | Fuel's recent-laps list as its own overlay. |
| **Odometer** | This car, this session, or your whole time with the app, in km or mi. |
| **Track map** | The track with every car in its class colour, you highlighted, the cars ahead and behind ringed, sectors, PIT IN / PIT OUT, an optional wind dial and name tags. |
| **Side spotter** | A soft glow from the outer edge of your left or right monitor while a car is beside you (another colour for two or more). Also on pit road, and a warning when you rejoin. |
| **Delta** | Your live gap to a reference lap (your best, session best, last lap, iRacing's optimal…), green when faster. **Alt+Shift+D** steps through the references. |
| **Sectors** | Your lap in sectors: purple (fastest in class), green (your best), yellow (slower); your last lap and your optimal. |
| **Shift lights** | Lights that fill with the revs, from each car's own shift points. |
| **Pit stop** | Pick tyres, fuel and service for your next stop without leaving iRacing. |

![Delta, Sectors and Shift lights](images/delta-sectors-shift.png)

### Relative and Standings

![Relative](images/relative.png)

- **Columns:** pick a preset (Full, Compact) or switch any column on or off yourself, then drag them into any order in **Column order**.
- **Header and footer bars:** up to 4 small readouts each (laps, time left, position, SOF, incidents, fuel, brake bias, track and air temperature…). **Water temp** and **Oil temp** turn yellow near the car's limit and red when iRacing warns. The **flag banner** shows the current flag above the overlay.
- **Standings → Show:** every driver, or just the top and the cars around you. When everyone doesn't fit, the text shrinks first, then other classes fold up; your row always shows.
- **Race positions** (Settings): **Live** follows the cars on track; **iRacing's official** changes only at the line.

![Standings with two classes](images/standings.png)

### Inputs
- **Wheel:** pick its shape: Round, GT, Formula, the shark tooth, the WOR shield, the **SHARKY mascot** (its head in a ring in the look's accent colour, with a gap at the top for straight ahead), or **Custom…**, a picture of your own wheel (PNG is best; WebP, JPG, BMP and GIF work). It turns with your steering, on your monitors and on stream. For your own picture, the **Your picture** card sets which way is straight ahead, whether it fills the circle, its size, the top mark, and where it turns (drag it in the preview). The picture stays on your PC.
- **Parts:** switch each part on or off (weather, trace, pedal bars, wheel, gear and speed, wind, tyres). With gear and speed off, the pit limiter moves under the wheel; with the wheel off too, it shows in the trace's corner and change their order (Parts card).
- **Tyres:** colour = heat against the car's tyre window, height = tread left. iRacing only measures them in your pit stall, so they show **AT THIS STOP**, then **LAST STOP** on track.
- **Click a tyre** to change it (or keep it) at your next stop. The **pit icons** beside them switch auto fuel, tear-off and fast repair.

- **Auto fuel** needs a one-time setup: in iRacing, put `#!autofuel$` in one of your chat macros, then pick its number under **Auto fuel macro** in Inputs' Tyres & pit buttons card.
- **Pit box strip:** on pit road, a strip shows pit entry and exit, your box and you, counting down to your box ("BOX 42 m"); green IN BOX, red PAST. The app knows many tracks' pit roads already; on a new one it **learns the pit entry and exit the first time you drive through**, and until then the exit is a guess, drawn dashed.

![Inputs with tyres and pit icons](images/inputs.png)

![The pit box strip on pit road](images/pit-box-strip.png)

### Pit clicks and race admin need administrator mode (if iRacing uses it)
If you run iRacing **as administrator**, the app must be too, or Windows blocks the clicks. When a pit click can't go through, the overlay always says why. Fix it with **Restart as administrator** (for pit clicks and race admin) in the tray, or turn on **Settings → App → Always start as administrator** (Windows asks once).

### Pit stop overlay
Add it with **+ Add overlay → Pit stop**.
- **Tyres:** click a tyre (or a side, or all four, as the car allows) to change it; **NEW ✓** will change, **KEEP** won't, **…** waits for iRacing, **N/A** can't. Each button also shows the tyre's heat, temperatures and wear. The **sets left** show big in the middle (∞ when unlimited, a red 0 when none are left). **Quick choices:** All, None, Fronts, Rears, Lefts, Rights.
- **Fuel:** **ADD FUEL** ticks fuel for the next stop; set the amount with **−5 −1 +1 +5** L (or gallons), or a quick pick (**Next stop**, **+N laps**, **Full**). You can let the app set iRacing's pit fuel every lap, or use iRacing's own auto fuel.
- **Service:** **TEAR-OFF** and **FAST REPAIR** (with how many are left).
- A new car's tyre rule (each tyre, sides only, all four) is learned from what iRacing does after your first clicks.

![The Pit stop overlay: tyres, Fuel and Service](images/pit-stop.png)

### Fuel
- **Click any row** (Average, Last 5…) to make it your strategy; the header and pit window use it.
- **Spare laps** (Fuel's page → Pit stop card, 1 to 5): how many extra laps the "+N laps" figure adds, in Fuel's header and in the pit fuel.
- **Set iRacing's pit fuel** (Off, Next stop, +N laps): the app keeps iRacing's pit fuel at that amount, never while you're in your box.
- Fuel per lap comes from clean laps, remembered per car and track. Until you've done one, Fuel says it needs a clean lap.

![The Fuel overlay](images/fuel.png)

### Track map
- Maps for **every iRacing track** come with the app. If you ever drive a track without one, it shows a plain line and the map comes in an app update.
- **Name tags** (Cars card, off to start): each driver's name follows their car (their league nickname if the session has one, otherwise a short name like "J. Smith"). Your car has none; where names would overlap, the ones further from you hide.
- Also: corner numbers and names, start-finish, sector colours, **PIT IN / PIT OUT**, the safety car, **Rotate**, a **Track thickness** slider and a **wind dial**.

![The Track map with name tags](images/trackmap-name-tags.png)

### Side spotter
Its own settings: which monitor each glow uses, width, strength, the two colours, pit road, the rejoin warning, and **Try it** to see the glow for 3 seconds.

![The Side spotter's Where it glows card, with Try it](images/side-spotter.png)

---

## 5. Simulate

**▶ Simulate** (top bar, Home or tray) shows your overlays on a still scene while iRacing is closed, with drivers from 76SHARKY's league (made-up speeds and ratings): **On track**, **Pit road** or **In the garage**, in the car picked in the top bar. Nothing moves, nothing is sent to iRacing and nothing is counted. An amber **SIMULATING** band shows it's on; **■ Stop** ends it, and so does starting iRacing.

![The SIMULATING band](images/simulate.png)

---

## 6. Hotkeys

| Keys | Does |
|---|---|
| **Alt+Shift+B** | Arrange overlays (and finish) |
| **Alt+Shift+D** | Next Delta reference |
| **Alt+Shift+M** | Mark a moment for Rig health |
| **Alt+Shift+A** | Race admin tools on / off (when you host) |

They work while iRacing is in front. Change them in **Settings → Hotkeys**; a crossed-out key means another program already has it.

---

## 7. Race data

There's no sign-in in this version, so the app keeps what it sees while you drive:
- **Sessions:** each session you drive with the app running, with your finish, laps, best lap, incidents and distance.
- **Fuel & distance:** fuel per lap for each car and track, and the odometer.
- **Drivers & tags:** tag drivers you want to recognise (friends, people to watch). Tags show as small icons after their names in Relative and Standings. Use **+ Tag a driver** and tag them by name. **Manage tags** opens a box under the drivers list: rename word tags or move them to another group (five coloured group buttons), and add **picture tags of your own** (choose a picture, name it, add it; the app keeps a small copy on your PC).
- **Your iRacing history** (every past session, iRating and safety rating charts) comes later with **Sign in with iRacing**, once iRacing approves the app. Until then Career says there's no history yet.
- **Record every session** (Settings → App) keeps a recording of each session.

---

## 8. Streaming with OBS (optional)

Off to start. Turn on **Settings → App → Stream tools** if you stream. You then get:

![Settings, App, Stream tools](images/stream-tools-switch.png)

- an **On stream** tab on each overlay: its stream version, the same as your monitors unless you change something (a setting that differs shows "≠ monitors"), and its **OBS link** and size;
- the **Stream** place, with **Status** (every overlay's link, **Copy all OBS links**), **Crew** and the **OBS check**.

**Adding an overlay to your own OBS scene:**
1. In **Stream → OBS check**, press **Copy link** on the overlay.
2. In OBS, select your scene, then **Sources → + → Browser**, and name it.
3. Paste the link into **URL**, and set **Width** and **Height** to the size shown beside the overlay.
4. Leave **"Shutdown source when not visible"** off.
5. Press OK. Change its stream look on the overlay's **On stream** tab; OBS picks it up by itself.

The OBS check shows "Seen from OBS" for each overlay once OBS has loaded it. The app must be running while OBS is open.

![Stream, OBS check](images/obs-check.png)

**Crew:** add **your Twitch channel** to list who chatted, subbed, gifted, cheered or raided in the last 8 hours. The app only reads chat, anonymously; it never posts. **Hide these accounts** keeps bots out.

---

## 9. Rig health

**Tools → Rig health** finds the likely cause of lag and missed shifts.
- Switch on **Watch this session**; it then watches every session until you switch it off.
- Press **Alt+Shift+M** (or **⚑ Mark this moment**) when something feels wrong.
- Afterwards the report opens on that moment with the likely cause (another window taking focus, and which one; data stalls; busy programs, one note per busy stretch; USB drop-outs; a shift that didn't get through) and what was ruled out.
- **Learn my paddles** sets up the shift check.

![Rig health: Watch this session and Mark this moment](images/rig-health.png)

- It only reads; it never changes iRacing or your other programs.

**Tools → Self-test** checks the app stays light on your PC: with iRacing closed, it plays a recorded session on your layout for about a minute and reports CPU, memory and drawing times. It plays your biggest recording (**Settings → App → Record every session** keeps one of each session you drive), or a made-up demo race if you have none yet.

---

## 10. VR (OpenKneeboard)

Your overlays as panels in your headset, through **OpenKneeboard** (free; install it yourself from openkneeboard.com). Works with Pimax, Quest, Bigscreen Beyond, Index and others. Still new, so tell 76SHARKY how it goes.
1. **Tools → VR → VR check** says what the app sees (your VR software, SteamVR, OpenKneeboard) and what to do. It only reads.
2. **Add to OpenKneeboard** offers your overlays as SHARKY panels (**Remove** takes them out again). If OpenKneeboard isn't installed yet, it says so.
3. Restart OpenKneeboard, add a tab → **SHARKY** → a panel, and place it in OpenKneeboard's own settings.
- Each panel has every feature of its monitor version, made bigger to read in a headset, with a **suggested size** at 70 and 100 cm.
- **Sharpness:** Standard (Quest, Index, PSVR2) or High resolution (Pimax, Bigscreen Beyond and similar).

![Tools, VR](images/vr-check.png)

---

## 11. Race admin tools (for hosts)

For races **you host as an admin**. Your monitors only: they never show on stream.
- It's new: the typing test has worked on 76SHARKY's rig, but start with it in your own hosted session too, and tell 76SHARKY how it goes.
- **Turn on:** on Standings' page, in the **Race admin** card, switch on **Admin button**. An **⚑ ADMIN** button appears on Standings' header (easy to spot even while off): click it, press **Alt+Shift+A**, or use the tray to turn the tools on and off. They switch off by themselves when you leave the event.
- **First, test it:** in a session you host, press **Admin typing test (!help)** in the same card. If iRacing shows its help in chat, the app's typing reaches iRacing.
- **Each driver's row,** while admin is on, starts with two buttons before the name: **⚑ ADMIN** opens their menu beside it (or right-click the row), and **CLEAR** clears that driver's penalty (dimmed when they have none). You can move both in Standings' **Column order**.
- **The menu:** Drive-through, Clear penalty, End of line, Wave by, Mute / Allow chat. **Disqualify** and **Remove from session** start switched off; turn them on in **What you use** if you want them (they ask first).

![The race admin driver menu](images/race-admin-menu.png)

- **Race control panel**, under Standings: throw a yellow (asks first), caution laps −1 / +1, restart single or double file, pit road open or closed, **Clear all** (every driver's penalties; asks first), and while gridding, hold the grid 2, 5 or 10 minutes or start now. To move to the next session, type `!advance` in iRacing's chat yourself; there's no button for it, on purpose.

![The race control panel under Standings](images/race-admin-panel.png)

- Buttons and questions stay at the overlay's text size, since you press them while driving; a long name goes onto two lines.
- Each command is typed into iRacing's chat and sent for you (keyboard controls pause for a split second; your wheel buttons keep working). A chip says **Sent**, then **Done**, or **Not taken** if iRacing didn't take it.
- **What you use** (same card) switches each action on or off. A greyed button says why when you click it (for example "only under caution").

---

## 12. Troubleshooting

| What you see | Try |
|---|---|
| Overlays don't show | They show only while you're in a session. Check **Hide overlays**, the overlay's **Shown on my monitors** switch, and **When it shows** (Only while driving hides it in the garage and menus). Arrange or Simulate shows them any time. |
| They vanished when I left iRacing | As designed: they hide 8 s after the session ends. |
| Clicking a tyre or pit icon does nothing | iRacing runs as administrator and the app doesn't: **Restart as administrator (pit clicks)** in the tray. Also check **Clickable tyres** is on. |
| A hotkey does nothing | Another program has it. Pick another in **Settings → Hotkeys**. |
| Text is hard to read | Raise the overlay's **Text size** or **Background**. |
| A name is cut off | Raise **Name width** on that Relative or Standings. |
| Fuel says it needs a clean lap | Drive one full lap without touching pit road. |
| The pit box strip's exit is dashed | First time on this track's pit road: it learns entry and exit as you drive through. |
| The Track map shows a plain line | That track's map isn't in your version yet; it comes in an update. |
| An overlay in OBS is blank | Is the app running? Is "Shutdown source when not visible" off? Right-click the source → **Refresh**. |
| Race admin says "Not taken" | You may not be an admin of this session (the host has to promote you). Try **Admin typing test** in a session you host. |
| Update ready, but nothing happened | Click **Restart now** (app window or tray); it shows Restarting…. It never restarts while you might be driving. |
| "Windows protected your PC" | The app isn't signed yet: **More info → Run anyway**. |

### This manual, and sending your logs
**Settings → About and help → User manual** opens this manual. If something goes wrong, **Settings → About and help → Send logs** puts a zip of the app's logs (today's included) on your Desktop and says where it saved it. Send it to 76SHARKY however you like. It has no layouts, passwords or anything else of yours, just what the app did. **What's new** (also there) lists every change.

![Settings, About, Send logs](images/send-logs.png)

