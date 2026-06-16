# TankLevel — PLC Tank Level Simulation (Ladder Diagram)

A Ladder Diagram Add-On Instruction (AOI) that simulates a tank with manual fill/drain controls, safety alarms, and automatic protective actions.


---

## Overview

The AOI (`TankLevel_LD`) models a tank whose level ranges from **0% to 100%**. An operator can fill or drain the tank via two input buttons. A simulated safety relay monitors the level and enforces automatic shutoffs and emergency draining to protect the tank.

---

## Tags

### Inputs

| Tag | Type | Description |
|---|---|---|
| `FillButton` | BOOL | Opens the fill valve when TRUE |
| `DrainButton` | BOOL | Opens the drain valve when TRUE |

### Outputs

| Tag | Type | Default | Description |
|---|---|---|---|
| `Level` | REAL | 50.0 | Current tank level (0–100%) |
| `SafetyRelayHigh` | BOOL | 0 | High level alarm — active at >= 80% |
| `SafetyRelayLow` | BOOL | 0 | Low level alarm — active at <= 20% |

### Local (Internal)

| Tag | Type | Default | Description |
|---|---|---|---|
| `FillRate` | REAL | 1.3 | % added to level per scan when filling |
| `DrainRate` | REAL | 0.9 | % removed from level per scan when draining |
| `SafetyRelayEmpty` | BOOL | 0 | Empty alarm — active when level = 0% |
| `SafetyRelayCritical` | BOOL | 0 | Critical alarm — active when level > 95% |

---

## Logic (Rungs)

| Rung | Condition | Action | Purpose |
|---|---|---|---|
| 0 | `NOT SafetyRelayHigh` AND `FillButton` | `Level + FillRate → Level` | Fill tank; auto shutoff at 80% |
| 1 | `NOT SafetyRelayEmpty` AND (`DrainButton` OR `SafetyRelayCritical`) | `Level - DrainRate → Level` | Drain tank; auto drain above 95%; stop when empty |
| 2 | `Level > 100` | `MOVE 100 → Level` | Clamp level at 100% |
| 3 | `Level < 0` | `MOVE 0 → Level` | Clamp level at 0% |
| 4 | `Level >= 80` | `OTE SafetyRelayHigh` | Set high alarm |
| 5 | `Level <= 20` | `OTE SafetyRelayLow` | Set low alarm |
| 6 | `Level == 0` | `OTE SafetyRelayEmpty` | Set empty alarm |
| 7 | `Level > 95` | `OTE SafetyRelayCritical` | Set critical alarm |

---

## Safety Behavior

- **Auto shutoff (80%)** — `SafetyRelayHigh` is sealed into the fill rung as a normally-closed contact. Once the level reaches 80%, the fill valve is locked out regardless of `FillButton` state.
- **Auto drain (95%)** — `SafetyRelayCritical` is wired in parallel with `DrainButton` on the drain rung. If the level exceeds 95%, draining activates automatically without operator input.
- **Empty shutoff (0%)** — `SafetyRelayEmpty` is a normally-closed contact on the drain rung. Once the tank reaches 0%, the drain is blocked to prevent the pump running dry.

---

## Tests

| Test | Input | Scans | Expected Output |
|---|---|---|---|
| Fill increases level | `FillButton = 1` | 1 | `Level = 51.3` |
| Drain decreases level | `DrainButton = 1` | 1 | `Level = 49.1` |
| High alarm triggers | `FillButton = 1` | 24 | `SafetyRelayHigh = 1` |
| Low alarm triggers | `DrainButton = 1` | 34 | `SafetyRelayLow = 1` |
| Level clamps at 100 | `FillButton = 1` | 40 | `Level = 100` |
| Level clamps at 0 | `DrainButton = 1` | 57 | `Level = 0` |

---


