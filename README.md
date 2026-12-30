# Ring Studio

[**Download the offline editor · 0.1.0-beta.7**](https://github.com/Oh30/RingStudio/raw/refs/heads/main/Ring-Studio-GitHub.zip)

Extract **Ring-Studio-GitHub.zip** and open **index.html** in your browser. No install or account is required. Open your saved **Design.json** and **export a fresh radio ZIP** to update an existing dashboard. Copying the editor to the radio will not update the Lua files.

## Monochrome EdgeTX · 0.1.0-beta.7

**RadioMaster Boxer, Pocket, TX12 MKII and 15 more presets** now have a dedicated editor for 128 × 64 and 212 × 64 displays. Each of the six aircraft profiles has five customizable pages. Choose two, three, four or six readings per page, add battery or fuel bars and use a built-in aircraft icon or your own picture.

1. Click **Monochrome** or select your radio under **Transmitter display → EdgeTX · Monochrome**. The editor keeps the color and monochrome layouts separately.
2. Choose your aircraft and match the exact EdgeTX sensor names and units in **Setup**. Use **Tile** to pick readings and **Layout** to set the opening page.
3. Click **Export mono ZIP**, extract the file and merge **SCRIPTS** into the SD card root. Copy all files under `/SCRIPTS/TELEMETRY/`, including the BMPs.
4. Restart EdgeTX. Open **Model → Display**, set a free screen to **Script** and select the short name from **INSTALL.txt**. Open telemetry and turn the wheel or use PAGE. If PAGE changes radio screens, use the wheel.

Requires Lua telemetry scripts. The monochrome profiles read EdgeTX telemetry directly, including on Rotorflight models. RFSuite themes and launch shortcuts remain available on color targets. Alerts run only while the script is visible. Keep native alarms enabled.

**Test status** — Simulated checks passed across 108 monochrome and 342 color profile/display combinations. Physical monochrome radio verification is pending. See **docs/monochrome.md** in the editor ZIP for the illustrated guide and bench checklist. [EdgeTX Display menu](https://manual.edgetx.org/bw-radios/model-select/display) · [EdgeTX telemetry scripts](https://luadoc.edgetx.org/latest/api-overview/script-types/telemetry-scripts/)

## Model Image for all six color profiles in beta.6

Select any dashboard tile, open **Tile → Telemetry → MODEL IMAGE**, then export and install your design. This works on any page for Plane Electric, Plane Gas, FPV, Standalone Nitro and both helicopter profiles. Use **Copy to all screens** to repeat it in the same position.

The offline preview shows an aircraft icon. Choose the real picture in your radio’s model settings. Standalone EdgeTX and ETHOS widgets use the active model’s picture and fall back to its name if needed. Standard RFSuite pages use the suite’s image handling. No telemetry sensor or image upload is required.

Existing layouts stay as you designed them. Open your saved `Design.json` in beta.6 to add the tile. For an illustrated example, see **docs/tutorial.md** inside the editor ZIP. [Suggested by Leon](https://github.com/Oh30/RingStudio/issues/4#issuecomment-8194817910)

Simulated checks covered all six profiles across 57 display presets. Physical radio verification of the new image support is pending.

## ELRS telemetry display in beta.5

[Link and RX Volts could flash or show dashes](https://github.com/Oh30/RingStudio/issues/4) in Plane Electric while the EdgeTX Telemetry page still showed valid readings. Standalone EdgeTX dashboards and the RS sensor picker now keep each reading visible while EdgeTX marks it current. A missing or expired reading still shows `--`.

**Keeping your layout?** Import your saved `Design.json` into beta.5 or newer and export again with the same profile ID. Back up the active radio drive. Merge the new **WIDGETS** and **SCRIPTS** folders into its root, keep your `rs*.txt` mappings and restart EdgeTX. The [GX15 Plane Electric example](https://github.com/Oh30/RingStudio/raw/refs/heads/main/examples/GX15/Ring-GX15P.zip) uses its own layout and ID, **PGX15P**.

With propulsion disabled, compare **Link** and **RX Volts** with the same sensors on the Telemetry page. Check that each reading clears when EdgeTX marks that sensor lost and returns on reconnection. Simulated Lua tests passed across the 41 EdgeTX display presets for Plane Electric, Plane Gas, FPV and Standalone Nitro. A physical radio retest is pending.

## PAGE keys and swipes in beta.4

**Open the widget fullscreen** from its menu. On the GX15 and TX15, briefly press the forward PAGE key or swipe left to go to the next page. Press the back PAGE key or swipe right to go to the previous page. The last page wraps to the first. You can still tap either side of the display or select a bottom tab in a panel layout.

Try [Plane Electric](https://github.com/Oh30/RingStudio/raw/refs/heads/main/examples/GX15/Ring-GX15P.zip) and cycle through **Flight → Motor → Battery → GPS → Receiver → Flight**. This 480 × 320 example uses the same Lua files on GX15, TX15 and TX15 MAX. Its widget name is **PGX15P** on all three. [Installation steps](#gx15-test-downloads)

The new controls also work in standalone EdgeTX exports for **Plane Gas**, **FPV** and **Standalone Nitro**. EdgeTX keeps control of the home screen. RFSuite helicopter themes still follow flight phases automatically. ETHOS controls are unchanged.

Simulated inputs passed on all 41 EdgeTX display presets across the four standalone profiles. Tests also covered all 60 Plane Electric styles on GX15, TX15 and TX15 MAX. Physical transmitter checks are pending. [Original suggestion](https://github.com/Oh30/RingStudio/issues/3#issuecomment-8161367492)

## Gauge fixes in beta.3

- [GX15 arc position · #2](https://github.com/Oh30/RingStudio/issues/2) — The battery ring stays centered on the percentage in normal and fullscreen views on RFSuite pages with a shortcut tile.
- [Tile colors · #3](https://github.com/Oh30/RingStudio/issues/3) — The color pickers follow the selected tile and preset. For example, the **Split · Day** battery gauge and its picker both show green. **Use theme** restores that preset color. RFSuite arcs also change color at configured warning and critical levels.

## GX15 test downloads

These 480 × 320 examples keep the [beta.2 loading fixes](https://github.com/Oh30/RingStudio/issues/1) and use separate profile IDs so you can test them alongside the standard presets. If you installed an earlier GX15 example, back up any changes to that profile before updating it.

| Download for the GX15 | Where to look after restarting |
| --- | --- |
| [RFSuite Electric helicopter](https://github.com/Oh30/RingStudio/raw/refs/heads/main/examples/GX15/Ring-GX15H.zip) | Add the **RFSuite** widget. In RFSuite, go to **System → Settings → Dashboard** and choose **Panel GX15H**. |
| [Plane Electric](https://github.com/Oh30/RingStudio/raw/refs/heads/main/examples/GX15/Ring-GX15P.zip) | Open **Setup widgets → Select widget** and choose **PGX15P**. This widget runs independently of RFSuite. |

1. Back up the radio and keep the aircraft powered off. Use the active drive. On the [GX15](https://radiomasterrc.com/products/gx15-radio-controller), an inserted microSD card takes priority over internal flash.
2. Extract the chosen ZIP. Merge **SCRIPTS** and any **WIDGETS** folder into the drive root. Preserve the installed suite and existing model settings. Eject and restart the radio.
3. Check the name in the table. Open **GUIDE.html** on your computer for the full instructions. The examples omit optional voice scripts. Verify sensors, units and alarms independently before flying.

To check the ring, open **Pack check** on **Panel GX15H**. Look for the arc around the percentage inside **REMAINING** in both the widget and fullscreen. The report used EdgeTX 2.12.6 and RFSuite 0.3.0. Tests used Lua 5.3, the RFSuite 0.3.0 dashboard engine and simulated radio inputs. A physical GX15 retest is pending.

## About Ring Studio

An offline dashboard editor for electric helicopters, nitro helicopters, FPV drones, electric airplanes and gas airplanes. Start with one of 60 styles, assign telemetry, adjust colors and export Lua files for your radio.

## Built-in tutorial

On first launch, a highlighted tutorial button offers a step-by-step tour. Click or tap it to start, or use × to dismiss the hint. The hint appears once per browser storage location. If storage is blocked it may appear again.

Open Tutorial · A–Z at the top of the editor. The 11 chapters follow your selected transmitter, radio OS and aircraft. Use How to install on my radio below the preview to jump to file transfer and activation. Save guide downloads a standalone HTML manual that you can read offline or print from your browser. Each new radio ZIP includes a matching GUIDE.html alongside INSTALL.txt and Design.json.

## Sensor selection on color radios

Export a fresh ZIP for your model. In Setup, check the On-radio sensors section for the tool name and list of functions. To add a missing reading such as Link, select a tile, change Telemetry and export again.
EdgeTX — Copy SCRIPTS plus WIDGETS if included. With propulsion disabled, select your model, discover sensors and open the RS tool listed in INSTALL.txt under Radio → Tools. Tools can pause other Lua scripts. Tap a function, tap a sensor, return to the function list and choose Save. Restart the transmitter. Use Default to restore an exported choice or Off to clear a function. The tool saves a small rs…txt file in the profile folder. Preserve this file on updates. Use distinct model names and profile IDs. After changing sensor names or slots recheck your choices. Give duplicate sensors unique names.
ETHOS — Use the source selectors in the Ring widget settings. The radio saves the assignments. The widget reads the source units. Check that the source represents the intended measurement.
Link — Choose RQly for link quality, 1RSS for received signal strength or a voltage sensor to repurpose the slot. Changing units removes the original tile thresholds. Set independent alerts in the radio.
VBat — Choose verified total propulsion battery voltage. Standalone EdgeTX widgets also accept a cell array and sum the cells. A receiver supply, BEC and propulsion pack may all be labelled V. Verify which one is being reported.
Scope — Direct readings share assignments across pages. Computed readings follow their inputs in standalone widgets. RFSuite keeps its own statistics, cell calculations and profile logic. The separate EdgeTX voice script retains the exported percentage sensor. Verify alerts and readings on the ground before use.

## Run locally

Open index.html in a modern browser. The entire application is in that file. No build step, server, account, network access or package installation is required.
Select a mode, screen and layout. Click a tile to edit its reading, format and shape.
Check Setup and Alerts. Values in the preview are simulated.
Choose Save locally to replace the current mode's browser slot. Restore local loads it. Storage availability depends on the browser and file location.
Use Save JSON for a portable backup and Open JSON to load a profile. Save preview exports a PNG.
Choose Export mono ZIP, Export EdgeTX ZIP or Export ETHOS ZIP and follow the included INSTALL.txt for that specific profile.

## Fit a display

Pick a Transmitter display before exporting. The default is 800 × 480. The 75 presets include 18 monochrome EdgeTX displays, 41 color EdgeTX displays and 16 FrSky ETHOS displays. Other sizes include 480 × 272, 480 × 320, 320 × 240 and portrait 320 × 480. The EdgeTX hardware table describes display families. Hardware revisions vary. Confirm your own screen size.
My displays accepts names and custom pixel dimensions, one per line. For example

```text
TX16 Max
TX16S
Boxer
Pocket
TX12 MKII
Jumper T18
FrSky X14
FrSky X18
ETHOS Custom, 640, 360
My custom display, 640, 360
```

Apply the list to select the first entry. Select another from the My displays group. Unqualified TX16 Max means TX16S MAX, the original 480 × 272 family. Choose the separate MK3 MAX preset for 800 × 480. Enter a custom size if a widget zone is smaller than the full screen.
Monochrome layouts always fit the selected size. On color displays, Auto fit shortens selected standard labels on narrow tiles and rearranges portrait screens. Disable it to keep your original tile positions and labels. The preview PNG uses the selected pixel dimensions either way. The editor remembers the display in exported designs. Radio exports target one selection at a time. Display presets do not install firmware or guarantee support for a particular widget.

## Airplanes

Select Plane · Gas or Plane · Electric. Use Setup for the model name, start page and tank capacity or cell fallback. Each has five manual pages. For gas, fuel volume is estimated from calibrated tank percentage and capacity. Flow alone cannot supply remaining fuel. For electric, assign separate flight pack and receiver voltages. Power is derived from volts and amps. Automatic cell count needs cell telemetry or a count source. Confirm sensor units and alarm thresholds independently.

## FrSky ETHOS

Select a FrSky display, confirm Radio OS shows ETHOS and export. Copy the exported scripts folder to radio storage, restart and add the widget in Configure Screens. Assign sources in widget settings. All six modes are standalone read-only widgets with manual page switching. Use radio alarms for audio. The helicopter pages do not run RFSuite on ETHOS. Check INSTALL.txt for details. Custom displays can use either OS.

## Color EdgeTX targets

| Mode | Export |
| --- | --- |
| Electric | Rotorflight RFSuite dashboard theme |
| Nitro | Rotorflight RFSuite theme with governor, throttle, head speed and BEC voltage |
| Plane · Electric / Gas | Standalone EdgeTX widgets with sensor mapping in Setup |
| FPV | Standalone EdgeTX widget |
| Standalone Nitro | EdgeTX widget using individually mapped sensors |

The canvas follows the selected display. Rendering depends on the radio, firmware, telemetry and installed suite. Verify readings, units and warnings on the bench. Back up the SD card before installing. The tank and gearing tools provide planning estimates. The RFSuite Nitro theme does not infer tank percentage from battery telemetry.

## Verification

The airplane exports were exercised using simulated telemetry and Lua API stubs. The ETHOS widgets were checked with three window sizes. Physical transmitter verification is pending. Verify on your firmware and model before use.

## Share

To share the editor, send the extracted index.html or the full editor ZIP. To host a static site, extract the editor ZIP into your site root. No secrets or environment variables are needed.
Local saves stay in browser storage. Exported designs and radio ZIPs may contain monochrome pictures, model names, telemetry mappings and settings. Review them before sharing. The editor ZIP’s ignore rules exclude generated JSON and ZIP files from ordinary Git adds.
