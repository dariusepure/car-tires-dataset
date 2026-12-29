# Car Tires Dataset (`car-tires-dataset`)

A structured dataset of automotive tire brands, grouped product lines, common European tire sizes, and transparent brand logos — using the same architecture as `car-specs-dataset`.

## Dataset Overview

- **Brands:** 28
- **Models:** 118
- **Size entries:** 3034
- **Unique sizes:** 66

## Repository Structure

```text
car-tires-dataset/
├── data/
│   └── <brand>/                   # 28 tire brand folders
│       └── <model_slug>.json      # One JSON per tire model family (includes sizes)
├── logos/                         # Transparent brand logos (<brand>.png)
├── index.json                     # Fast lookup index: brand → [{ model, slug, path, season }]
├── manifest.json                  # Dataset summary stats & brand list
└── README.md
```

## Brands & Models (28 brands, 118 models)

### Barum (`barum`) — Czech Republic (Budget / Mid-Range)
Bravuris, Brillantis, Polaris, Quartaris

### BFGoodrich (`bfgoodrich`) — United States (Mid-Range)
Advantage, g-Force Winter, g-Grip All Season, All-Terrain

### Bridgestone (`bridgestone`) — Japan (Premium)
Turanza, Potenza, Blizzak, Weather Control

### Continental (`continental`) — Germany (Premium)
EcoContact, PremiumContact, SportContact, WinterContact, AllSeasonContact

### Debica (`debica`) — Poland (Budget)
Passio, Presto, Frigo, Navigator

### Dunlop (`dunlop`) — United Kingdom (Premium)
Sport BluResponse, Sport Maxx, Winter Sport, Sport All Season

### Falken (`falken`) — Japan (Mid-Range)
Sincera, Ziex, Azenis, Eurowinter, Euroall Season

### Firestone (`firestone`) — United States (Mid-Range)
Roadhawk, Winterhawk, Multiseason

### Fulda (`fulda`) — Germany (Mid-Range)
EcoControl, SportControl, Kristall Control, MultiControl

### Goodyear (`goodyear`) — United States (Premium)
EfficientGrip, Eagle F1, UltraGrip, Vector 4Seasons

### Hankook (`hankook`) — South Korea (Mid-Range)
Kinergy Eco, Ventus Prime, Ventus evo, Winter i*cept, Kinergy 4S

### Kleber (`kleber`) — France (Mid-Range)
Dynaxer, Krisalp, Quadraxer

### Kormoran (`kormoran`) — Poland (Budget)
Road, Road Performance, Snow, All Season

### Kumho (`kumho`) — South Korea (Mid-Range)
Ecowing, Ecsta, WinterCraft, Solus 4S

### Laufenn (`laufenn`) — South Korea (Budget / Mid-Range)
G FIT EQ, S FIT EQ, I FIT, G FIT 4S

### Matador (`matador`) — Slovakia (Budget)
Hectorra, Nordicca, All Weather Evo

### Michelin (`michelin`) — France (Premium)
Energy Saver, Primacy, Pilot Sport, Alpin, Pilot Alpin, CrossClimate

### Nexen (`nexen`) — South Korea (Mid-Range)
N'Blue, N'Fera, Winguard, N'Blue 4Season

### Nokian (`nokian`) — Finland (Mid-Range)
Wetproof, Powerproof, Snowproof, Seasonproof

### Pirelli (`pirelli`) — Italy (Premium)
Cinturato, P Zero, Scorpion, Cinturato Winter, Sottozero, Scorpion Winter, Cinturato All Season, Scorpion All Season

### Sailun (`sailun`) — China (Budget)
Atrezzo, Ice Blazer, Atrezzo 4Seasons

### Sava (`sava`) — Slovenia (Budget / Mid-Range)
Perfecta, Intensa, Eskimo, Adapto

### Semperit (`semperit`) — Austria (Mid-Range)
Comfort-Life, Speed-Life, Master-Grip, Speed-Grip, AllSeason-Grip

### Tigar (`tigar`) — Serbia (Budget)
Touring, High Performance, Ultra High Performance, Winter, All Season

### Toyo (`toyo`) — Japan (Mid-Range)
NanoEnergy, Proxes, Snowprox, Celsius

### Uniroyal (`uniroyal`) — Belgium (Mid-Range)
RainExpert, RainSport, WinterExpert, AllSeasonExpert

### Vredestein (`vredestein`) — Netherlands (Premium / Mid-Range)
Ultrac, Wintrac, Quatrac

### Yokohama (`yokohama`) — Japan (Premium / Mid-Range)
BluEarth, Advan, BluEarth*Winter, BluEarth-4S
