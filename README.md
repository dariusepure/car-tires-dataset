# Car Tires Dataset (`car-tires-dataset`)

A structured dataset of automotive tire brands, product lines, standard tire sizes, and transparent brand logos — using the same architecture as `car-specs-dataset`.

## Dataset Overview

- **Brands:** 16
- **Models:** 73
- **Standard tire sizes:** 411

## Repository Structure

```text
car-tires-dataset/
├── data/
│   └── <brand>/                   # 16 tire brand folders
│       └── <model_slug>.json      # One JSON per tire model
├── logos/                         # Transparent brand logos (<brand>.png)
├── index.json                     # Fast lookup index: brand → [{ model, slug, path, season }]
├── manifest.json                  # Dataset summary stats & brand list
├── sizes.json                     # Deduplicated standard European tire sizes
└── README.md
```

## Brands & Models (16 brands, 73 models)

### Bridgestone (`bridgestone`) — Japan (Premium)
Turanza 6, Potenza Sport, Turanza All Season 6, Blizzak LM005

### Continental (`continental`) — Germany (Premium)
PremiumContact 7, SportContact 7, EcoContact 6, AllSeasonContact 2, WinterContact TS 870, WinterContact TS 870 P

### Dunlop (`dunlop`) — United Kingdom (Premium)
Sport Maxx RT 2, Sport BluResponse, Sport All Season, Winter Sport 5

### Falken (`falken`) — Japan (Mid-Range)
Azenis FK520, Ziex ZE310 Ecorun, EuroAll Season AS210, Eurowinter HS02

### Goodyear (`goodyear`) — United States (Premium)
Eagle F1 Asymmetric 6, EfficientGrip Performance 2, Vector 4Seasons Gen-3, UltraGrip Performance 3

### Hankook (`hankook`) — South Korea (Mid-Range)
Ventus S1 evo3, Ventus Prime 4, iON evo, Kinergy 4S2, Winter i*cept RS3, Winter i*cept evo3

### Kleber (`kleber`) — France (Budget)
Dynaxer HP4, Quadraxer 3, Krisalp HP3

### Kumho (`kumho`) — South Korea (Mid-Range)
Ecsta PS71, Ecowing ES31, Solus 4S HA32, WinterCraft WP52

### Michelin (`michelin`) — France (Premium)
Primacy 4+, Pilot Sport 5, Pilot Sport 4S, e.Primacy, CrossClimate 2, Alpin 6, Pilot Alpin 5

### Nexen (`nexen`) — South Korea (Budget)
N'Fera Sport, N'Blue S, N'Blue 4Season 2, Winguard Snow G3

### Nokian (`nokian`) — Finland (Mid-Range)
Wetproof 1, Powerproof 1, Seasonproof 1, Snowproof 2, Snowproof P

### Pirelli (`pirelli`) — Italy (Premium)
P Zero, Cinturato P7, Scorpion, Cinturato All Season SF 3, Cinturato Winter 2, P Zero Winter

### Toyo (`toyo`) — Japan (Mid-Range)
Proxes Sport 2, Proxes Comfort, Celsius AS2, Observe S944

### Uniroyal (`uniroyal`) — Belgium (Mid-Range)
RainSport 5, RainExpert 5, AllSeasonExpert 2, WinterExpert

### Vredestein (`vredestein`) — Netherlands (Mid-Range)
Ultrac, Ultrac Vorti+, Quatrac, Wintrac

### Yokohama (`yokohama`) — Japan (Mid-Range)
Advan Sport V107, BluEarth-Es ES32, BluEarth-4S AW21, BluEarth*Winter V906
