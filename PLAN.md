# PLAN.md — ENSO Lab Typhoon Design Game

## Scope

Standalone static web game. Players pick typhoon environment cards without knowing whether each strengthens or weakens the storm, run **Run simulation**, then review GFS-based East Asia wind flow, typhoon power, **Hong Kong region impact**, learning score, and walkthroughs.

Files:

- `typhoon-game.html`
- `typhoon-game.css`
- `typhoon-game.js`
- `README.md`
- `PLAN.md`

## References

- NOAA JetStream — tropical cyclone development and vertical wind shear
- NOAA/AOML — wind shear and intensity
- NWS Hurricane Anatomy — warm water, moisture, low shear
- Hong Kong Observatory — tropical cyclone warnings and case reports

## Game logic

Educational relative-score model. Base power 48. Factor weights and synergies are hidden until after simulation.

**Strengthening factors:** high SST (+18), deep ocean heat (+13), low shear (+12), moist air (+10), convergence (+9), outflow (+8)

**Weakening factors:** landfall (-20), strong shear (-18), dry air (-12), cold water (-11), friction (-8), eyewall cycle (-7)

**Synergies:** rapid intensification (+8), ventilation (+5), structure collapse (-6), inland decay (-7)

## Optional scenario view

- **Historical:** Mangkhut (2018), Hato (2017), Vicente (2012) with reference metrics and loadable card sets
- **What-if:** direct harbour landfall, southern graze, rapid weakening

## Visualization

- Predictions hidden while selecting cards
- `regionDamage` drives CSS variables and synthetic typhoon position near Hong Kong
- Canvas wind field: GFS u/v bilinear interpolation, particle trails, Natural Earth coastlines
- Camera centred on the Pearl River Delta (default lon 114.2°, lat 21.5°)

## Score formula

1. `power = clamp(5, 100, basePower + factorWeights + synergy)`
2. `windRisk`, `rainRisk`, `surgeRisk` from selected factors
3. `regionDamage = clamp(0, 100, round(0.46*windRisk + 0.34*rainRisk + 0.20*surgeRisk))`
4. `score = clamp(0, 1000, round(1000 - regionDamage*9.2 - max(0, power-70)*1.8 + weakeningBonus))`

## Manual verification

1. Open `typhoon-game.html`
2. Confirm English UI and Hong Kong region labels
3. Open Historical / What-if tabs and load a scenario
4. Run simulation and compare with reference metrics
5. Reset clears state
6. Check mobile layout
