# Wireless Toothbrush Charger, KiCad PCB Design

A two-board wireless power transfer system modelled on an electric 
toothbrush charger, designed as part of a group university project.

## Project overview

The system consists of two custom PCBs communicating through inductive 
coupling: a primary board acting as the charger base, and a secondary 
board acting as the battery pack receiver. Component values were 
calculated individually for the specific power transfer requirements 
rather than taken directly from a reference design.

## Repository structure

toothbrush-charger-pcb/
│
├── wireless-power-primary/
│   ├── wireless-power-primary.kicad_pcb   # PCB layout — charger base
│   ├── wireless-power-primary.kicad_sch   # Schematic — charger base
│   ├── wireless-power-primary.kicad_pro   # KiCad project file
│   └── wireless-power-primary.csv         # Bill of materials
│
├── wireless-power-secondary/
│   ├── wireless-power-secondary.kicad_pcb # PCB layout — battery pack
│   ├── wireless-power-secondary.kicad_sch # Schematic — battery pack
│   ├── wireless-power-secondary.kicad_pro # KiCad project file
│   └── wireless-power-secondary.csv       # Bill of materials
│
└── README.md

## Design details

- Both boards designed in KiCad from schematic capture through DRC
- 4-layer stack-up with EMC-aware routing
- Inductive coupling optimised to minimise power loss across the air gap
- Components soldered by hand and system validated using oscilloscope 
  and multimeter
- Output levels verified against design targets

## Tools used

- KiCad (schematic capture, PCB layout, DRC)
- Oscilloscope and multimeter for validation