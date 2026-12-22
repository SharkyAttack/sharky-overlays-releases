# SHARKY Overlays: user manual

*Covers version **0.4.301** of the public test version. Settings → About and help → What's new lists every change.*

SHARKY Overlays shows live iRacing information on your monitors while you race: Relative, Standings, Inputs, Fuel, a Track map and more. The overlays sit on top of iRacing, you click straight through them, and they **never take the keyboard from iRacing**. If you stream, the same overlays can go into your own OBS scenes.

It's a test version. Please tell 76SHARKY what works and what doesn't (see **Sending your logs** at the end).

---

## 1. Install, update, uninstall

### Install
1. Download **SharkyOverlays-win-Setup.exe** from the releases page: https://github.com/SharkyAttack/sharky-overlays-releases/releases/latest
2. Run it. Windows may say **"Windows protected your PC"**, because the app isn't signed yet. Click **More info**, then **Run anyway**.

3. It installs for your Windows user only (no admin needed) and opens. You'll find **SHARKY Overlays** on your Desktop and in the Start menu, with a shark-tooth icon.
4. If your PC lacks Microsoft's **WebView2** runtime (some Windows 10 editions), the installer adds it first; if the app window still says it's missing, use its button to Microsoft's page, install it, and restart the app. The overlays keep running meanwhile.
5. **Run iRacing windowed or borderless,** not exclusive fullscreen (iRacing's graphics options). In exclusive fullscreen the overlays can't show on top of it, or iRacing flickers or drops out of fullscreen. **Overlays → All on my monitors** reminds you.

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
- **Start with Windows** (Settings → App) starts the app quietly in the tray when Windows starts.
- **The first time,** the app starts with **no overlays**: Home and Overlays say **No overlays yet** with **+ Add Overlay**, so you pick the ones you want and where they go (section 3, Adding overlays). Nothing shows over iRacing until you add one. Updates keep the overlays you already have.
- Home's **Get set up** list offers Simulate, administrator mode, this manual and (optional) the **Auto fuel chat line** (section 4, Inputs). **▶ Simulate** asks you to add an overlay first if you have none.
- **Changed your monitors?** Plug in, unplug or rearrange a monitor, or change its resolution or scaling, and the overlays, Arrange and Settings follow at once, with no restart. An overlay from a missing monitor waits on the main one and goes back when that monitor returns.
- **When overlays show:** only while you're in an iRacing session. They hide 8 seconds after you leave. To see them without iRacing, use **▶ Simulate** (section 5).

### The app window
The icon bar on the left has the places:
- **Home:** is everything ready (iRacing, overlays, recording), a **Health** line ("✓ All good" or what's wrong, with a button that fixes it; "couldn't save" if the app fails to write a file to your disk), this session's position, best lap, iRating change and incidents, quick buttons, recent sessions and a short set-up checklist.
- **Overlays:** your monitors drawn to scale with every overlay on them, the **Themes**, one page per overlay with all its settings, and **+ Add overlay**. The **eye** on each overlay's row in the list turns that overlay off on your monitors (and in Arrange) without removing it: its monitor window closes, its settings are kept, and its VR panel and OBS page keep working if they're open. So eye off with its VR panel open means **VR only**. Off rows are dimmed, and the overlay page's switch reads **Shown** or **Off**. Click it again to turn it back on.
- **OBS links:** every overlay's link for OBS, and the **Can OBS see it?** check (section 8).
- **Race data:** your sessions, fuel and distance, driver tags (section 7).
- **Tools:** **Rig health**, **Self-test** and **VR** (sections 9 and 10).
- **Hotkeys:** every hotkey in one place, and the chat lines (section 6).
- **Settings:** administrator mode, Start with Windows, units, race positions, monitors, **Series and league names** (in Settings → App: where the Series chip's names come from; your copy uses the **built-in list of official series**, and league names only come from a names file), and **About and help** (this manual, What's new, **Logs for 76SHARKY**, and **Open this app in your web browser**: the same pages as the app window, handy on another monitor; the app must be running, and it works on this PC only).

The **top bar** has the Layout picker, the Car picker, **▶ Simulate**, **✎ Arrange on monitors**, **Hide overlays**, **Units** and **⏻ Quit**.

![The app window on Home](images/app-home.png)

---

## 3. Placing your overlays

### Arrange
Press **Alt+Shift+B**, click **✎ Arrange on monitors**, or click the round **pencil** button on your main monitor.
- Every overlay shows with a dashed yellow frame, with made-up numbers if iRacing is off.
- **Drag** to move (it snaps to monitor edges and other overlays). Drag the **right edge**, **bottom edge** or **corner** to resize; the overlay redraws as you drag. Standings fits the box you drag and never grows past it when you let go: its width sets the text size, and when the box is too short it follows Standings' **When everyone doesn't fit** setting (with **Shrink text first**, the text steps down before whole rows go; with **Cut other classes**, rows go straight away). Your row always shows.
- **Side spotter:** each glow has a grip on its inner edge: drag it to set the width (10–60 % of the monitor, in 1 % steps, both glows together). The glow stays full height on the screen's edge; drag its middle to move it to another monitor.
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

### Windows display scaling
On a monitor set above 100 % in Windows display settings (common on 4K and laptop screens), overlays are drawn at that scaling, so they look the same size as on a 100 % monitor. Your saved sizes don't change, and OBS pages aren't affected. Switch it off in **Settings → App → Follow Windows scaling** (on to start). Each overlay's Theme card says the size it's drawn at on that monitor.

### Units
The **Units** button in the top bar (and the tray) sets **Metric**, **Imperial** or **Both** on every overlay at once. The first click on **Both** keeps your current unit as the big one; click Both again to swap them. Choosing Both on one overlay's page works the same way. A new install starts in **Imperial**; your own choice is always kept.

### Themes
Seven themes; each overlay can have its own, or pick one and press **Use for all** on **Overlays → Themes**. New overlays start in **Worn Out Racers** (or, if all your overlays share another theme, in that one); overlays you already have keep theirs.

| Theme | Like |
|---|---|
| **Pit Wall** | A calm timing screen: dark graphite, white numbers, colour only where it means something. |
| **SHARKY** | 76SHARKY's brand: soot panel, bone, blood red, lime and orange, a checker strip, the shark tooth. Choose its title font and checker size on the Themes page. |
| **SHARKY Bone** | The same on a bone (paper) panel. |
| **Kerb** | A broadcast timing tower: every row its own capsule. |
| **Worn Out Racers** (the one new overlays start in) | Navy glass with red, white and blue stripes. |
| **ZachB Racing** | Zach B's charcoal, cream and orange, shaped like his logo: an orange band and a peach outline, pills round on the left. Inputs' wheel and your car on Track map show Zach's badge, and his sunglasses go on at the race's green flag. |
| **ZachB Racing light** | The same on a light plate. Keep **Background** at 80 % or more so it reads over a dark track. |

![The themes on the Themes page](images/looks.png)

---

## 4. The overlays

**Every overlay** has, on its page: its **Theme**, **Text size** (60–160 %), **Width** and **Height**, **Background** (how see-through; text stays bright), **Units** (on overlays that show any), **Colours** (the theme's, or any colour you pick) and **When it shows** (**Only while driving**: in the car on track; or **In & out of the car**: the garage and menus too). Hover any setting for help, or type in **Find a setting**. The page's preview sits over a background you pick (Tarmac, Sky or Grass):
- **Preview** (beside the backgrounds) shows the overlay's other states with made-up data: for example Inputs on pit road or with the limiter off, Relative with a flag, Standings' and the Lineup's race admin views, the Lineup's ⚙ Settings and a race in progress.
- **Practise with the buttons:** on Standings', the Lineup's, Inputs' and the Pit stop's pages, the preview's buttons work: race admin, the Woodpecker, the handicap race, the tyres, fuel and service. A **Would send** box beside it shows exactly what each click would send to iRacing, and nothing is sent. **↺ Reset preview** starts the sample over.
- **Size:** Fit, 50, 75, 100 (real size) or 150 %, or drag the **↕ drag to resize** grip on the preview's bottom edge to make it bigger or smaller. Each overlay remembers its own; double-click the grip (or press **Home** on it) to go back, and **↑ / ↓** work too. It changes the preview only.
- Cards whose settings change what an overlay does rather than how it looks (When it shows, race chat lines and waits, Clickable tyres…) say they don't show in the preview.
- Only the preview changes, never the real overlay, iRacing or chat.

Under the settings, a **How to use** card says in a few lines what the overlay is for and what people miss, with a link to its part of this manual; **Hide** folds it to one line.

![An overlay's page: preview and settings](images/overlay-page.png)

| Overlay | What it shows |
|---|---|
| **Relative** | The cars just ahead of and behind you on track, with gaps; lap-ahead and lap-behind colours; who's talking on the radio; iRating coloured against yours. |
| **Standings** | Every class with its SOF and laps; live race positions; pit stops, gaps, fastest laps; every driver, fitted to its monitor. |
| **Inputs** | Pedal trace and bars, a wheel that turns with yours, gear, speed, pit limiter, tyre temperatures and wear, clickable tyres and pit icons, a pit box strip, a shift-lights strip. |
| **Fuel** | Fuel and how many laps it lasts, race laps left, what to add at the next stop, the pit window, average / last / last 5 / last 10 rows, min / max, Target 1 and 2. |
| **Fuel laps** | Fuel's recent-laps list as its own overlay; it names laps left out as start, pit, caution, tow or outlier. |
| **Odometer** | Distance driven: this car's total, this session, since your stream started, or every car you've driven, in km or miles. |
| **Track map** | The track with every car in its class colour, you highlighted, the cars ahead and behind ringed, sectors, PIT IN / PIT OUT, an optional wind dial and name tags. |
| **Side spotter** | A soft glow from the outer edge of your left or right monitor while a car is beside you (another colour for two or more). Also on pit road, and a warning when you rejoin. Dark in qualifying. |
| **Delta** | Your live gap to a reference lap (your best, session best, last lap, iRacing's optimal…), green when faster. **Alt+Shift+D** steps through the references. |
| **Sectors** | Your lap in sectors: purple (fastest in class), green (your best), yellow (slower); your last lap and your optimal. |
| **Shift lights** | Lights that fill with the revs, from each car's own shift points. |
| **Pit stop** | Pick tyres, fuel and service for your next stop without leaving iRacing. |
| **Session timer** | The whole event's time left, then each part (practice, qualifying, warmup, race): done, running with its time left, or still to come. |
| **Data** | Up to 10 of the bar readouts in a column (series, car, setup, track, fuel, laps, temperatures…), under your own title. |
| **Lineup** and **Lineup · my spot** | For handicap races in a practice session: who lines up where, and how big each gap should be (section 12). |

![Delta, Sectors and Shift lights](images/delta-sectors-shift.png)

### Relative and Standings

![Relative](images/relative.png)

- **Columns:** pick a preset (Full, Compact) or switch any column on or off yourself (a new Standings starts on **Custom**, with the same columns as Full; an existing one keeps its preset), then drag them into any order in **Column order**, which starts open on every overlay page that has it.
- **Header and footer bars:** up to 4 small readouts each (laps, time left, position, SOF, incidents, fuel, **Laps left**, **Fuel time left**, **Spare at flag**, **Per lap** and **To add** on your fuel, which match the Fuel overlay exactly (To add is Fuel's Add at next stop: "Full tank" or "No stop" included; laps of fuel always round down, so 4.96 reads 4.9), brake bias, **Track temp** and air temperature…). **Series** shows the series and session ("SERIES · FIA F4 Fixed · Race"): official series are named from a list that comes with the app (this season's series, refreshed each season); hosted sessions and test drives show just the session ("SESSION · Practice"); long names use a short form, then are cut with "…". **Setup** (your monitors only, never on stream) shows your setup file's name without folder or .sto, with "*" when it's changed since loading ("SETUP · GT3 Spa Q*"). **Car** (in Car controls) shows your car's short name ("911 GT3 R"). The **Track** group has **Track name** (TRACK), **Track layout** (LAYOUT) and **Track and layout** ("Spa · Grand Prix"). In the **Header bar** and **Footer bar** cards, hover a readout in a slot's list (or the slot itself) to see what it shows. The **Session** chips (0.4.178) are Event left, the running part (labelled QUALIFY, RACE…), Practice, Qualify, Warmup, Race, and the track and PC clocks. **Water temp** and **Oil temp** turn yellow near the car's limit and red when iRacing warns. **Oil pressure** and **Fuel pressure** turn red while iRacing's pressure warning is on, and **Engine warnings** reads OK, or the warning that's on (OIL P, WATER, OIL, FUEL P or STALLED, with "+1" when there are more); they read the same as Inputs' Engine part. The **flag banner** shows the current flag above the overlay.
- **Standings → Show:** every driver, or just the top and the cars around you: **Top of my class**, **Cars around me** and **Top of other classes** each go up to 30, or **All**. With other classes on All, **Fit other classes: Auto** still shrinks them when the room runs out; on **Fixed**, All shows every car. It lists everyone who has been in the session: drivers not out on track are dimmed, and the Track column says where they are (**Pit road**, **In stall**, **To pits**, **Off track** or **Garage**; after a race, **Left** for a driver the results mark as disconnected; live, iRacing shows a driver who left the same as one in the garage). When everyone doesn't fit, drivers who aren't out go first, then the text shrinks, then other classes fold up; your row always shows.
- **Race positions** (Settings): **Live** follows the cars on track; **iRacing's official** changes only at the line.
- **Start** and **Places +/−** count in your class: Start is your class place at the green flag (before it, iRacing's grid), and Places +/− is how many places you've gained or lost in class since. Classes show in one order everywhere, fastest first. A gap the app can't measure shows "—".
- **Int and Gap outside a race:** in practice, qualifying, warmup and testing they show the best-lap difference ("0.432"), or "—" for a driver without a timed lap, and laps behind shows "—". In a race they work as before ("1L").

![Standings with two classes](images/standings.png)

### Inputs
- **Wheel:** pick its shape: Round, GT, Formula, the shark tooth, the WOR shield, the **SHARKY mascot** (its head in a ring in the theme's accent colour, with a gap at the top for straight ahead), **ZachB badge** and **ZachB badge, no glasses** (in the ZachB themes the default wheel is the badge, with sunglasses off in practice, qualifying and warmup and on from the race's green flag; a wheel you pick yourself stays as you picked it), or **Custom…**, a picture of your own wheel (PNG is best; WebP, JPG, BMP and GIF work). Custom… takes a **Before the race** picture and an optional **Race** picture, which takes over at the race's green flag (the way Zach's sunglasses go on); remove the Race picture to go back to one. It turns with your steering, on your monitors and on stream. For your own pictures, the **Your picture** card (**Settings for** picks which one) sets which way is straight ahead, whether it fills the circle, its size, the top mark, and where it turns (drag it in the preview). The picture stays on your PC.
- **Parts:** a new Inputs starts with every part on (weather, wind, trace, pedal bars, FFB bar, wheel, gear and speed, tyres, shift lights strip, engine). Switch each on or off and change their order in the Parts card. With gear and speed off, the pit limiter moves under the wheel; with the wheel off too, it shows in the trace's corner.
- **Pit limiter tag:** says **PIT LIMITER ON** while your limiter is on, and **PIT LIMITER OFF** (flashing) on pit road without it (beside the FFB reading the short forms are PIT LIM ON / PIT LIM OFF / AUTO LIM). It says **AUTO LIMITER** when iRacing's auto pit limiter is working for you (the app sees it come on by itself at pit road, or set **Auto pit limiter: I use it**; **Detect** is the start, **I don't** turns it off). Then **PIT LIMITER OFF** waits a second on pit road before flashing; otherwise it flashes at once. iRacing only allows the auto limiter in Official sessions rated C and below and in test drives, so in a hosted session the tag says PIT LIMITER ON or OFF.
- **Engine** (a part; on in a new Inputs; in one you already had, switch it on in **Parts**): water and oil temperature (yellow near the car's warning point, red when iRacing warns), oil and fuel pressure in bar or psi (red while iRacing's pressure warning is on; a stalled engine reads 0) and iRacing's engine warning lights, shown only while they're on (water temp, oil temp, oil pressure, fuel pressure, stalled). Each reading has its own switch. "—" means this car doesn't report it.
  - **Engine layout** (Engine card): **Stacked** (to start: the readings one under another, so the part is narrow; a warning with no reading of its own, like STALLED, shows as one chip by the first label) or **Side by side** (two columns, temperatures over pressures, so it's shorter).
- **Side spotter edges** (a switch under **Parts**; on for every Inputs on your monitors, new or saved; off on the OBS page you get from **Copy OBS link**): the left or right edge of the Inputs box lights when a car is beside you, as the Side spotter lights your screens (yellow for one car, red for two). It works without the Side spotter overlay. Both edges glow faintly when you're level with a car on pit road (iRacing doesn't say which side there), and flash red when you're off track or stopped and a car is about to reach you (always on: wait for it to pass). **Cars beside you** and **Pit road** have their own switches. Dark in qualifying.
- **Tyres:** colour = heat against the car's tyre window, height = tread left. iRacing only measures them in your pit stall, so they show **AT THIS STOP**, then **LAST STOP** on track.
- **Click a tyre** to change it (or keep it) at your next stop. The **pit icons** beside them switch auto fuel, tear-off and fast repair.

- **Auto fuel** needs a one-time setup: in iRacing, go to **Settings → Keybinds → Text Chat** and, under **Quick Text Chat**, type `#!autofuel$` into a line you don't use (or replace one you don't need). Then pick the same line under **Auto fuel chat line** in Inputs' Tyres & pit buttons card (or on the Hotkeys page; it's the same setting): **Line 1 (top)** to **Line 15 (bottom)**, counting from the top; the key beside it doesn't matter.
- **Fuel button does** (same card) picks what the fuel can does when you click it:
  - **iRacing auto fuel** (**A**): switches iRacing's own auto fuel on and off, through that chat line;
  - **Full tank** (**F**, what a new Inputs starts with): sets the pit fuel to fill the tank; click again to clear it;
  - **SHARKY auto fuel** (**S**): the app sets the pit fuel every lap, enough for the next stop plus this track's **Spare laps** (see Fuel, below), the same as letting the Pit stop overlay set the fuel every lap.

  The small letter in the can's corner says which one it is, and lights while it's on; rest the mouse on the can to see it in words. It's new, so tell 76SHARKY how it goes.
- **Pit box strip:** on pit road, a strip shows pit entry and exit, your box and you, counting down to your box ("BOX 42 m"); green IN BOX, red PAST. The app knows many tracks' pit roads already; on a new one it **learns the pit entry and exit the first time you drive through**, only from the part you actually drove, and until then the exit is a guess, drawn dashed. If a learned pit road can't be right, the app ignores it and shows the dashed guess again. On a track it hasn't learned yet, the strip doesn't show on your very first drive out of the stall or garage; after one drive into pit road, that track is remembered.

![Inputs with tyres and pit icons](images/inputs.png)

![The pit box strip on pit road](images/pit-box-strip.png)

### Pit clicks and race admin need administrator mode (if iRacing uses it)
If you run iRacing **as administrator**, the app must be too, or Windows blocks the clicks. The app only warns you when iRacing really runs at a higher level than the app; otherwise it just tries the clicks. When a pit click can't go through, the overlay always says why. Home's **Health** line and **Settings → Health → Pit clicks reach iRacing** say so too: "iRacing runs as administrator: restart the app as administrator". Fix it with **Restart as administrator** (for pit clicks and race admin) in the tray, or turn on **Settings → App → Always start as administrator** (Windows asks once).

### Pit stop overlay
Add it with **+ Add overlay → Pit stop**.
- **Tyres:** click a tyre (or a side, or all four, as the car allows) to change it; **NEW ✓** will change, **KEEP** won't, **…** waits for iRacing, **N/A** can't. Each button also shows the tyre's heat, temperatures and wear. The **sets left** show big in the middle (∞ when unlimited, a red 0 when none are left). **Quick choices:** All, None, Fronts, Rears, Lefts, Rights.
- **Fuel:** **ADD FUEL** ticks fuel for the next stop; set the amount with **−5 −1 +1 +5** L (or gallons), or a quick pick (**Next stop**, **+N laps**, **Full**). You can let the app set iRacing's pit fuel every lap, or use iRacing's own auto fuel (**AUTO FUEL** uses the **Auto fuel chat line** set in an Inputs overlay's settings, even if that Inputs isn't showing, and says where to set it if there's none).
- **Service:** **TEAR-OFF** and **FAST REPAIR** (with how many are left).
- A new car's tyre rule (each tyre, sides only, all four) is learned from what iRacing does after your first clicks.

![The Pit stop overlay: tyres, Fuel and Service](images/pit-stop.png)

### Fuel
- **Click any row** (Average, Last 5…) to make it your strategy; the header and pit window use it.
- **Row names** (Rows card): **Full** (Average, Last 5…) or **Short** (AVG, LAST, L5, L10, MIN, MAX, T1, T2) for a narrower Fuel.
- **Time until empty** (a switch in the Header card): under the fuel, how long it lasts ("~32:10 until empty") with the race laps left.
- **Race laps left in a timed race** is one estimate shared by Fuel, the laps chips, Relative's header and Standings' class line, so they always agree. It uses iRacing's own count when it has one, else the leader's recent laps and the time left (counting the lap the leader finishes after the clock runs out), else your own pace. A lapped car is shown one lap fewer, and caution and pit laps don't drag the pace down. Fuel says which it used, for example "~11.90 race laps left · leader's pace · 1 lap down" (or iRacing, your pace, caution); Standings' class line shows a whole number ("L11 / ~18").
- **Cautions and green-white-checkered (GWC)**, in timed and lap races: under a caution, laps left counts down when the race counts caution laps and holds when it doesn't ("caution" or "caution, laps held"). iRacing doesn't say which, so the app learns it from iRacing's own counts and holds until then, the fuel-safe side ("caution, held: rule unknown"). When the race has GWC on, laps left shows what a GWC could add ("GWC: up to 4 more") and moves live with each attempt ("GWC 1 of 3", "GWC 3 of 3, last"); once the limit is used, "GWC limit: ends under caution". A lapped car is never tagged "lap down" in a lap race.
- **Spare laps** (Fuel's page → Pit stop card, 0 to 10): how many extra laps the "+N laps" figure adds. There are two: **road** (1 to start) and **oval** (3 to start), and the app uses the one for this track, in Fuel's header, the pit fuel and SHARKY auto fuel.
- **Header blocks** (Header and gauge card → Header): **Add at next stop** and **Add with spare laps** (the +1 LAP block; +3 LAPS on ovals) each have a switch, both on to start; with one off, the other blocks share the width. The table always spreads across the whole overlay.
- **Left over** can show fuel, laps ("+~1.8 laps") or both; the header's spare at the flag follows it.
- **Set iRacing's pit fuel** (Off, Next stop, +N laps): the app keeps iRacing's pit fuel at that amount, never while you're in your box.
- **Target 1 and Target 2** (the **Targets** card): each is **Auto** or **Stint**.
  - **Auto** (to start): Target 1 is the laps this tank lasts at your Average, Target 2 one lap more, each with the most fuel per lap that makes it.
  - **Stint:** set its laps, say 20 (picking Stint on ◎ TARGETS starts it at the laps you've driven since your stop plus what the tank lasts; a Stint left at 0 means the same, and holds steady). It counts the laps you've driven since your last stop ("Target 1 · 5 / 20"), so its per-lap figure is what the rest of the stint needs; "20 / 20 ✓" when you've done it.
  - **FINISH** (Target 1): the most fuel per lap that gets you to the flag on what's in the tank now, with no more stops. **GWC finish** (Target 2): the same, plus **GWC laps** for a green-white-checkered finish. **GWC laps** (Targets card) is **From the race** to start (2 per attempt, up to 6; 0 with GWC off; 2 if the race doesn't say), or a number from 0 to 6 that you set, which stays; the overlay's − / + change it for this race only, and the dock shows the race's setting beside them ("11 + 4 GWC · race: 2 attempts"). Both follow the race every lap, move live when the finish moves (a caution or a GWC attempt), and stay on until you pick Auto or Stint; they're greyed until Fuel knows the race length.
  - **✗ can't make it:** when even your leanest clean lap this session won't reach the flag, the target's row says so and how many laps short ("Target 2 · finish + 2 GWC · ✗ can't make it · 1.7 laps short").
  - Target numbers turn green when your last lap used no more than them, red when it used more.
- **◎ TARGETS:** a pill on Fuel's header (on to start; the **Targets button** switch in the Targets card hides it) that opens a dock under the table, to change each target (**AUTO** · **STINT** · **FINISH** for Target 1, **GWC** for Target 2, with − / + for the laps) and this track's Spare laps while you drive. It closes by itself after 10 seconds. Your monitors only.
- Fuel per lap comes from clean laps, remembered per car and track: start, pit, caution, tow and outlier laps are left out, and the lap list says which. The **Last lap** row is your last clean lap. Until you've done one, Fuel says it needs a clean lap. After a caution, "until empty" and Fuel time left don't run long.
- **Wet and dry are kept apart:** Fuel remembers up to 20 clean dry laps and 20 clean wet laps for each car and track (laps from before this version count as dry). A lap is wet when iRacing calls the track lightly wet or wetter for the whole lap (damp counts as dry); a lap where it changed counts as neither.
  - **On a wet track** Fuel and every fuel figure (the bars, Pit stop, the stream) use your wet laps, and Fuel shows a blue **WET** tag (dim until you have 3 wet laps).
  - **No wet laps yet?** It uses your dry laps as a guess: the figures are dimmed with "~" and the tag reads **WET · from dry laps**.
  - It switches at the line, after the first lap that's wholly wet (or wholly dry again).

![The Fuel overlay](images/fuel.png)

### Track map
- Maps for **every iRacing track** come with the app. If you ever drive a track without one, it shows a plain line and the map comes in an app update.
- **Name tags** (Cars card, off to start): each driver's name follows their car (their league nickname if the session has one, otherwise a short name like "J. Smith"). Your car has none; where names would overlap, the ones further from you hide.
- **Your car** (Cars card): **Theme default** (the shark tooth in SHARKY themes, the WOR shield in Worn Out Racers, Zach's badge in the ZachB themes, a dot elsewhere), **Dot**, **Shark tooth**, **WOR shield**, **ZachB badge**, your car's make logo, or **Custom…**: a picture of your own, cut to a circle and kept through updates, with an optional second **Race** picture that takes over at the race's green flag. A picture you pick stays when you change theme; only Theme default follows the theme.
- Also: corner numbers and names, start-finish, sector colours, **PIT IN / PIT OUT**, the safety car, **Rotate**, a **Track thickness** slider and a **wind dial**.
- **Colours** card: **Car dots** (Auto: class colours with several classes, your theme's car colour in a one-class race, so the cars stand out from the corner names; or Class colours, or one colour of your own), **Car numbers** (Auto picks dark or light per dot), **Corner numbers**, **Corner names** (quieter in a one-class race) and **My car** (the ring and pointer that mark you).

![The Track map with name tags](images/trackmap-name-tags.png)

### Side spotter
It glows in practice, warmup and races (heat races too) and stays dark in every qualifying session (open, lone and heat qualifying), so it doesn't distract on a hot lap. Its own settings: which monitor each glow uses, width, strength, the two colours, pit road, the rejoin warning, and **Try it** to see the glow for 3 seconds.

![The Side spotter's Where it glows card, with Try it](images/side-spotter.png)

### Delta
- Your live gap to a reference lap, big: **minus** and green when you're faster, **plus** when you're slower, with ▲ gaining or ▼ losing and a bar that grows as the gap does.
- Pick the reference under **Reference laps**: **Best ever** (your fastest clean lap in this car at this track, recorded by the app), **Session best**, **Last lap**, or iRacing's optimal and best laps.
- **Alt+Shift+D** steps through the references while you drive; **Off** hides Delta until the next press.
- Only clean laps count towards Best ever (line to line, no pit road, no incidents), and never from a replay. When a lap doesn't count, Delta says why.

### Sectors
- Your lap in the track's sectors, coloured as on TV: **purple** is the fastest anyone in your class has done this session, **green** your best, **yellow** slower.
- Rows: **This lap** (the sector you're in counts up), **Last lap** and **Best**: your best in each sector, and their sum, your optimal lap.
- **Show:** times, or each sector as a gap to your best.
- Only clean laps count towards bests: no pit road, out laps or resets.

### Shift lights
- A row of lights that fills as your revs rise, from your car's own shift points: green, yellow, then red. At the shift point they all change colour; past the blink point they flash.
- It switches by itself when you change car. Each car's points are remembered from the first time you drive it; cars you haven't driven yet use the app's built-in shift points.
- **Your cars** (on its page) lists them; **Edit** sets your own first light, shift point or blink for a car, and **Reset to iRacing's** clears it.
- 6 to 16 lights, or the **Bar** or **Flash** style.

### Odometer
- How far you've driven, one meter per overlay: this car's total, this session, since your stream started, or every car you've driven (all your time with the app), in km or miles.
- Want km and miles? **+ Add the same meter in miles** (or km) on its page puts a second Odometer just under this one.
- Its distance is also a readout for Relative's and Standings' header and footer bars.

### Session timer
New in 0.4.178 and not tried in a session yet, so tell 76SHARKY how it goes.
- **At the top:** the whole event's time left: the running part plus every part still to come, with iRacing's short gaps between them (shown with "~" when it's an estimate). "Event over" after the last part.
- **A row per part,** in iRacing's order: **done** (Done ✓, or hidden if you set **Finished parts: Hide**); **running**, with its time left in bold, the warning colour in its last 2 minutes, and a thin progress line; **to come**, with its length and when it starts ("in ~12:30"), as **Upcoming parts show** says.
- **Races set by laps:** "Leader lap 12 / 30 · ~29:40" (the time worked out from the leader's usual pace), or the laps only (**Lap races show**). "Final lap" at the end.
- **Practice or qualifying with both a lap count and a time limit** (for example official lone qualifying): it counts down the time, and an upcoming one shows "8:00 · 2 laps".
- **Clock row** (off to start): the time of day on track, your PC's clock, or both; 12 or 24 hour follows Windows unless you set it.
- **Colours:** the theme's stripe sits under the event clock, and practice, qualifying, warmup, race and heat names each have their own colour (also on the Session chips); change them on the Session timer's page.
- The same timers and clocks can go on Relative's and Standings' **header and footer bars** as Session chips.

### Data
New, and not tried in a session yet, so tell 76SHARKY how it goes.
- **Your pick of readouts in a column:** 1 to 10 of the same readouts as Relative's and Standings' header and footer bars, chosen in the **Chips** card. A new Data overlay starts with **Series**, **Car** and **Setup**.
- **Show labels** (on to start) puts each readout's name with its value; off shows just the values.
- **Title text** (Theme card, up to 32 characters) names it everywhere in the app, Your overlays included. Add as many Data overlays as you like, each with its own title.
- **On stream** the Setup readout is left out, as on the bars.

---

## 5. Simulate

**▶ Simulate** (top bar, Home or tray) shows your overlays on a still scene while iRacing is closed, with drivers from 76SHARKY's league (made-up speeds and ratings): **On track**, **Pit road** or **In the garage**, in the car picked in the top bar. Nothing moves, nothing is sent to iRacing and nothing is counted. An amber **SIMULATING** band shows it's on; **■ Stop** ends it, and so does starting iRacing.

![The SIMULATING band](images/simulate.png)

---

## 6. Hotkeys

Every hotkey has its own place: **Hotkeys** in the icon bar on the left, between Tools and Settings. The keys are in cards by the overlay they work on: **App**, **Standings · Race admin**, **Lineup · Handicap race**, **Inputs · Pit stop**, **Delta** and **Rig health**. Each card links to its overlay's page. **Find a hotkey** filters the list as you type.

These have a key to start with:

| Keys | Does |
|---|---|
| **Alt+Shift+B** | Arrange overlays (and finish) |
| **Alt+Shift+H** | Hide / show overlays (the stream's graphics stay; a handicap race or race admin keeps running while they're hidden) |
| **Alt+Shift+D** | Next Delta reference |
| **Alt+Shift+M** | Mark this moment for Rig health |
| **Alt+Shift+A** | Race admin tools on / off (when you host) |
| **Alt+Shift+G** | Start a handicap race (when you host; does nothing while one is running) |
| **Alt+Shift+X** | Cancel the handicap race at once |
| **Alt+Shift+L** | Post the lineup to iRacing's chat (when you host) |

**All the others start Not set,** so nothing clashes with your own iRacing keys, button box or other programs; each card's title says how many aren't set. Set only the ones you need:
- **App:** **Yes** and **No**, to answer a question an action asks before it's sent.
- **Standings · Race admin** (with race admin on): **Throw a yellow**, **Caution laps +1 / −1**, **Restart: single / double**, **Pit road: open / closed**, **Clear all penalties**, **Hold the grid 2 / 5 / 10 min**, **Start now**, **Woodpecker on / off**, and for the picked driver (below) **Drive-through**, **Clear penalty**, **End of line**, **Wave around** and **Mute / allow chat**.
- **Lineup · Handicap race:** **Start only**, **Restart**, **End now**, **Laps / time + / −**, **Laps ⇄ Time**, and for the picked driver **Send to back**, **Leave out** and **Put back in order**.
- **Inputs · Pit stop:** **Tyre LF / RF / LR / RR** (each switches), **All four tyres**, **No tyres**, **Tear-off**, **Fast repair**, **Fuel: full tank**, **SHARKY sets the fuel** and **Auto fuel on / off**.

**Setting one:** **Set…**, then press the keys (Esc cancels); **×** clears it; **Default** puts back its original key; **Reset to defaults** at the bottom does every hotkey (it asks first). Each row says how it stands, in words: **Works**, **Not set**, **In use by another program** (it starts working by itself once that program lets go), or **Also used by** another hotkey here (neither works until you change one). **Last:** under the intro shows the last hotkey you pressed and what happened ("sent", or why not), so you can check a key without looking at the overlay. Settings → Hotkeys is just a link to this page.
- **A lone F key (F1–F12) or a plain letter can't be a hotkey:** the app would get it before iRacing, so that key would stop working in iRacing. Use a combination with Ctrl, Alt or Shift (Shift+F-keys are fine). If you had one, the page says so and uses the default until you change it.
- **Wheel buttons** can't be set as hotkeys directly. To use one, have a Stream Deck, or your wheel's own software, send the key combination.

### Running a race without the mouse (VR)

In a headset, or with OpenKneeboard, you can't click the overlays. Hotkeys work while iRacing is in front, in VR and with the overlays hidden, so you can run a race from them:
- **The picked driver:** **Pick next driver** picks the car just behind you, **Pick previous driver** the car just ahead; more presses move down or up the list (skipping you) and wrap round at the ends. The picked row gets an outline in the theme's admin colour and a **▶**, and the race panel says **Picked: #12 …**. Standings and the Lineup share the one pick. It goes after 10 seconds without a press, when race admin goes off, or when the session changes. Then press a driver hotkey, such as **Drive-through** or **End of line**.
- **What asks first still asks:** the question shows on the panel as usual; press **Yes** (or click) within 5 seconds to send it, or **No** to drop it. If the overlay isn't showing anywhere, an action that asks is refused instead (it has nowhere to ask), and the note says so.
- **Admin hotkeys need race admin on**, and a control that's greyed out right now (Caution laps outside a caution, for example) does nothing on its hotkey either, and says why.
- **With the overlays hidden,** actions that don't ask are still sent; the result shows in the tray icon's tooltip and on the page's **Last:** line.
- **Try it safely first:** on Standings' or the Lineup's page, click the preview. **↑ ↓** pick a driver, then a letter: on Standings **D** drive-through, **C** clear penalty, **E** end of line, **W** wave around, **M** mute; on the Lineup **B** send to back, **O** leave out, **I** put back in. A list under the preview shows them while it has focus. Each press shows what would be sent, or why it's refused; nothing goes to iRacing. (The preview uses letters because your real hotkeys never reach the app's own window: Windows takes them first.)
- **Never on a hotkey:** Disqualify and Remove from session (they can't be undone). They stay in the driver menu.

**The chat lines** (the iRacing Quick Text lines the app sends: the Woodpecker's and Auto fuel's) are on the Hotkeys page too, in their overlay's card. Each is one setting: change it there or on the overlay's page, and both show the change.

---

## 7. Race data

The app keeps what it sees while you drive:
- **Sessions:** each session you drive with the app running, with your finish, laps, best lap, incidents and distance.
- **Fuel:** one row per car and track: **Dry per lap**, **Wet per lap**, best clean lap, **Clean laps** ("18 dry · 4 wet") and when you last drove it. **Conditions: All | Dry | Wet** (after the search) narrows it to dry or wet.
- **Distance:** the odometer's cards, plus distance per car with the tracks you drove it on.
- **Every table** here has a search box, a filter on each column (the funnel ▾) and sorting (click a column's heading).
- **Drivers & tags:** tag drivers you want to recognise (friends, people to watch). Tags show as small pictures after their names in Relative and Standings: word tags like Dangerous, Clean or Hot Lapper have their own picture, in full colour in every theme; Real life tags and tags you make yourself show their group icon. Use **+ Tag a driver** and tag them by name. If a save fails, it says "Couldn't save your driver tags". **Manage tags** opens a box under the drivers list: rename word tags or move them to another group (five coloured group buttons), and add **picture tags of your own** (choose a picture, name it, add it; the app keeps a small copy on your PC). On a word tag, **Change picture…** uses a picture of yours instead (PNG with a transparent background looks best), and **Use the built-in picture** goes back to the one that comes with the app (**Use the group icon** on a word tag that has no built-in picture).
- **Career** starts empty ("No history yet. Sessions you drive are recorded here.") and fills up as you drive with the app running.
- **Handicap races:** every race you've run as host (section 12), with each car's place, finish and laps.
- **Record every session** (Settings → App) keeps a recording of each session. Under it, two clean-ups (both off to start): **Keep only the newest 20 recordings** (5–100) and **Delete recordings older than 30 days** (7–365). They run after a session ends or when the app starts, only once iRacing's sim is closed, and never touch the recording in progress. Deleted recordings go to the Recycle Bin.

---

## 8. Streaming with OBS (optional)

Every overlay can be a browser source in your own OBS scenes. There's nothing to switch on:
- an **On stream** tab on each overlay. It starts with **Use on stream**: off, the app does no work for that overlay's OBS page, which stays blank; on, it draws it. Overlays you had before 0.4.245 start on, new ones off, and copying the overlay's OBS link turns it on. A broadcast mark in **Your overlays** shows which are on (overlays without a stream page, such as the Side spotter, have no On stream tab and never show one). Below it: the stream version, the same as your monitors unless you change something (a setting that differs shows "≠ monitors"), and its **OBS link** and size;
- the **OBS links** place in the icon bar: **Overlays on stream** lists every overlay's link (**Copy link**, or **Copy all overlay links**) with the size to give it in OBS, and **Can OBS see it?** below the list checks that OBS reaches the app.

**Adding an overlay to your own OBS scene:**
1. In **OBS links**, press **Copy link** on the overlay (this also turns on its **Use on stream**).
2. In OBS, select your scene, then **Sources → + → Browser**, and name it.
3. Paste the link into **URL**, and set **Width** and **Height** to the size shown beside the overlay.
4. Leave **"Shutdown source when not visible"** off.
5. Press OK. Change its stream theme on the overlay's **On stream** tab; OBS picks it up by itself.

**Can OBS see it?** shows "Seen from OBS" for each overlay once OBS has loaded it. The app must be running while OBS is open.

**Links copied before 0.4.245** (or typed by hand) don't name their overlay, so they keep running whatever **Use on stream** says. Copy the link again and paste it into the OBS source to let the switch control it.

![OBS links, Can OBS see it?](images/obs-check.png)

---

## 9. Rig health

**Tools** has extra tools that sit outside the overlays: **Rig health**, **Self-test**, **Send a recording** and **VR**. Each page starts with a short card saying what the tool is, what it does and when to use it, and ends with a **How to use** card.

**Tools → Rig health** finds the likely cause when you feel lag or a missed shift while you drive. Use it when a session felt laggy or a shift didn't go in.
- Switch on **Watch this session**: it records each iRacing session once a second (frame rate, data stalls, PC load, other programs, shifts, force feedback) until you switch it off, even after a restart. It's very light: about 1 MB an hour.
- Press **Alt+Shift+M** (or **⚑ Mark this moment**) when something feels wrong. It never takes the keyboard from iRacing.
- Afterwards the report opens on that moment with the likely cause (another window taking focus, and which one; data stalls; busy programs, one note per busy stretch; USB drop-outs; a shift that didn't get through, the app itself working above your PC's limit from the Self-test for a minute or more) and what was ruled out. It only blames a busy PC for a late read when the PC really was busy; a downshift that iRacing's over-rev protection refused is a note, not a fault; and shifts during a gap in iRacing's data aren't judged. A program's first reading in a watch only sets its starting point, so a session's first seconds don't show as busy; and when the PC is so busy that readings arrive late and bunched up, those readings are skipped instead of counted as extra busy seconds.
- **Learn my paddles** sets up the shift check (sitting in the car: Upshift and pull that paddle, then Downshift).

![Rig health: Watch this session and Mark this moment](images/rig-health.png)

- It only reads; it never changes iRacing or your other programs.
- **What a watch saves:** your PC's and iRacing's figures, the programs running, focus changes, USB devices and your shifts. No other drivers' names.
- **Your watches** are listed with **Delete** and **Delete all** (the one in progress is skipped). It keeps up to 40; past that the oldest goes to the Recycle Bin.

### Self-test

**Close iRacing's sim first** (its launcher can stay open). A warning box at the top of the page says so, with a live line saying whether the sim is running; **▶ Run the self-test** is greyed while it is, and a test stops if the sim starts.

![Tools, Self-test: the warning box and Run](images/self-test.png)

**Tools → Self-test** checks the app stays light on your PC. Use it after an update, after changing your layout a lot, or if the overlays feel slow. The app restarts and plays a race on your layout for about a minute (leave the PC alone meanwhile), then shows **App CPU**, **Memory**, **Graphics card**, **Overlay drawing** (for example "99 % of draws took 3.95 ms or less", against "99 % within 4 ms"; any draw over 50 ms gets a note splitting it into the drawing and the wait on the graphics card or screen) and **Inputs smoothness**, each passed or failed against its limit, and how busy the rest of the PC was. A line over its limit only because other programs kept the PC busy shows as **Advice** (amber), not a fail; so does a graphics card figure of 2 to 6 %. It plays your biggest recording (**Settings → App → Record every session** keeps one of each session you drive), or a made-up demo race if you have none yet. **Earlier runs** keeps every result with its version. The limits fit your PC: a short speed check sets how much slower than the reference PC yours is, and the drawing and CPU limits grow with it, within what still looks smooth. It runs once the app has settled (about 10 seconds after it starts with iRacing closed) and again before a self-test's race plays, never while you drive, and uses the middle of its last five readings, so one taken while the PC was busy doesn't change your limits. A PC less than 15 % slower than the reference keeps the reference limits.

### Send a recording
New, so tell 76SHARKY how it goes.

**Tools → Send a recording** packs one of your recorded sessions so you can send it to 76SHARKY, for example after something odd happened in a race.
- **Your recordings,** newest first: date, track, car, session, length and size, with a total line on top ("5 recordings · 442 MB · Open folder"). Each has **Show in folder**, **Zip to Desktop** and **Delete**.
- **Delete** asks first, then moves the recording to the Recycle Bin. It works while the sim runs, but is greyed for a recording still being recorded, saved or zipped.
- **Zip to Desktop** makes one file, for example "SHARKY recording 2026-12-02 Spa.zip": the recording, the app's logs from around that session (cleaned of personal details, as with **Zip logs to Desktop**) and a short summary of your PC. It checks there's room first, shows its progress, and has **Cancel**.
- **Not while you drive:** it's greyed while iRacing's sim runs, and if the sim starts during a zip, the zip stops ("Zip it again when you close the sim").
- **Privacy:** a recording includes everyone in that session as iRacing sent it: their iRacing names and IDs, car numbers and lap times. Send it only to someone you'd show that session to.
- **No recordings yet?** Turn on **Record every session** in **Settings → App**, where you can also have old recordings cleared out (section 7).

---

## 10. VR (OpenKneeboard)

Your overlays as panels in your headset, through **OpenKneeboard** (free; install it yourself from openkneeboard.com). Works with Pimax, Quest, Bigscreen Beyond, Index and others. Still new, so tell 76SHARKY how it goes.
1. **Tools → VR → VR check** says what the app sees (your VR software, SteamVR, OpenKneeboard) and what to do. It only reads.
2. **Add to OpenKneeboard** offers your overlays as SHARKY panels (**Remove** takes them out again). If OpenKneeboard isn't installed yet, it says so.
3. Restart OpenKneeboard, add a tab → **SHARKY** → a panel, and place it in OpenKneeboard's own settings.
- Each panel has every feature of its monitor version, made bigger to read in a headset, with a **suggested size** at 70 and 100 cm.
- **VR panels have their own sizes,** on each overlay's **In VR** tab (the third tab on its page): **Text size** (50–250 %), **Width / Height** in cm at 70 cm (Auto keeps the panel as small as its text needs), **Background** and, for the Track map, **Track thickness**. A live preview and a line saying how big to make the panel in OpenKneeboard are on the tab too. They start at Text 100 % and Background 90 %, not your monitor sizes. Everything else (rows, columns, options) follows your monitor version. The tab's preview shows the panel over a cockpit-like background; text under 100 % may be hard to read on Quest-class headsets.
- A panel shows only overlays in the layout you're using: if its overlay isn't in this layout, the panel says so (and **Tools → VR** warns you); add that overlay to the layout, or switch layout.
- **Standings in the headset** shows every driver, up to 40 rows, at full text size; the panel ends at its last driver and doesn't follow the Height you set for your monitor.
- **Close monitor windows while you're in VR** (Tools → VR, on to start): while an overlay's panel is open in your headset, its window on your monitors closes, which saves your PC work. OBS pages keep working.
- **When panels show** (Tools → VR): panels hide in the garage and outside a session (both on to start), and the Pit stop panel stays empty off pit road. In a replay each panel follows its overlay's own **Show it** setting. Only SHARKY panels hide; OpenKneeboard's other tabs are untouched.
- **Sharpness:** Standard (Quest, Index, PSVR2) or High resolution (Pimax, Bigscreen Beyond and similar).

![Tools, VR](images/vr-check.png)

---

## 11. Race admin tools (for hosts)

For races **you host as an admin**. Your monitors only: they never show on stream.
- It's new: the typing test has worked on 76SHARKY's rig, but start with it in your own hosted session too, and tell 76SHARKY how it goes.
- **Turn on:** on Standings' page, in the **Race admin** card, switch on **Admin button**. An **⚑ ADMIN** button appears on Standings' header (easy to spot even while off): click it, press **Alt+Shift+A**, or use the tray to turn the tools on and off. They switch off by themselves when you leave the event.
- **First, test it:** in a session you host, press **Admin typing test (!help)** in the same card. If iRacing shows its help in chat, the app's typing reaches iRacing.
- **Each driver's row,** while admin is on, starts with two buttons before the name: **⚑ ADMIN** opens their menu beside it (or right-click the row), and **CLEAR** clears that driver's penalty (dimmed when they have none). You can move both in Standings' **Column order**.
- **The menu:** Drive-through, Clear penalty, End of line, **Wave around** (always there; greyed outside a caution, and a click then says "Only under a caution"), Mute / Allow chat. **Disqualify** and **Remove from session** start switched off; turn them on in the **Race admin** card if you want them (they ask first).

![The race admin driver menu](images/race-admin-menu.png)

- **Race control panel**, under Standings: throw a yellow (asks first), caution laps −1 / +1, restart single or double file, pit road open or closed, **Clear all** (every driver's penalties; asks first), and while gridding, hold the grid 2, 5 or 10 minutes or start now. To move to the next session, type `!advance` in iRacing's chat yourself; there's no button for it, on purpose.

![The race control panel under Standings](images/race-admin-panel.png)

- Buttons and questions stay at the overlay's text size, since you press them while driving; a long name goes onto two lines.
- Each command is typed into iRacing's chat and sent for you (your wheel buttons keep working; for about 0.2 s per line, keys you press are held back. Holding Ctrl, Shift or Alt, for example a push-to-talk key, no longer spoils the line: the held key is let go and pressed again, so voice chat may cut for an instant).
- **In or out of the car:** race admin, CLEAR, the Woodpecker, the handicap race and Post lineup work in the car, in the garage, while watching another car and while rewinding the live replay. Pit clicks still need you in the car. A chip says **Sent**, then **Done** when iRacing's data shows it, or **Not taken** if it didn't. Actions iRacing's data doesn't show (wave around, chat, caution laps, restart type, pit road, the grid timer) stay at **Sent**.
- **The Race admin card** has a switch for each action, to show or hide it. A greyed button says why when you click it (for example "only under caution").
- **Watching a saved replay file, a recording or Simulate,** race admin, the Woodpecker, Post lineup and the handicap race's chat lines pause (and so do pit clicks), so nothing is sent by mistake.
- **For practice-night races** (handicap races and the Woodpecker), see section 12.

---

## 12. Race nights: handicap races, the Lineup and the Woodpecker

New in 0.4.172–0.4.174, with the Lineup's second round in 0.4.186. The Woodpecker has worked in iRacing on 76SHARKY's rig; handicap races and the Lineup haven't been tried in a real session yet, so tell 76SHARKY how they go. These come from how Worn Out Racers runs its practice nights:
- **A handicap race** is a short race inside a practice session, usually 5 laps. The slowest driver starts on the start/finish line and everyone else lines up behind, further back the faster they are, so that in theory everyone reaches the finish together.
- **The Lineup** overlay shows who lines up where and how big each gap should be. Anyone with the app can use it.
- **The Woodpecker** keeps clearing everyone's penalties, so nobody is held up by a black flag. Handy when you race the track in reverse, where iRacing keeps penalising everyone for going the wrong way.

Handicap races and the Woodpecker are for the person **hosting**. The Woodpecker needs race admin on (section 11); a handicap race runs from the Lineup's panel with race admin on, or from Standings' **⚐ HANDICAP** button with it off, since the countdown is ordinary chat.

### A race night in short
1. Everyone sets a lap time, then drives to the grid and stops behind the start line in the order the Lineup shows, at the gap it shows. The Lineup shows the whole lobby, so the host can read the order out (or post it) before anyone leaves the pits.
2. The host presses **▶ Start race** on the race panel under their Lineup (or **Alt+Shift+G**). The app types the countdown into iRacing's chat, one line at a time: to start, *++Worn Out Racers++* twice, *--- Ready ---* twice, *--- Set ---* twice, then, after a random wait nobody knows (the host included), *+++ Go +++* and *+++ GO +++*. The race starts on the first Go.
3. The app follows the race in chat: "4 laps to go" … "Final lap!", then "Winner at the line" the moment the winner crosses.
4. The results go into chat and are saved in **Race data → Handicap races**.
5. Everyone resets, drives out and lines up again. The Lineup has already moved anyone who set a new best.

### Set up once
- **Everyone:** **Add Overlay → Lineup** (the full list) and/or **Lineup · my spot** (just your own place).
- **The host:** turn on race admin (section 11): with **Admin button** on, an **⚑ ADMIN** button shows on Standings' header and on the Lineup's, beside ⚙ SETTINGS; either one turns race admin on for the whole app. Add a **Lineup** on your own monitors too: the handicap race controls are under it. In the **Race admin** card, the **Handicap race** and **The Woodpecker** switches are on to start with. The race's settings are on the **Lineup's** page, after the Lineup's own cards: a **Handicap race** card (length, the random Set → Go wait, chat calls, the time-left calls, winner and results, jump-start warnings, how long to wait for the rest) and a **Countdown** card, which **Edit messages in the app…** opens. They're one set for the whole layout, and **Direction** is in the Lineup's own settings. Standings' page links there ("Handicap race settings: on the Lineup's page →"). With no Lineup in the layout, races use the saved or default settings, and Standings' Race admin card offers **Add Lineup** (it adds a Lineup on your main monitor and opens its page) to edit the chat lines and countdown. The defaults match how the group already runs it.
- **Or use Standings' ⚐ HANDICAP button** (Standings' page → Race admin → **Handicap button**; off to start, never on stream): it opens the same race controls under Standings, separate from ADMIN, and works with race admin off, since the countdown and lap calls are ordinary chat. **Settings ▾** in that panel changes the length, the Set → Go wait, the chat calls, the jump start warning, the results line and the Lineup's spacing with clicks; they're the same settings as the cards on the Lineup's page.

![Standings' HANDICAP panel](images/handicap-panel.png)

- **The host, for the Woodpecker:** in iRacing, go to **Settings → Keybinds → Text Chat**. Under **Quick Text Chat** there are 15 lines: type `!clearall$` into one you don't use (the `$` makes iRacing send it at once), or replace one you don't need. Then in the app's **Race admin** card (or on the Hotkeys page; it's the same setting), under **Woodpecker chat line**, pick the same line: **Line 1 (top)** to **Line 15 (bottom)**, counting from the top (the key beside it doesn't matter). It warns you if that's your auto fuel line.
- If iRacing runs as administrator, restart the app as administrator too (tray or Settings), or Windows blocks the chat lines.

### The Lineup
- **The top row (LINE)** is the car at the front of the field, nearest the start line: normally the slowest driver. Everyone else lines up behind it by best lap, slowest first.
- **Each row** shows the **target** gap to the car in front, the gap you have **now**, and what to do: **OK** in green, or **close up** / **back off** by how much, yellow when nearly right, red when well off.
- **Your line** at the top says it in words, for example "Line up behind #23 · you're 0.18 s too far back, close up a little". It names the first car at least 0.5 s ahead, never someone you're side by side with, and then says who you're beside.

![The Lineup overlay](images/lineup.png)

- **NEW −0.214** after a name: that driver set a new best in the last race, 0.214 s quicker (**NEW** alone is a first timed lap). **▲2**: they just moved up two places.
- **The whole lobby shows,** in one numbered planned order, so the host can read the grid out while everyone is still in the pits. Drivers in the pits or garage are dimmed with **PIT** or **GARAGE** and keep their place; cars already out leave room for them ("1.0 s · room for #12"). Drivers sent to the back are listed under **back:**, and drivers with no lap time go to the back. **Post lineup** posts the whole order.
- **Spacing:** **Fixed gap** (everyone leaves 0.5 s) or **Equal finish**: 0.5 s further back for every 0.1 s you're faster per lap, counting whole tenths of each best and rounding every gap to the nearest 0.5 s (2.3 → 2.5), between a **Minimum gap** (0.5 s) and a **Biggest gap** (3.0 s). Equal finish always spaces the cars as a 5-lap race, whatever the race's length (the header says "as 5 laps").
- **Side by side** (Equal finish): drivers whose bests read the same to the tenth (1:39.65 and 1:39.61 both read 1:39.6) line up level, however many there are. They share one place number, a thin bracket runs down the left of their rows, and their gap to each other is 0.0.
- **Columns:** the column names sit over the rows; the **Columns** card on the Lineup's page moves them and switches In line, #, Best, Target, Now and Do on or off.
- **⚙ SETTINGS** at the top right of the Lineup opens all its settings inside the overlay; click it again to close. Each driver picks their own for now.
- **Reverse races:** **Direction: Auto** works out which way the cars go round, and turns the race round if the cars go the opposite way to the lineup. If it gets it wrong, set **Forward** or **Reverse** in SETTINGS. **Direction** is one setting shared by the Lineup, Lineup · my spot and the Handicap race: change it on one and all follow.
- **For the host:** **⚑ ADMIN** on a row sends that driver to the back or leaves them out (**Bring back** undoes it). Only you see those changes until you press **Post lineup** (or **Alt+Shift+L**), which types the lineup, with the race's laps, into iRacing's chat. The **Handicap race panel** sits at the bottom of your Lineup (below).

### Handicap races (the host)
- **Where:** the race panel sits under your Lineup while race admin is on, in practice sessions (and warmup and testing); your monitors only, never on stream. (Before 0.4.186 it was on Standings' panel, which keeps the yellow, pit road, Clear all and the Woodpecker.) It's all ordinary chat, so you don't have to be an admin of the session.
- **The countdown is yours to write,** in the **Countdown** card on the **Lineup** overlay's page (one countdown for the whole layout; with no Lineup, a race uses the saved or default countdown): the lines before Go and the Go lines, each sent on its own with its own wait (250 to 2000 ms, 1000 to start; **Set every wait to** sets them all), the random wait before the first Go, and quick fills for "++Worn Out Racers++" or "++ Racers ++".
- **Hide during a handicap race** (Lineup setting) folds the rows away while a race runs; the race panel stays, so you can still cancel, restart or end it.
- **Before a race:** **▶ Start race**, or **▶ Start only** (the countdown with no lap counting; it can skip the first few lines); the length: a **Laps | Time** switch, then one stepper, **− 5 laps +** (or **− 5:00 +** in 30-second steps for a time race), with the length in the middle. In a time race the chat says the time left every 30 s to start (15 s, 1 min or Off, in the Handicap race settings), every 15 s in the last minute and at 0:10; when the time is up, the winner is the leader at their next crossing, and a lapped car crossing first just counts a lap.
- **Who's in:** everyone on the Lineup who isn't left out, wherever their car is at Go. A car that starts from the pits or garage counts from its first crossing on track, and is **DNS** if it never crosses before the winner finishes.
- **Laps count from the line:** the car on the line starts at Go, everyone behind starts at their first crossing, and everyone finishes at the same line, so the gaps stay in the race. The first one there wins ("photo finish" if the second car was under 0.1 s behind). Everyone else finishes at their next crossing. Works in reverse too.
- **Out of the race** (only cars that were on track; a car starting from the pits or garage is in from its first crossing): driving onto pit road, or disappearing (towed, reset, left) for more than 3 s.
- **Jump starts:** a car that moves before Go is named in chat right after Go. It's only a warning, and it can miss a very small jump.
- **While it runs:** **Cancel** during the countdown; **Restart…** and **Cancel race…** during the race (both ask first); **End now** after the winner; **▶ Start again** for 30 s afterwards. The race ends when everyone's in, or 60 s after the winner.
- **Saved:** **Race data → Handicap races** lists every race: each car's lineup place, finish, time behind the winner, laps, and jump starts.

### The Woodpecker (the host)
- **What it does:** clears every driver's penalties every 0.3 s until you turn it off, by firing your `!clearall$` chat macro. It never types, so your keyboard and iRacing's chat box are left alone. You **must be an admin of the session** for iRacing to accept it.
- **Test once** first (Race admin card, in a session you host): it fires the macro a single time and says "Cleared", "Not taken" (are you an admin, is it the right line?), or "Nothing to clear" if nobody had a penalty.
- **Turn it on** with **The Woodpecker** on Standings' race control panel, or at the right end of the **Lineup's** race panel (with ADMIN on). It's the same Woodpecker in both places: on in one is on in both, with the same chat line and interval. Turning it on asks first; turning it off never asks. While it runs, the button glows with the time running, and a dot shows beside ADMIN and on the tray icon.
- **Turn it off:** click the button again, or **Turn off the Woodpecker** in the tray. With admin off, the **WOODPECKER ON** chip beside ADMIN turns it off.
- **It stops by itself** when the session ends, you leave or iRacing closes. **Woodpecker every** (0.3–5.0 s) slows it down if the chat gets busy.

---

## 13. Troubleshooting

| What you see | Try |
|---|---|
| Overlays don't show | First check you've added some (a new install starts with none: **+ Add Overlay**). Run iRacing **windowed or borderless**, not exclusive fullscreen. They show only while you're in a session. Check **Hide overlays**, the overlay's **Shown on my monitors** switch, and **When it shows** (Only while driving hides it in the garage and menus). Arrange or Simulate shows them any time. |
| An overlay is off-screen or on a monitor that's gone | An overlay from a missing monitor waits on the main one and goes back when that monitor returns. **Arrange** (Alt+Shift+B) shows where everything is. |
| Overlays look tiny on a 4K or laptop screen | Switch on **Settings → App → Follow Windows scaling**: overlays are then drawn at that monitor's Windows scaling. |
| They vanished when I left iRacing | As designed: they hide 8 s after the session ends. |
| Clicking a tyre or pit icon does nothing | The overlay says why. Out of the car (garage, spectating, a replay), pit clicks can't change anything; race admin still works there, except in a saved replay file, a recording or Simulate. If iRacing runs as administrator and the app doesn't: **Restart as administrator (pit clicks, race admin)** in the tray. Also check **Clickable tyres** is on; with **Click twice to change** on, the first click arms the tyre ("Click again"). |
| A hotkey does nothing | Look at its row on the **Hotkeys** page: **Not set**, **In use by another program** or **Also used by** says why. Pick another key there. |
| Text is hard to read | Raise the overlay's **Text size** or **Background**. |
| A name is cut off | Raise **Name width** on that Relative or Standings (1–40 letters; type it in the box). Names longer than that end in "…"; at 1–3 letters you see just the first letters, with no "…". |
| Fuel says it needs a clean lap | Drive one full lap without touching pit road. |
| The pit box strip's exit is dashed | First time on this track's pit road: it learns entry and exit as you drive through. |
| The Track map shows a plain line | That track's map isn't in your version yet; it comes in an update. |
| An overlay in OBS is blank | Is its **Use on stream** on (the overlay's On stream tab)? Is the app running? Is "Shutdown source when not visible" off? In OBS, right-click the source → **Properties** → **Refresh cache of current page**. |
| Nothing appears in iRacing's chat (race admin, handicap races) | Press **Admin typing test (!help)** in the Race admin card. If iRacing runs as administrator, restart the app as administrator. Chat lines only go from a live session, never from Simulate. |
| "Handicap races run in practice sessions" | The race controls only work in practice, warmup and testing. |
| I can't find ▶ Start race | It's under your Lineup while race admin is on (add a Lineup on your monitors), or under Standings' **⚐ HANDICAP** button (switch on **Handicap button** in Standings' Race admin card). |
| The Lineup is empty | Nobody is on track yet, or it isn't a practice, warmup or testing session. |
| The Lineup's gaps look backwards | Set **Direction** to Forward or Reverse in its ⚙ SETTINGS. |
| The Woodpecker says "Not clearing" | You may not be an admin of the session, or that Quick Text Chat line isn't `!clearall$`. Use **Test once**. |
| Race admin says "Not taken" | You may not be an admin of this session (the host has to promote you). Try **Admin typing test** in a session you host. |
| Update ready, but nothing happened | Click **Restart now** (app window or tray); it shows Restarting…. It never restarts while you might be driving. |
| The app window says WebView2 is missing | Install Microsoft's WebView2 runtime with the button in the window (or from Microsoft's site), then restart the app. The overlays work meanwhile. |
| "Windows protected your PC" | The app isn't signed yet: **More info → Run anyway**. |

### This manual, and sending your logs
**Settings → About and help → User manual** opens this manual. If something goes wrong, **Settings → About and help → Logs for 76SHARKY → Zip logs to Desktop** puts a zip of the app's logs (today's included) on your Desktop and says where it saved it. Send it to 76SHARKY however you like. It holds the app's logs, including its health log (which checks passed or failed, and when), and a short **pc-summary.txt** (Windows, monitors, graphics card, controllers, iRacing's window mode) so a bug report needs fewer questions. It never holds your Windows user name or PC name, layouts, tags, history, passwords or keys; if Rig health was watching, it lists the names of other programs that were running (never their window titles). Hover **Logs for 76SHARKY** for exactly what goes in. **What's new** (also there) lists every change.

![Settings, About, Logs for 76SHARKY](images/send-logs.png)

