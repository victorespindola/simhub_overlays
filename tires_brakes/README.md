# Tires & Brakes SimHub Overlay

A top-down car layout overlay for [SimHub](https://www.simhubdash.com/) displaying live tyre temperatures, brake temperatures, tyre pressures, and tyre compound for all four wheels.

## Layout

```
[BRK FR] [TIRE FR]       [TIRE FL] [BRK FL]
              [Compound]
[BRK RR] [TIRE RR]       [TIRE RL] [BRK RL]
```

- **Tyre indicators** (95×80px rounded rectangles) — show tyre temperature (large) and pressure (small)
- **Brake indicators** (52×80px rounded rectangles) — sit alongside each tyre, showing brake temperature
- **Compound label** — centered between front and rear rows, displays the active tyre compound
- **Left wheels** (FL, RL): tyre inboard, brake outboard
- **Right wheels** (FR, RR): brake inboard, tyre outboard

## Color Coding

| State    | Tyre Temp   | Brake Temp  | Color   |
|----------|-------------|-------------|---------|
| Cold     | < 60°C      | < 200°C     | Blue    |
| Optimal  | 60–100°C    | 200–600°C   | Green   |
| Hot      | > 100°C     | > 600°C     | Red     |

Ring border color and glow follow tyre temperature. Brake indicator border and glow follow brake temperature.

## Data Sources

Uses `DataCorePlugin.GameData.NewData` properties:
- `TyreTemperature{FrontLeft,FrontRight,RearLeft,RearRight}`
- `BrakeTemperature{FrontLeft,FrontRight,RearLeft,RearRight}`
- `TyrePressure{FrontLeft,FrontRight,RearLeft,RearRight}`
- `TyreCompound` / `TyreCompoundName` / `TyreSetName`
