# Smart Multi-Plant Monitoring System

An ESP32 device that watches three houseplants at once and tells you, in plain language,
which one needs attention and why. Soil moisture per pot, shared light and climate
sensing, per-pot plant care profiles, and a touchscreen UI that defaults to a face rather
than a wall of numbers.

Built as a cyber-physical systems university team project. It is a product-oriented
prototype, not a scientific instrument: no irrigation, no nutrient sensing, no disease
diagnosis, no cloud.

> **Status:** working prototype, validated on hardware. The source is in a private
> repository because it is university coursework. This README describes the design.

![Enclosure render, exploded and opened views](enclosure.png)

---

## What it does

Three pots, one shared room-environment sensor group.

- **Per-pot soil moisture** from capacitive probes, smoothed and sanity-checked.
- **Shared light, temperature and humidity** for the room.
- **Per-pot care profile** chosen from 11 plant families, saved to flash so it survives a
  reboot.
- **State per plant** — Collecting / Good / Warning / Critical / Error — with an
  explainable reason code, never a bare colour.
- **Predictive warnings** from recent trends: *likely to need water soon*, *moisture
  dropping steadily*, *trending toward overwatering*, *not enough daily light today*.
- **Monitoring continues with the screen off.** The button turns the display off, not the
  device.

---

## Hardware

| Part | Role | Interface |
|---|---|---|
| ESP32 DevKit C V4 | MCU | — |
| 3× capacitive soil moisture V1.2 | one per pot | ADC |
| BH1750 | ambient light | I2C |
| DHT22 | temperature + humidity | 1-wire |
| 2.4" ILI9341 TFT | display | SPI |
| XPT2046 | touch controller | SPI |
| Momentary button | screen off / restart | GPIO |

Powered over USB-C. The enclosure is a parametric OpenSCAD model — a two-shell printable
case built around the actual assembled electronics rather than a generic box, with the
perfboard standoffs, moisture-cable exit slots, sensor vent grille and port cutouts all
placed from the real build.

---

## Architecture

```
main.cpp          non-blocking millis() scheduler + UI/input state machine
env_sensor        BH1750 + DHT22 reads, EMA filtering, validity flags
moisture_sensor   per-pot ADC reads, calibration, filtering
plant_profile     the 11 care families and their thresholds
classification    immediate state rules: sensor faults, temp/humidity bands
predictive        trend-based moisture + rolling 24 h light warnings
history           per-plant ring buffer (60 snapshots) + daily-light tracker
display           face / detail / family-picker screens
```

`main.cpp` owns the shared plant and environment state and wires the modules together on
four independent cadences: moisture every 1 s, environment every 5 s, redraw gated by a
dirty flag, history snapshot every 60 s. Nothing blocks, so touch stays responsive at a
50 ms poll while sensors sample on their own schedule.

### The split that mattered most

Moisture state is **not** decided from an instant reading.

An early version classified straight from the current sample, and it flickered — a probe
nudged in the soil, or a single noisy ADC read, would flip a plant between Good and
Warning and back. Classification was split in two:

- The immediate layer handles what is true *right now*: a disconnected probe, a stale
  sensor, a temperature or humidity band breach. These are safe to judge instantly.
- The predictive layer owns every moisture verdict, computed from the rolling history
  buffer and its slope. A plant is only called dry once the trend agrees.

The reason-code priority is explicit and documented in the header, so two modules writing
to the same state field can never disagree about who wins.

### Care profiles, not a species database

Cheap capacitive probes give calibrated *relative* moisture, not species-level plant
physiology. A database of individual species would have implied a precision the hardware
cannot deliver. Instead there are 10 real care families — succulent, balanced houseplant,
moisture-loving tropical, low-light drought-tolerant, culinary herb, orchid, flowering
houseplant, indoor palm, citrus, carnivorous — plus an explicit *Generic* fallback for
"none of these".

Changing a pot's family resets that pot's history and predictive state, because snapshots
recorded under the old thresholds would otherwise misclassify it for a while under the
new ones.

### Interface

Three screens:

- **Face** (default) — the selected plant, a mood face, and a short state label in a
  tinted pill badge.
- **Detail** — moisture, light, temperature, humidity and rolling 24 h light status, each
  row colour-coded with a plain-language hint. Auto-returns to face mode on idle.
- **Family picker** — long-press the face circle for ~0.8 s; all 11 families on one
  screen, tap to apply immediately.

Gestures are classified from raw touch: tap, swipe to change plant, and long-press with a
15 px drift tolerance so a slightly shaky hold is not read as a drag. Every family name is
kept to 14 characters or fewer so it always fits on one line at the size it is drawn.

---

## Validation

Test evidence was captured on the physical prototype, not in simulation: state and reason
codes verified against serial logs across three plant profiles, environmental thresholds
checked against realistic indoor readings, and hysteresis behaviour logged to confirm the
debounce actually suppresses flicker.

---

## Scope

**Deliberately excluded:** irrigation actuation, nutrient sensing, disease or biological
diagnosis, required cloud connectivity, and heavy ML models. The predictive layer is a
trend and slope model over a 60-sample ring buffer — small enough to explain in a
sentence, which is the point.

---

Firmware built with PlatformIO on the Arduino framework for ESP32.
