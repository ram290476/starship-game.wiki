# Simulation Vision and Sites

The goal is a realistic, source-grounded simulation of Starship operations: launching from and returning to every
Starship site on Earth, flying Starlink-class orbital missions, and landing humans on the Moon and Mars.

## Launch and catch sites

Site data lives in [`Content/Data/Sites.json`](https://github.com/ram290476/starship-game/blob/main/unreal/StarshipLanding/Content/Data/Sites.json).

| Site (`Sites.json` id) | What it is | Label |
|---|---|---|
| Starbase, Boca Chica TX (`starbase`) | Pad A / OLP-1 (Tower 1, 143.0 m) and Pad B / OLP-2 (Tower 2, 144.5 m). Pad B is the only tower a source says can catch the Ship | sourced |
| KSC LC-39A, FL (`lc39a`) | SpaceX Starship pad with a 144.5 m tower | sourced |
| Cape Canaveral SLC-37, FL (`slc37`) | Future Starship pads 37A/37B (under construction / renovation). SLC-37B has no public coordinates, so its placement is an explicit assumption | sourced / assumption noted |
| KSC LC-39B, FL (`lc39b`) | NASA's SLS pad; no public source says SpaceX uses or plans 39B for Starship; no catch tower | **HYPOTHETICAL** |
| Illinois (`illinois`) | Fictional 10-pad array on real central Illinois farmland (Piatt/Champaign County, ~40.05°N, -88.45°W) | **Fictional — inspired by SpaceX's Louisiana concept** |
| Moon (`L_Moon`) | LOLA south-pole Site 01 (connecting ridge), NASA GSFC PGDA 5 m DEM | — |
| Mars (`L_Mars`) | Jezero crater, USGS Mars 2020 TRN HiRISE DTM (CC0) | — |

### Starbase, Texas

The most detailed site. Realism work covers:

* **Pad 1** (Pad A / OLM A + Tower 1) and **Pad 2** (Pad B / OLM B + Tower 2), including OLM legs, deck, hold-down clamps, deluge plate and flame trench / deflector.
* **Stage 0 ground infrastructure:** propellant tank farm (horizontal LOX/CH4/LN2 tanks, vertical vent tanks, blast walls, pipe racks), Starhopper, site/perimeter walls and fences, the water deluge farm and outlets, the tower carriage and chopsticks, and the Ship quick-disconnect (QD) arm.
* **Production Site:** Starfactory, Mega Bay 1, Mega Bay 2 and Gigabay (under construction as of Dec 18, 2026), the Sanchez site and rocket garden, and SPMT rollout transport along Highway 4 to the pads.
* **High Bay note:** `kit_dims.json` records that the High Bay's demolition began in March 2025 to clear the footprint for Gigabay (and Mid Bay was demolished in August 2023), so neither is modelled as a standing building.

### Florida

* **LC-39A** (Kennedy Space Center): Starship pad, flame trench, tank farm, nearby Falcon pad / fixed service structure and landing zone from OSM.
* **SLC-37** (Cape Canaveral Space Force Station): SLC-37A tower and trench from OSM; SLC-37B placement is an explicit assumption.
* **LC-39B** (Kennedy Space Center): NASA SLS pad with its three 183 m lightning towers and 88 m water tower, shown with a **HYPOTHETICAL** banner; pad landings only, no catch.

### 10-pad high-cadence concept

SpaceX published concept renders of a **Starbase, Louisiana** site with **10 launch pads**, aimed at high-cadence
**Starlink satellite launches**. The simulator implements a 10-pad array inspired by that concept: five pad pairs
`P1A/P1B` … `P5A/P5B`, each pair with its own tank farm (`TF1`…`TF5`), Starbase Tower 2 / Pad 2 kit towers and a service causeway.
It is always shown with the label **"Fictional — inspired by SpaceX's Louisiana concept"**. The SpaceX Louisiana renders are local
reference only and are never shipped. Not affiliated with or endorsed by SpaceX.

## Missions and flight profiles

### Starlink satellite launch cadence
Orbital payload launches from Starbase, the Florida pads and the 10-pad high-cadence array are part of the mission vision.
The code models the launch, staging, boostback, return and catch phases; payload deployment is not yet a separate simulated phase.

### Booster full flight (`EMissionMode::BoosterFullFlight`, issue #28)
1. Liftoff on **33** engines with clamp release (`T+2.00 s`), QD arm swing-away (`0 -> 75°`) and deluge steam
2. Ascent (max-Q throttle-down)
3. Hot staging (**3** engines)
4. **13**-engine boostback burn
5. Coast back to the launch site
6. Landing burn **`13 -> 5 -> 3`**
7. Chopsticks tower catch (**0** engines)

Verified: engine sequence `[33, 3, 13, 0, 13, 5, 3, 0]`; all SpaceX Flight 5 (Booster 12) webcast milestones within `<= 1.33 s`
(tolerance `<= 2 s`); catch score `742/1000`; 0 plume/telemetry mismatches across 99,680 frames.

### Ship full flight (`EMissionMode::ShipFullFlight`, issue #27)
1. Pad ascent on **6** engines (3 sea-level + 3 RVac)
2. Coast to apogee (4,691.8 m in the verified run)
3. **60°** belly-flop entry
4. Flip maneuver
5. Sea-level landing burn **`3 -> 2 -> 1`**
6. Pad landing (score `963/1000`) or Starbase Pad B tower catch (score `668/1000`)

Verified: engine sequence `[6, 0, 3, 2, 1, 0]`; 0 plume/telemetry mismatches across 31,551 frames.

### Human landings on the Moon (`EBody::Moon`)
Lunar gravity 1.62 m/s², no atmosphere, terrain from the NASA LOLA 5 m DEM of south-pole Site 01. The autopilot matrix includes
Moon descents for Ship and Booster. HLS-style human lunar landings are the long-term mission vision.

### Human landings on Mars (`EBody::Mars`)
Mars gravity 3.73 m/s², thin atmosphere (surface density about 0.016 kg/m³, scale height 11 km), terrain from the Jezero crater
HiRISE DTM. Human Mars landings are the long-term mission vision.

## Visual and simulation standards

* **FlightCore**: pure C++17 physics/autopilot with zero Unreal headers, tested in CI on Linux, Windows and macOS; 42-run autopilot matrix across Earth, Moon and Mars.
* **UE 5.9 photorealism (Scalability High)**: Stage 0 fidelity, weathered PBR materials, 3DEP + NAIP terrain, per-engine methalox Raptor plumes whose diameter at the booster stays within the 9 m skirt, pre-launch cryogenic propellant-loading vapours, smoke, deluge steam, debris and volumetric clouds, and a SpaceX-style telemetry overlay with original artwork (no SpaceX logos).
* **Web showcase**: client-only showcase at `starship.vellamsetti.com`.
* **Honest provenance**: every `kit_dims.json` dimension records its source; unsourced values are labelled `game assumption`; real-photo outline IoU target is **>= 0.85**.
