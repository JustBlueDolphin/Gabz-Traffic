# Gabz-Traffic Vehicle Spawn Plan (Applied)

![Gabz-Traffic Spawn Map](spawn-map.png)

> Visually verified against [fivem.gabzv.com/category/subscription-2](https://fivem.gabzv.com/category/subscription-2) and synced directly with [`popgroups.ymt`](../popgroups.ymt).
> Open [`spawn-map.html`](spawn-map.html) locally in a browser to filter each `VEH_*` pool and inspect zone percentages.

## Summary

- **Active Gabz civilian/commercial models in `popgroups.ymt`:** `103` (up from `51`)
- **Excluded from civilian traffic:** `5` (`gbcheetahs`, `gbmugello`, `gbterrorizer`, `gbtoreroxpr1`, `gbvivantgrb`)
- **Emergency models (`32` `gbpol*`/`gbems*`/`gbfire*`):** Kept out of ambient traffic.
- **Fixes applied:** Removed 4 SP duplicates, moved `gbraidillon` from `_MP` into `VEH_COUNTRYSIDE_ONROAD`, cleaned stray `_MP` entries, populated `VEH_SALT` (Sandy Shores), mixed mid/rich/freeway cruisers, and added all 4 Gabz taxis to `VEH_TAXI` + `VEH_TRANSPORT`.

## Excluded From Traffic

| Spawn Code | Brand | Model | Reason |
|---|---|---|---|
| `gbcheetahs` | Grotti | Grotti Cheetah S | Ferrari Enzo — excluded (player-only exotic) |
| `gbmugello` | Grotti | Turismo Mugello | Classic Italian race/exotic — excluded (player-only) |
| `gbterrorizer` | HVY | Terrorizer | Armored SWAT / MRAP truck — excluded from traffic |
| `gbtoreroxpr1` | Pegassi | Torero XPR-1 | Wedge track supercar — excluded (player-only) |
| `gbvivantgrb` | Bordeaux | Vivant GrB | Peugeot 205 T16 Group B widebody rally car — excluded (player-only) |

## `VEH_RICH` — Rich / Coastal / Hills (56 Gabz models)
**Where it spawns:** Vinewood Hills, Rockford Hills, Richman, Del Perro, Pacific Bluffs, Vespucci, West Vinewood, Golf Course, Observatory (41–75%)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gb811s2` | Pfister | 811 S2 | Porsche 911 Speedster open-top exotic |
| `gbargento7f` | Obey | Argento 7F | Modern Audi RS7 luxury sportback |
| `gbargento7fs` | Obey | Argento 7F Sportback | Modern Audi RS6 Avant luxury wagon |
| `gbbanshees` | Bravado | Banshee S | Dodge Viper ACR-style American supercar |
| `gbbriosof` | Grotti | Brioso Fulmine | Modern Fiat 500e boutique city EV |
| `gbbuffalohf` | Bravado | Buffalo Hellfire | Restomod 1970 Dodge Charger muscle coupe |
| `gbcometcl` | Pfister | Comet Classic | Classic air-cooled Porsche 911 coupe |
| `gbcometclf` | Pfister | Comet Classic Florio | Classic Porsche 911 Targa / Speedster |
| `gbcomets1t` | Pfister | Comet S1 Turbo | Classic Porsche 930/964 Turbo |
| `gbcomets1tf` | Pfister | Comet S1 Turbo Florio | Classic Porsche Turbo Targa |
| `gbcomets2r` | Pfister | Comet S2R | Modern Porsche 911 GT3 / S2R |
| `gbcomets2rc` | Pfister | Comet S2RC | Modern Porsche 911 Cabriolet (Del Perro/Vinewood) |
| `gbcyphergts` | Ubermacht | Cypher GTS | Modern BMW M2/M4 GTS coupe |
| `gbdominatorgsx` | Vapid | Dominator GSX | Modern Ford Mustang GT muscle coupe |
| `gbdomle` | Vapid | Dominator LE | Restomod 1967 Mustang Fastback collector muscle |
| `gbechelon` | BF | Echelon | Modern Peugeot 508 sleek European sedan |
| `gbechelons` | BF | Echelon Sportback | Modern European sportback sedan |
| `gbemerus` | Progen | Emerus | McLaren Senna hypercar (spawns stock) |
| `gbemerussb1` | Progen | Emerus SB1 | McLaren Sabre hypercar (spawns stock) |
| `gbeon` | Coil | Eon | Tesla Model 3/S everyday EV sedan |
| `gberotiq` | Bollokan | E-Rotiq | Hyundai Ioniq 5 N modern EV crossover |
| `gbesurfer` | BF | e-Surfer | VW ID. Buzz modern retro beach/surfer EV van |
| `gbgresleystx` | Bravado | Gresley STX | Modern Dodge Durango SRT performance SUV |
| `gbharmann` | Benefactor | Harmann | Mercedes-Maybach S-Class flagship luxury sedan |
| `gbhedra` | Vulcar | Hedra | Modern Volvo S60 Polestar sleek sedan |
| `gbhedrakombi` | Vulcar | Hedra Kombi | Modern Volvo V60 Polestar wagon |
| `gbissimetro` | Weeny | Issi Metro | Modern Mini Cooper city hatch |
| `gblaner4fh` | Obey | Laner 4FH | Modern Audi S3/RS3 hot hatch |
| `gblod4` | Coil | LOD-4 | Tesla Cybertruck (Vinewood/Rockford/Freeways) |
| `gbmeteor` | Pfister | Meteor | Porsche Carrera GT open-top exotic (spawns stock) |
| `gbmilano` | Grotti | Milano GTS | Modern Ferrari 812 / Roma Italian GT |
| `gbmochi` | Annis | Mochi | NA Mazda Miata MX-5 roadster |
| `gbneonct` | Pfister | Neon Cross Turismo | Porsche Taycan Cross Turismo luxury EV |
| `gbnexus1` | Dinka | Nexus | Classic 90s Honda NSX |
| `gbnexusrr` | Dinka | Nexus RR | Modern Honda NSX |
| `gbnobile` | Grotti | Nobile | Ferrari Purosangue luxury exotic SUV |
| `gbprospero` | Pegassi | Prospero | Lamborghini Revuelto flagship supercar |
| `gbraidillon` | Toundra | Raidillon | Classic Alpine A310 French sport coupe (moved from _MP) |
| `gbronin` | Emperor | Ronin | Lexus LFA V10 supercar |
| `gbsapphire` | Enus | Sapphire | Rolls-Royce Spectre ultra-luxury EV coupe |
| `gbschlagenr` | Benefactor | Schlagen Roadster | Mercedes-AMG GT Roadster |
| `gbschlagensp` | Benefactor | Schlagen SP | Mercedes-AMG GT Coupe |
| `gbschwartzers` | Benefactor | Schwartzer S | Modern Mercedes-AMG C63/CLE luxury sport coupe |
| `gbscoutgsx` | Vapid | Scout GSX | Modern Ford Explorer ST SUV |
| `gbsentinelgts` | Ubermacht | Sentinel GTS-R | Modern BMW M4/M8 GTS coupe |
| `gbshogun` | Karin | Shogun | Modern Toyota GR Supra sports coupe |
| `gbsidewinder` | Maxwell | Sidewinder | Classic Shelby Cobra 427 roadster (coastal/hills) |
| `gbsolace` | Dewbauchee | Solace | Aston Martin DB11/Vantage luxury GT |
| `gbsolacev` | Dewbauchee | Solace Vitesse | Aston Martin performance GT |
| `gbstarlight` | Vulcar | Starlight | Modern Polestar 2 electric crossover |
| `gbtempestafs` | Pegassi | Tempesta Fuoristrada | Lamborghini Huracan Sterrato lifted off-road exotic |
| `gbtenfr` | Obey | 10F Spyder | Audi R8 Spyder (mixed rich/mid/freeway) |
| `gbtr3s` | Progen | TR3-S | Progen TR3-S hypercar (spawns stock) |
| `gbturismogt` | Grotti | Turismo 300GT | Classic Ferrari 308/328 GTB (mixed rich/mid/freeway) |
| `gbturismogts` | Grotti | Turismo 300GT Spider | Classic Ferrari 308/328 GTS Spider (mixed rich/mid) |
| `gbzeitgeist` | Benefacprog | Zeitgeist | Mercedes SLR McLaren 722 (spawns stock) |

## `VEH_MID` — Downtown / Central / General City (55 Gabz models)
**Where it spawns:** Downtown LS, Pillbox, Alta, Hawick, Mirror Park, Vinewood, Little Seoul, Textile City, Backlot, Chumash, Terminal, Prison (38–83%)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbadmiral` | Dundreary | Admiral | Classic Lincoln Town Car / full-size American sedan |
| `gbarcherpro2` | Maibatsu | Archer Pro II | Mitsubishi Lancer Evo VI / 90s rally-bred JDM sedan |
| `gbargento2f` | Obey | Argento 2F | 90s Audi RS2 Avant sport wagon |
| `gbargento7f` | Obey | Argento 7F | Modern Audi RS7 luxury sportback |
| `gbargento7fs` | Obey | Argento 7F Sportback | Modern Audi RS6 Avant luxury wagon |
| `gbbriosof` | Grotti | Brioso Fulmine | Modern Fiat 500e boutique city EV |
| `gbbuffalohf` | Bravado | Buffalo Hellfire | Restomod 1970 Dodge Charger muscle coupe |
| `gbclubxr` | BF | Club XR | Modern VW Golf GTI / R hot hatch |
| `gbcometcl` | Pfister | Comet Classic | Classic air-cooled Porsche 911 coupe |
| `gbcomets1t` | Pfister | Comet S1 Turbo | Classic Porsche 930/964 Turbo |
| `gbcyphergts` | Ubermacht | Cypher GTS | Modern BMW M2/M4 GTS coupe |
| `gbdominatorgsx` | Vapid | Dominator GSX | Modern Ford Mustang GT muscle coupe |
| `gbdomle` | Vapid | Dominator LE | Restomod 1967 Mustang Fastback collector muscle |
| `gbechelon` | BF | Echelon | Modern Peugeot 508 sleek European sedan |
| `gbechelons` | BF | Echelon Sportback | Modern European sportback sedan |
| `gbelegyrh2` | Annis | Elegy RH2 | Classic 70s Hakosuka Skyline GT-R |
| `gbeon` | Coil | Eon | Tesla Model 3/S everyday EV sedan |
| `gberotiq` | Bollokan | E-Rotiq | Hyundai Ioniq 5 N modern EV crossover |
| `gbesperta` | Bravado | Rumpo Esperta | Modern Ram ProMaster work/cargo van |
| `gbesurfer` | BF | e-Surfer | VW ID. Buzz modern retro beach/surfer EV van |
| `gbgresleystx` | Bravado | Gresley STX | Modern Dodge Durango SRT performance SUV |
| `gbhades` | Dundreary | Hades | Mercury Marauder / blacked-out full-size American sedan |
| `gbhedra` | Vulcar | Hedra | Modern Volvo S60 Polestar sleek sedan |
| `gbhedrakombi` | Vulcar | Hedra Kombi | Modern Volvo V60 Polestar wagon |
| `gbhurricane` | Brute | Hurricane | 90s GMC Syclone sport pickup |
| `gbimpaler` | Declasse | Impaler LE | 2000s Chevy Impala everyday budget sedan |
| `gbimpalerdlx` | Declasse | Impaler Deluxe | 1960s Chevy Impala lowrider (South LS) |
| `gbirisz` | Bollokan | Iris Z | Modern Hyundai i30 N compact hot hatch |
| `gbissimetro` | Weeny | Issi Metro | Modern Mini Cooper city hatch |
| `gbkisairs` | Karin | Kisai RS | Toyota GR Yaris rally hot hatch |
| `gbkomodagt` | Lampada | Komoda GT | Classic Alfa Romeo GTV6 sport coupe |
| `gblaner4fh` | Obey | Laner 4FH | Modern Audi S3/RS3 hot hatch |
| `gbmochi` | Annis | Mochi | NA Mazda Miata MX-5 roadster |
| `gbmogulrs` | Karin | Mogul RS | Subaru 22B / Evo-era AWD rally sedan |
| `gbneonct` | Pfister | Neon Cross Turismo | Porsche Taycan Cross Turismo luxury EV |
| `gbnexus1` | Dinka | Nexus | Classic 90s Honda NSX |
| `gbretinueloz` | Vapid | Retinue Lozspeed | Ford Escort RS Cosworth rally hatch |
| `gbromulus` | Annis | Romulus | 90s Nissan Silvia / 240SX street drift coupe |
| `gbrumina` | Annis | Rumina | 90s Nissan Silvia S15 street tuner coupe |
| `gbschrauber` | Benefactor | Schrauber | Classic 80s Mercedes-Benz 190E / W124 sedan |
| `gbschwartzers` | Benefactor | Schwartzer S | Modern Mercedes-AMG C63/CLE luxury sport coupe |
| `gbscoutgsx` | Vapid | Scout GSX | Modern Ford Explorer ST SUV |
| `gbsentinelgts` | Ubermacht | Sentinel GTS-R | Modern BMW M4/M8 GTS coupe |
| `gbshogun` | Karin | Shogun | Modern Toyota GR Supra sports coupe |
| `gbstanierle` | Vapid | Stanier LE | Ford Crown Victoria classic American sedan |
| `gbstarlight` | Vulcar | Starlight | Modern Polestar 2 electric crossover |
| `gbsultanrsx` | Karin | Sultan RSx | Modern Subaru WRX STI AWD sports sedan |
| `gbtahomagt` | Declasse | Tahoma GT | Classic 70s Chevy Monte Carlo / Chevelle muscle |
| `gbtenfr` | Obey | 10F Spyder | Audi R8 Spyder (mixed rich/mid/freeway) |
| `gbtokage` | Dinka | Tokage (USDM) | 90s USDM Acura Integra DC2 street tuner |
| `gbtokage2` | Dinka | Tokage (JDM) | 90s JDM Honda Integra Type R street tuner |
| `gbturismogt` | Grotti | Turismo 300GT | Classic Ferrari 308/328 GTB (mixed rich/mid/freeway) |
| `gbturismogts` | Grotti | Turismo 300GT Spider | Classic Ferrari 308/328 GTS Spider (mixed rich/mid) |
| `gbvivant` | Bordeaux | Vivant | 80s Peugeot 205 compact hatchback |
| `gbzr350` | Annis | ZR350 | 90s Mazda RX-7 FD JDM sports coupe |

## `VEH_POOR` — South LS & Budget Neighborhoods (19 Gabz models)
**Where it spawns:** Davis, Chamberlain Hills, Rancho, Strawberry, Banning, Mission Row, La Puerta (43–68%); East LS (28–38%)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbadmiral` | Dundreary | Admiral | Classic Lincoln Town Car / full-size American sedan |
| `gbbisonstx` | Bravado | Bison STX | Single-cab dirty work Ram pickup |
| `gbdice` | Karin | Dice | Japanese Kei mini-truck (Honda Acty / Suzuki Carry) |
| `gbhades` | Dundreary | Hades | Mercury Marauder / blacked-out full-size American sedan |
| `gbhurricane` | Brute | Hurricane | 90s GMC Syclone sport pickup |
| `gbimpaler` | Declasse | Impaler LE | 2000s Chevy Impala everyday budget sedan |
| `gbimpalerdlx` | Declasse | Impaler Deluxe | 1960s Chevy Impala lowrider (South LS) |
| `gbromulus` | Annis | Romulus | 90s Nissan Silvia / 240SX street drift coupe |
| `gbrumina` | Annis | Rumina | 90s Nissan Silvia S15 street tuner coupe |
| `gbschrauber` | Benefactor | Schrauber | Classic 80s Mercedes-Benz 190E / W124 sedan |
| `gbstanierle` | Vapid | Stanier LE | Ford Crown Victoria classic American sedan |
| `gbsteedcrew` | Vapid | Steed Crewmate | Classic Ford Econoline crew/overland van |
| `gbsteedvan` | Vapid | Steed | Classic Ford Econoline work/cargo van |
| `gbtahomagt` | Declasse | Tahoma GT | Classic 70s Chevy Monte Carlo / Chevelle muscle |
| `gbtokage` | Dinka | Tokage (USDM) | 90s USDM Acura Integra DC2 street tuner |
| `gbtokage2` | Dinka | Tokage (JDM) | 90s JDM Honda Integra Type R street tuner |
| `gbvigerorat` | Declasse | Vigero Rattler | Rusty weathered 70s Camaro (Sandy Shores / South LS) |
| `gbvivant` | Bordeaux | Vivant | 80s Peugeot 205 compact hatchback |
| `gbzero` | Grotti | Zero | 80s Fiat Uno boxy budget econobox |

## `VEH_COUNTRYSIDE_ONROAD` — Blaine County Paved Roads & Paleto Bay (22 Gabz models)
**Where it spawns:** Blaine County paved roads, Paleto Bay (42%), Grapeseed, Harmony, Great Chaparral, Tongva Valley, Cult/Hippy areas (40–45%)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbarcherpro2` | Maibatsu | Archer Pro II | Mitsubishi Lancer Evo VI / 90s rally-bred JDM sedan |
| `gbargento2f` | Obey | Argento 2F | 90s Audi RS2 Avant sport wagon |
| `gbbisonhf` | Bravado | Bison HF | Ram 1500 TRX lifted off-road pickup |
| `gbbisonstx` | Bravado | Bison STX | Single-cab dirty work Ram pickup |
| `gbcaracaragsx` | Vapid | Caracara GSX | Ford F-150 Raptor off-road pickup |
| `gbdice` | Karin | Dice | Japanese Kei mini-truck (Honda Acty / Suzuki Carry) |
| `gbelegyrh2` | Annis | Elegy RH2 | Classic 70s Hakosuka Skyline GT-R |
| `gbesurfer` | BF | e-Surfer | VW ID. Buzz modern retro beach/surfer EV van |
| `gbhurricane` | Brute | Hurricane | 90s GMC Syclone sport pickup |
| `gbkisairs` | Karin | Kisai RS | Toyota GR Yaris rally hot hatch |
| `gbkomodagt` | Lampada | Komoda GT | Classic Alfa Romeo GTV6 sport coupe |
| `gbmochi` | Annis | Mochi | NA Mazda Miata MX-5 roadster |
| `gbmogulrs` | Karin | Mogul RS | Subaru 22B / Evo-era AWD rally sedan |
| `gbmojave` | Karin | Mojave | Toyota Tacoma TRD Pro pickup |
| `gbraidillon` | Toundra | Raidillon | Classic Alpine A310 French sport coupe (moved from _MP) |
| `gbretinueloz` | Vapid | Retinue Lozspeed | Ford Escort RS Cosworth rally hatch |
| `gbsteedcrew` | Vapid | Steed Crewmate | Classic Ford Econoline crew/overland van |
| `gbsteedvan` | Vapid | Steed | Classic Ford Econoline work/cargo van |
| `gbtahomagt` | Declasse | Tahoma GT | Classic 70s Chevy Monte Carlo / Chevelle muscle |
| `gbvigerorat` | Declasse | Vigero Rattler | Rusty weathered 70s Camaro (Sandy Shores / South LS) |
| `gbvivant` | Bordeaux | Vivant | 80s Peugeot 205 compact hatchback |
| `gbzero` | Grotti | Zero | 80s Fiat Uno boxy budget econobox |

## `VEH_COUNTRYSIDE_OFFROAD` — Blaine County Dirt / Trails & Quarry (8 Gabz models)
**Where it spawns:** Blaine County off-road trails, Paleto Bay (42%), Davis Quartz Quarry (100%!)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbbisonhf` | Bravado | Bison HF | Ram 1500 TRX lifted off-road pickup |
| `gbbisonstx` | Bravado | Bison STX | Single-cab dirty work Ram pickup |
| `gbcaracaragsx` | Vapid | Caracara GSX | Ford F-150 Raptor off-road pickup |
| `gbmogulrs` | Karin | Mogul RS | Subaru 22B / Evo-era AWD rally sedan |
| `gbmojave` | Karin | Mojave | Toyota Tacoma TRD Pro pickup |
| `gbretinueloz` | Vapid | Retinue Lozspeed | Ford Escort RS Cosworth rally hatch |
| `gbsteedvan` | Vapid | Steed | Classic Ford Econoline work/cargo van |
| `gbtempestafs` | Pegassi | Tempesta Fuoristrada | Lamborghini Huracan Sterrato lifted off-road exotic |

## `VEH_SALT` — Sandy Shores & Alamo Sea South Shore (11 Gabz models)
**Where it spawns:** Sandy Shores town (90% of all traffic)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbbisonhf` | Bravado | Bison HF | Ram 1500 TRX lifted off-road pickup |
| `gbbisonstx` | Bravado | Bison STX | Single-cab dirty work Ram pickup |
| `gbcaracaragsx` | Vapid | Caracara GSX | Ford F-150 Raptor off-road pickup |
| `gbdice` | Karin | Dice | Japanese Kei mini-truck (Honda Acty / Suzuki Carry) |
| `gbhurricane` | Brute | Hurricane | 90s GMC Syclone sport pickup |
| `gbmojave` | Karin | Mojave | Toyota Tacoma TRD Pro pickup |
| `gbsteedcrew` | Vapid | Steed Crewmate | Classic Ford Econoline crew/overland van |
| `gbsteedvan` | Vapid | Steed | Classic Ford Econoline work/cargo van |
| `gbvigerorat` | Declasse | Vigero Rattler | Rusty weathered 70s Camaro (Sandy Shores / South LS) |
| `gbvivant` | Bordeaux | Vivant | 80s Peugeot 205 compact hatchback |
| `gbzero` | Grotti | Zero | 80s Fiat Uno boxy budget econobox |

## `VEH_FREEWAY` — Highways & Interstates (56 Gabz models)
**Where it spawns:** All 123 freeway zones: Great Ocean, Senora, Los Santos, Del Perro, Olympic, La Puerta & Palomino Fwys (30–35%)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gb811s2` | Pfister | 811 S2 | Porsche 911 Speedster open-top exotic |
| `gbadmiral` | Dundreary | Admiral | Classic Lincoln Town Car / full-size American sedan |
| `gbargento7f` | Obey | Argento 7F | Modern Audi RS7 luxury sportback |
| `gbargento7fs` | Obey | Argento 7F Sportback | Modern Audi RS6 Avant luxury wagon |
| `gbbanshees` | Bravado | Banshee S | Dodge Viper ACR-style American supercar |
| `gbbisonstx` | Bravado | Bison STX | Single-cab dirty work Ram pickup |
| `gbboxboy` | Brute | Boxboy | Classic USPS/UPS step van delivery truck |
| `gbbuffalohf` | Bravado | Buffalo Hellfire | Restomod 1970 Dodge Charger muscle coupe |
| `gbcaracaragsx` | Vapid | Caracara GSX | Ford F-150 Raptor off-road pickup |
| `gbclubxr` | BF | Club XR | Modern VW Golf GTI / R hot hatch |
| `gbcometcl` | Pfister | Comet Classic | Classic air-cooled Porsche 911 coupe |
| `gbcomets1t` | Pfister | Comet S1 Turbo | Classic Porsche 930/964 Turbo |
| `gbcomets2r` | Pfister | Comet S2R | Modern Porsche 911 GT3 / S2R |
| `gbcomets2rc` | Pfister | Comet S2RC | Modern Porsche 911 Cabriolet (Del Perro/Vinewood) |
| `gbcyphergts` | Ubermacht | Cypher GTS | Modern BMW M2/M4 GTS coupe |
| `gbdelivere` | Hijak | Deliver-E | Rivian EDV electric parcel delivery van |
| `gbdominatorgsx` | Vapid | Dominator GSX | Modern Ford Mustang GT muscle coupe |
| `gbdomle` | Vapid | Dominator LE | Restomod 1967 Mustang Fastback collector muscle |
| `gbechelon` | BF | Echelon | Modern Peugeot 508 sleek European sedan |
| `gbechelons` | BF | Echelon Sportback | Modern European sportback sedan |
| `gbeon` | Coil | Eon | Tesla Model 3/S everyday EV sedan |
| `gberotiq` | Bollokan | E-Rotiq | Hyundai Ioniq 5 N modern EV crossover |
| `gbesperta` | Bravado | Rumpo Esperta | Modern Ram ProMaster work/cargo van |
| `gbesurfer` | BF | e-Surfer | VW ID. Buzz modern retro beach/surfer EV van |
| `gbgresleystx` | Bravado | Gresley STX | Modern Dodge Durango SRT performance SUV |
| `gbhades` | Dundreary | Hades | Mercury Marauder / blacked-out full-size American sedan |
| `gbharmann` | Benefactor | Harmann | Mercedes-Maybach S-Class flagship luxury sedan |
| `gbhedra` | Vulcar | Hedra | Modern Volvo S60 Polestar sleek sedan |
| `gbhedrakombi` | Vulcar | Hedra Kombi | Modern Volvo V60 Polestar wagon |
| `gblod4` | Coil | LOD-4 | Tesla Cybertruck (Vinewood/Rockford/Freeways) |
| `gbmilano` | Grotti | Milano GTS | Modern Ferrari 812 / Roma Italian GT |
| `gbmojave` | Karin | Mojave | Toyota Tacoma TRD Pro pickup |
| `gbneonct` | Pfister | Neon Cross Turismo | Porsche Taycan Cross Turismo luxury EV |
| `gbnexusrr` | Dinka | Nexus RR | Modern Honda NSX |
| `gbnobile` | Grotti | Nobile | Ferrari Purosangue luxury exotic SUV |
| `gbronin` | Emperor | Ronin | Lexus LFA V10 supercar |
| `gbsapphire` | Enus | Sapphire | Rolls-Royce Spectre ultra-luxury EV coupe |
| `gbschlagenr` | Benefactor | Schlagen Roadster | Mercedes-AMG GT Roadster |
| `gbschlagensp` | Benefactor | Schlagen SP | Mercedes-AMG GT Coupe |
| `gbschwartzers` | Benefactor | Schwartzer S | Modern Mercedes-AMG C63/CLE luxury sport coupe |
| `gbscoutgsx` | Vapid | Scout GSX | Modern Ford Explorer ST SUV |
| `gbsentinelgts` | Ubermacht | Sentinel GTS-R | Modern BMW M4/M8 GTS coupe |
| `gbshogun` | Karin | Shogun | Modern Toyota GR Supra sports coupe |
| `gbsolace` | Dewbauchee | Solace | Aston Martin DB11/Vantage luxury GT |
| `gbsolacev` | Dewbauchee | Solace Vitesse | Aston Martin performance GT |
| `gbstanierle` | Vapid | Stanier LE | Ford Crown Victoria classic American sedan |
| `gbstarlight` | Vulcar | Starlight | Modern Polestar 2 electric crossover |
| `gbsteedvan` | Vapid | Steed | Classic Ford Econoline work/cargo van |
| `gbsultanrsx` | Karin | Sultan RSx | Modern Subaru WRX STI AWD sports sedan |
| `gbtenfr` | Obey | 10F Spyder | Audi R8 Spyder (mixed rich/mid/freeway) |
| `gbturismogt` | Grotti | Turismo 300GT | Classic Ferrari 308/328 GTB (mixed rich/mid/freeway) |
| `gbvoyager` | MTL | Voyager 6x4-T | Freightliner Cascadia 6x4-T semi tractor |
| `gbvoyager2` | MTL | Voyager 4x2-T | Freightliner Cascadia 4x2-T semi tractor |
| `gbvoyagerb` | MTL | Voyager 6x4-B | MTL Voyager 6x4-B heavy box freight truck |
| `gbvoyagerb2` | MTL | Voyager 4x2-B | MTL Voyager 4x2-B medium box truck |
| `gbzr350` | Annis | ZR350 | 90s Mazda RX-7 FD JDM sports coupe |

## `VEH_HAULAGE` — Port / Docks / Heavy Freight (5 Gabz models)
**Where it spawns:** Port of Los Santos (80%), Elysian Island (80%), La Puerta (20%), Stadium (15%), East LS & Freeways (10%)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbvoyager` | MTL | Voyager 6x4-T | Freightliner Cascadia 6x4-T semi tractor |
| `gbvoyager2` | MTL | Voyager 4x2-T | Freightliner Cascadia 4x2-T semi tractor |
| `gbvoyagerb` | MTL | Voyager 6x4-B | MTL Voyager 6x4-B heavy box freight truck |
| `gbvoyagerb2` | MTL | Voyager 4x2-B | MTL Voyager 4x2-B medium box truck |
| `gbvoyagerh` | MTL | Voyager 6x2-H | MTL Voyager 6x2-H industrial heavy hauler |

## `VEH_UTILITY` — Industrial East LS & Service (8 Gabz models)
**Where it spawns:** Cypress Flats (30%), La Mesa (30%), Murrieta Heights (30%), East Los Santos (30%), El Burro Heights (10%)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbbisonstx` | Bravado | Bison STX | Single-cab dirty work Ram pickup |
| `gbboxboy` | Brute | Boxboy | Classic USPS/UPS step van delivery truck |
| `gbdelivere` | Hijak | Deliver-E | Rivian EDV electric parcel delivery van |
| `gbdice` | Karin | Dice | Japanese Kei mini-truck (Honda Acty / Suzuki Carry) |
| `gbesperta` | Bravado | Rumpo Esperta | Modern Ram ProMaster work/cargo van |
| `gbsteedcrew` | Vapid | Steed Crewmate | Classic Ford Econoline crew/overland van |
| `gbsteedvan` | Vapid | Steed | Classic Ford Econoline work/cargo van |
| `gbvoyagerg` | MTL | Voyager Trash Truck | MTL Voyager Trash Truck (spawns alongside vanilla trash) |

## `VEH_LARGE_CITY` — Citywide Delivery & Food Trucks (5 Gabz models)
**Where it spawns:** 7–10% overlay across 48 urban districts + Paleto Bay (runs alongside vanilla mule/pounder/taco)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbboxboy` | Brute | Boxboy | Classic USPS/UPS step van delivery truck |
| `gbboxboyft` | Brute | Boxboy Food Truck | Step-van food truck (spawns alongside vanilla taco) |
| `gbdelivere` | Hijak | Deliver-E | Rivian EDV electric parcel delivery van |
| `gbesperta` | Bravado | Rumpo Esperta | Modern Ram ProMaster work/cargo van |
| `gbvoyagerb2` | MTL | Voyager 4x2-B | MTL Voyager 4x2-B medium box truck |

## `VEH_TAXI` — Airport & City Taxis (4 Gabz models)
**Where it spawns:** LSIA Airport (35%!), Rancho & Strawberry (8%), Mirror Park, Richman, La Puerta, Stadium, Galileo Park (7%), Vinewood (5%)

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbtaxiargento7f` | Obey | Taxi Argento 7F | Executive Audi-style taxi |
| `gbtaxieon` | Coil | Taxi Eon | Tesla EV taxi |
| `gbtaxistanierle` | Vapid | Taxi Stanier LE | Crown Vic yellow cab |
| `gbtaxistarlight` | Vulcar | Taxi Starlight | Polestar crossover taxi |

## `VEH_TRANSPORT` — City Transit (Bus + Taxis) (4 Gabz models)
**Where it spawns:** Alta, Textile City, West Vinewood (10%), South LS (8%), Downtown/Burton/Davis/Chamberlain/etc. (5%) — Gabz taxis alongside vanilla bus

| Spawn Code | Brand | Model | Look / Vibe |
|---|---|---|---|
| `gbtaxiargento7f` | Obey | Taxi Argento 7F | Executive Audi-style taxi |
| `gbtaxieon` | Coil | Taxi Eon | Tesla EV taxi |
| `gbtaxistanierle` | Vapid | Taxi Stanier LE | Crown Vic yellow cab |
| `gbtaxistarlight` | Vulcar | Taxi Starlight | Polestar crossover taxi |

---

## Full A–Z Coverage Matrix (108 / 108 Installed Civilian/Commercial Models)

| Spawn Code | Vehicle | Look / Vibe | Assigned SP Groups |
|---|---|---|---|
| `gb811s2` | Pfister 811 S2 | Porsche 911 Speedster open-top exotic | `VEH_RICH`, `VEH_FREEWAY` |
| `gbadmiral` | Dundreary Admiral | Classic Lincoln Town Car / full-size American sedan | `VEH_MID`, `VEH_POOR`, `VEH_FREEWAY` |
| `gbarcherpro2` | Maibatsu Archer Pro II | Mitsubishi Lancer Evo VI / 90s rally-bred JDM sedan | `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD` |
| `gbargento2f` | Obey Argento 2F | 90s Audi RS2 Avant sport wagon | `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD` |
| `gbargento7f` | Obey Argento 7F | Modern Audi RS7 luxury sportback | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbargento7fs` | Obey Argento 7F Sportback | Modern Audi RS6 Avant luxury wagon | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbbanshees` | Bravado Banshee S | Dodge Viper ACR-style American supercar | `VEH_RICH`, `VEH_FREEWAY` |
| `gbbisonhf` | Bravado Bison HF | Ram 1500 TRX lifted off-road pickup | `VEH_COUNTRYSIDE_OFFROAD`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_SALT` |
| `gbbisonstx` | Bravado Bison STX | Single-cab dirty work Ram pickup | `VEH_COUNTRYSIDE_ONROAD`, `VEH_COUNTRYSIDE_OFFROAD`, `VEH_SALT`, `VEH_UTILITY`, `VEH_POOR`, `VEH_FREEWAY` |
| `gbboxboy` | Brute Boxboy | Classic USPS/UPS step van delivery truck | `VEH_LARGE_CITY`, `VEH_UTILITY`, `VEH_FREEWAY` |
| `gbboxboyft` | Brute Boxboy Food Truck | Step-van food truck (spawns alongside vanilla taco) | `VEH_LARGE_CITY` |
| `gbbriosof` | Grotti Brioso Fulmine | Modern Fiat 500e boutique city EV | `VEH_MID`, `VEH_RICH` |
| `gbbuffalohf` | Bravado Buffalo Hellfire | Restomod 1970 Dodge Charger muscle coupe | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbcaracaragsx` | Vapid Caracara GSX | Ford F-150 Raptor off-road pickup | `VEH_COUNTRYSIDE_OFFROAD`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_SALT`, `VEH_FREEWAY` |
| `gbcheetahs` | Grotti Grotti Cheetah S | Ferrari Enzo — excluded (player-only exotic) | *Excluded* |
| `gbclubxr` | BF Club XR | Modern VW Golf GTI / R hot hatch | `VEH_MID`, `VEH_FREEWAY` |
| `gbcometcl` | Pfister Comet Classic | Classic air-cooled Porsche 911 coupe | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbcometclf` | Pfister Comet Classic Florio | Classic Porsche 911 Targa / Speedster | `VEH_RICH` |
| `gbcomets1t` | Pfister Comet S1 Turbo | Classic Porsche 930/964 Turbo | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbcomets1tf` | Pfister Comet S1 Turbo Florio | Classic Porsche Turbo Targa | `VEH_RICH` |
| `gbcomets2r` | Pfister Comet S2R | Modern Porsche 911 GT3 / S2R | `VEH_RICH`, `VEH_FREEWAY` |
| `gbcomets2rc` | Pfister Comet S2RC | Modern Porsche 911 Cabriolet (Del Perro/Vinewood) | `VEH_RICH`, `VEH_FREEWAY` |
| `gbcyphergts` | Ubermacht Cypher GTS | Modern BMW M2/M4 GTS coupe | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbdelivere` | Hijak Deliver-E | Rivian EDV electric parcel delivery van | `VEH_LARGE_CITY`, `VEH_UTILITY`, `VEH_FREEWAY` |
| `gbdice` | Karin Dice | Japanese Kei mini-truck (Honda Acty / Suzuki Carry) | `VEH_UTILITY`, `VEH_POOR`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_SALT` |
| `gbdominatorgsx` | Vapid Dominator GSX | Modern Ford Mustang GT muscle coupe | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gbdomle` | Vapid Dominator LE | Restomod 1967 Mustang Fastback collector muscle | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbechelon` | BF Echelon | Modern Peugeot 508 sleek European sedan | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gbechelons` | BF Echelon Sportback | Modern European sportback sedan | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gbelegyrh2` | Annis Elegy RH2 | Classic 70s Hakosuka Skyline GT-R | `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD` |
| `gbemerus` | Progen Emerus | McLaren Senna hypercar (spawns stock) | `VEH_RICH` |
| `gbemerussb1` | Progen Emerus SB1 | McLaren Sabre hypercar (spawns stock) | `VEH_RICH` |
| `gbeon` | Coil Eon | Tesla Model 3/S everyday EV sedan | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gberotiq` | Bollokan E-Rotiq | Hyundai Ioniq 5 N modern EV crossover | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gbesperta` | Bravado Rumpo Esperta | Modern Ram ProMaster work/cargo van | `VEH_UTILITY`, `VEH_LARGE_CITY`, `VEH_MID`, `VEH_FREEWAY` |
| `gbesurfer` | BF e-Surfer | VW ID. Buzz modern retro beach/surfer EV van | `VEH_MID`, `VEH_RICH`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_FREEWAY` |
| `gbgresleystx` | Bravado Gresley STX | Modern Dodge Durango SRT performance SUV | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gbhades` | Dundreary Hades | Mercury Marauder / blacked-out full-size American sedan | `VEH_MID`, `VEH_POOR`, `VEH_FREEWAY` |
| `gbharmann` | Benefactor Harmann | Mercedes-Maybach S-Class flagship luxury sedan | `VEH_RICH`, `VEH_FREEWAY` |
| `gbhedra` | Vulcar Hedra | Modern Volvo S60 Polestar sleek sedan | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gbhedrakombi` | Vulcar Hedra Kombi | Modern Volvo V60 Polestar wagon | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gbhurricane` | Brute Hurricane | 90s GMC Syclone sport pickup | `VEH_POOR`, `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_SALT` |
| `gbimpaler` | Declasse Impaler LE | 2000s Chevy Impala everyday budget sedan | `VEH_POOR`, `VEH_MID` |
| `gbimpalerdlx` | Declasse Impaler Deluxe | 1960s Chevy Impala lowrider (South LS) | `VEH_POOR`, `VEH_MID` |
| `gbirisz` | Bollokan Iris Z | Modern Hyundai i30 N compact hot hatch | `VEH_MID` |
| `gbissimetro` | Weeny Issi Metro | Modern Mini Cooper city hatch | `VEH_MID`, `VEH_RICH` |
| `gbkisairs` | Karin Kisai RS | Toyota GR Yaris rally hot hatch | `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD` |
| `gbkomodagt` | Lampada Komoda GT | Classic Alfa Romeo GTV6 sport coupe | `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD` |
| `gblaner4fh` | Obey Laner 4FH | Modern Audi S3/RS3 hot hatch | `VEH_MID`, `VEH_RICH` |
| `gblod4` | Coil LOD-4 | Tesla Cybertruck (Vinewood/Rockford/Freeways) | `VEH_RICH`, `VEH_FREEWAY` |
| `gbmeteor` | Pfister Meteor | Porsche Carrera GT open-top exotic (spawns stock) | `VEH_RICH` |
| `gbmilano` | Grotti Milano GTS | Modern Ferrari 812 / Roma Italian GT | `VEH_RICH`, `VEH_FREEWAY` |
| `gbmochi` | Annis Mochi | NA Mazda Miata MX-5 roadster | `VEH_MID`, `VEH_RICH`, `VEH_COUNTRYSIDE_ONROAD` |
| `gbmogulrs` | Karin Mogul RS | Subaru 22B / Evo-era AWD rally sedan | `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_COUNTRYSIDE_OFFROAD` |
| `gbmojave` | Karin Mojave | Toyota Tacoma TRD Pro pickup | `VEH_COUNTRYSIDE_OFFROAD`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_SALT`, `VEH_FREEWAY` |
| `gbmugello` | Grotti Turismo Mugello | Classic Italian race/exotic — excluded (player-only) | *Excluded* |
| `gbneonct` | Pfister Neon Cross Turismo | Porsche Taycan Cross Turismo luxury EV | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbnexus1` | Dinka Nexus | Classic 90s Honda NSX | `VEH_RICH`, `VEH_MID` |
| `gbnexusrr` | Dinka Nexus RR | Modern Honda NSX | `VEH_RICH`, `VEH_FREEWAY` |
| `gbnobile` | Grotti Nobile | Ferrari Purosangue luxury exotic SUV | `VEH_RICH`, `VEH_FREEWAY` |
| `gbprospero` | Pegassi Prospero | Lamborghini Revuelto flagship supercar | `VEH_RICH` |
| `gbraidillon` | Toundra Raidillon | Classic Alpine A310 French sport coupe (moved from _MP) | `VEH_RICH`, `VEH_COUNTRYSIDE_ONROAD` |
| `gbretinueloz` | Vapid Retinue Lozspeed | Ford Escort RS Cosworth rally hatch | `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_COUNTRYSIDE_OFFROAD` |
| `gbromulus` | Annis Romulus | 90s Nissan Silvia / 240SX street drift coupe | `VEH_MID`, `VEH_POOR` |
| `gbronin` | Emperor Ronin | Lexus LFA V10 supercar | `VEH_RICH`, `VEH_FREEWAY` |
| `gbrumina` | Annis Rumina | 90s Nissan Silvia S15 street tuner coupe | `VEH_MID`, `VEH_POOR` |
| `gbsapphire` | Enus Sapphire | Rolls-Royce Spectre ultra-luxury EV coupe | `VEH_RICH`, `VEH_FREEWAY` |
| `gbschlagenr` | Benefactor Schlagen Roadster | Mercedes-AMG GT Roadster | `VEH_RICH`, `VEH_FREEWAY` |
| `gbschlagensp` | Benefactor Schlagen SP | Mercedes-AMG GT Coupe | `VEH_RICH`, `VEH_FREEWAY` |
| `gbschrauber` | Benefactor Schrauber | Classic 80s Mercedes-Benz 190E / W124 sedan | `VEH_MID`, `VEH_POOR` |
| `gbschwartzers` | Benefactor Schwartzer S | Modern Mercedes-AMG C63/CLE luxury sport coupe | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbscoutgsx` | Vapid Scout GSX | Modern Ford Explorer ST SUV | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gbsentinelgts` | Ubermacht Sentinel GTS-R | Modern BMW M4/M8 GTS coupe | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbshogun` | Karin Shogun | Modern Toyota GR Supra sports coupe | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbsidewinder` | Maxwell Sidewinder | Classic Shelby Cobra 427 roadster (coastal/hills) | `VEH_RICH` |
| `gbsolace` | Dewbauchee Solace | Aston Martin DB11/Vantage luxury GT | `VEH_RICH`, `VEH_FREEWAY` |
| `gbsolacev` | Dewbauchee Solace Vitesse | Aston Martin performance GT | `VEH_RICH`, `VEH_FREEWAY` |
| `gbstanierle` | Vapid Stanier LE | Ford Crown Victoria classic American sedan | `VEH_MID`, `VEH_POOR`, `VEH_FREEWAY` |
| `gbstarlight` | Vulcar Starlight | Modern Polestar 2 electric crossover | `VEH_MID`, `VEH_RICH`, `VEH_FREEWAY` |
| `gbsteedcrew` | Vapid Steed Crewmate | Classic Ford Econoline crew/overland van | `VEH_UTILITY`, `VEH_POOR`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_SALT` |
| `gbsteedvan` | Vapid Steed | Classic Ford Econoline work/cargo van | `VEH_UTILITY`, `VEH_POOR`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_COUNTRYSIDE_OFFROAD`, `VEH_SALT`, `VEH_FREEWAY` |
| `gbsultanrsx` | Karin Sultan RSx | Modern Subaru WRX STI AWD sports sedan | `VEH_MID`, `VEH_FREEWAY` |
| `gbtahomagt` | Declasse Tahoma GT | Classic 70s Chevy Monte Carlo / Chevelle muscle | `VEH_POOR`, `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD` |
| `gbtaxiargento7f` | Obey Taxi Argento 7F | Executive Audi-style taxi | `VEH_TAXI`, `VEH_TRANSPORT` |
| `gbtaxieon` | Coil Taxi Eon | Tesla EV taxi | `VEH_TAXI`, `VEH_TRANSPORT` |
| `gbtaxistanierle` | Vapid Taxi Stanier LE | Crown Vic yellow cab | `VEH_TAXI`, `VEH_TRANSPORT` |
| `gbtaxistarlight` | Vulcar Taxi Starlight | Polestar crossover taxi | `VEH_TAXI`, `VEH_TRANSPORT` |
| `gbtempestafs` | Pegassi Tempesta Fuoristrada | Lamborghini Huracan Sterrato lifted off-road exotic | `VEH_RICH`, `VEH_COUNTRYSIDE_OFFROAD` |
| `gbtenfr` | Obey 10F Spyder | Audi R8 Spyder (mixed rich/mid/freeway) | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbterrorizer` | HVY Terrorizer | Armored SWAT / MRAP truck — excluded from traffic | *Excluded* |
| `gbtokage` | Dinka Tokage (USDM) | 90s USDM Acura Integra DC2 street tuner | `VEH_MID`, `VEH_POOR` |
| `gbtokage2` | Dinka Tokage (JDM) | 90s JDM Honda Integra Type R street tuner | `VEH_MID`, `VEH_POOR` |
| `gbtoreroxpr1` | Pegassi Torero XPR-1 | Wedge track supercar — excluded (player-only) | *Excluded* |
| `gbtr3s` | Progen TR3-S | Progen TR3-S hypercar (spawns stock) | `VEH_RICH` |
| `gbturismogt` | Grotti Turismo 300GT | Classic Ferrari 308/328 GTB (mixed rich/mid/freeway) | `VEH_RICH`, `VEH_MID`, `VEH_FREEWAY` |
| `gbturismogts` | Grotti Turismo 300GT Spider | Classic Ferrari 308/328 GTS Spider (mixed rich/mid) | `VEH_RICH`, `VEH_MID` |
| `gbvigerorat` | Declasse Vigero Rattler | Rusty weathered 70s Camaro (Sandy Shores / South LS) | `VEH_POOR`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_SALT` |
| `gbvivant` | Bordeaux Vivant | 80s Peugeot 205 compact hatchback | `VEH_POOR`, `VEH_MID`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_SALT` |
| `gbvivantgrb` | Bordeaux Vivant GrB | Peugeot 205 T16 Group B widebody rally car — excluded (player-only) | *Excluded* |
| `gbvoyager` | MTL Voyager 6x4-T | Freightliner Cascadia 6x4-T semi tractor | `VEH_HAULAGE`, `VEH_FREEWAY` |
| `gbvoyager2` | MTL Voyager 4x2-T | Freightliner Cascadia 4x2-T semi tractor | `VEH_HAULAGE`, `VEH_FREEWAY` |
| `gbvoyagerb` | MTL Voyager 6x4-B | MTL Voyager 6x4-B heavy box freight truck | `VEH_HAULAGE`, `VEH_FREEWAY` |
| `gbvoyagerb2` | MTL Voyager 4x2-B | MTL Voyager 4x2-B medium box truck | `VEH_HAULAGE`, `VEH_LARGE_CITY`, `VEH_FREEWAY` |
| `gbvoyagerg` | MTL Voyager Trash Truck | MTL Voyager Trash Truck (spawns alongside vanilla trash) | `VEH_UTILITY` |
| `gbvoyagerh` | MTL Voyager 6x2-H | MTL Voyager 6x2-H industrial heavy hauler | `VEH_HAULAGE` |
| `gbzeitgeist` | Benefacprog Zeitgeist | Mercedes SLR McLaren 722 (spawns stock) | `VEH_RICH` |
| `gbzero` | Grotti Zero | 80s Fiat Uno boxy budget econobox | `VEH_POOR`, `VEH_COUNTRYSIDE_ONROAD`, `VEH_SALT` |
| `gbzr350` | Annis ZR350 | 90s Mazda RX-7 FD JDM sports coupe | `VEH_MID`, `VEH_FREEWAY` |
