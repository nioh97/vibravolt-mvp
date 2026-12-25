# VibraVolt MVP

Vibration-powered supply for low-energy truck electronics. This MVP simulates the hardware input (truck vibration) and shows the core software: hybrid piezo + magnet-coil harvesting, supercapacitor energy budget, regulated 3.3V output, road-condition sensing from the vibration signal itself, and energy-aware BLE packet transmission.

Power figures are modelled estimates for demonstration, to be verified on the physical rig.

## Run it

No build step, no dependencies. Pick any one:

Option 1, just open the file:

```
open index.html
```

Option 2, local server (recommended):

```
cd vibravolt-mvp
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

Option 3, Node:

```
npx serve .
```

## What to try

- Switch driving conditions: Idling, City Road, Highway, Potholes
- Drag frequency and vibration strength, watch piezo vs magnet-coil contribution change
- Watch the supercapacitor charge, then the device wake, send a BLE packet, and sleep
- Road condition is read from the same vibration signal that powers the device

## Team

Tech Spartans, Quasar 5.0, PS4 Vibration Energy Harvesting.
