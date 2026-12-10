# Gabz-Traffic

Ambient traffic (`popgroups.ymt` + `popcycle.dat`) for Gabz Vehicles **plus 289 newer GTA Online DLC civilian vehicles** on FiveM.

![Gabz-Traffic Spawn Map](docs/spawn-map.png)

> Interactive zone inspector: open [`docs/spawn-map.html`](docs/spawn-map.html) in a browser to filter individual `VEH_*` pools and inspect each GTA V zone's `popcycle.dat` traffic mix.
> Full vehicle placement plan: see [`docs/spawn-plan.md`](docs/spawn-plan.md).

## Spawn Zone Reference (SP `popgroups.ymt`)

FiveM's default `popcycle.dat` pulls ambient traffic from GTA V's singleplayer `VEH_*` pools:

| Popgroup | Primary Areas (`popcycle.dat`) |
|---|---|
| `VEH_RICH` | Vinewood Hills, Rockford Hills, Richman, Del Perro, Pacific Bluffs, Vespucci, West Vinewood, Golf Course, Observatory (41–75%) |
| `VEH_MID` | Downtown LS, Pillbox, Alta, Hawick, Mirror Park, Vinewood, Little Seoul, Textile City, Backlot City, Chumash, Terminal, Prison (38–83%) |
| `VEH_POOR` | Davis, Chamberlain Hills, Rancho, Strawberry, Banning, Mission Row, La Puerta (43–68%), East LS (28–38%) |
| `VEH_COUNTRYSIDE_ONROAD` | Blaine County paved roads, Paleto Bay (42%), Grapeseed, Harmony, Great Chaparral, Tongva Valley (40–45%) |
| `VEH_COUNTRYSIDE_OFFROAD` | Blaine County dirt/gravel trails, Paleto Bay (42%), Davis Quartz Quarry (100%) |
| `VEH_SALT` | Sandy Shores & Alamo Sea south shore (90%) |
| `VEH_FREEWAY` | All 123 highway zones — Great Ocean, Senora, Los Santos, Del Perro, Olympic, La Puerta & Palomino Fwys (30–35%) |
| `VEH_HAULAGE` | Port of Los Santos (80%), Elysian Island (80%), La Puerta (20%), Stadium (15%), East LS & Freeways (10%) |
| `VEH_UTILITY` | Cypress Flats (30%), La Mesa (30%), Murrieta Heights (30%), East Los Santos (30%), El Burro Heights (10%) |
| `VEH_LARGE_CITY` | Citywide delivery / food-truck overlay across 48 urban districts + Paleto Bay (7–10%) |
| `VEH_TAXI` | LSIA Airport (35%), Downtown LS, Pillbox, Vinewood, Rockford Hills, Rancho, Strawberry, Mirror Park, Richman (5–8%) |
| `VEH_BEACH` *(custom)* | Del Perro Beach/Prom, Pacific Bluffs Beach, Vespucci Beach/Canals, Chumash (15–20%) — convertibles, surfer vans & roadsters |
| `VEH_TUNERS` *(custom)* | La Mesa, Cypress Flats, Little Seoul, Mirror Park, Vinewood, Hawick, Alta, Stadium, City Freeways (10% day / 15% night) |
| `VEH_LOWRIDERS` *(custom)* | Davis, Chamberlain Hills, Rancho, Strawberry, South LS, Banning (15%) — South LS classics & lowriders |

## Installation

1. Make sure your Gabz vehicle packs are installed and started **before** `Gabz-Traffic` in `server.cfg` so all vehicle models are registered before `popgroups.ymt` loads:

```cfg
ensure [gbveh]
ensure Gabz-Traffic
```

2. Restart the server (or reconnect clients after ensuring the resource, as `DLC_POP_GROUPS` and `POPSCHED_FILE` are loaded on client join).
3. *(Optional)* If your server already runs a separate custom `popcycle.dat`, comment out `data_file 'POPSCHED_FILE' 'popcycle.dat'` in `fxmanifest.lua` so only one resource overrides it.

## License

[GNU General Public License v3.0](LICENSE)
