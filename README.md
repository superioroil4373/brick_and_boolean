<p align="center"><img src="https://img.shields.io/badge/status-work%20in%20progress-orange" alt="Status: work in progress"></p>

# Brick & Boolean

**Bringing a 1930s London house into the 21st century by automating what matters.**

Solar panels, a home battery, a heat pump, hot water, lights and an alarm, all run by [Home Assistant](https://www.home-assistant.io) on a Home Assistant Green. The house makes the routine decisions; the people living in it approve the ones that matter, with one tap on a phone notification.

> **Work in progress.** These are the automations running in the house today. The helper sensors they rely on, the heating automation and a few smaller automations are being tidied up and will be added. See [Status](#status).

More about the project: **[zerofriction.work](https://zerofriction.work)**

## How it started

When the solar panels went in, it didn't take long to realise the inverter's settings app was the weak link. It was so awkward that we knew we'd never go back in and change anything when our needs or the weather changed, and those things change every day, unlike the settings.

Most people online pointed to Home Assistant, so I gave in and bought a Home Assistant Green to control the panels. I didn't know how much more it would end up running.

It was also the start of my journey building with AI coding agents.

## How it grew

1. **AI reasoning over the forecasts.** The first automation came a few weeks later. It used the Claude API to reason about the best battery settings for the next day, given the weather and solar production forecasts. That alone meant connecting about four APIs, which wasn't easy.
2. **Everything else in the house.** Happy with that, I left it alone for a while, then added alarms, lights, celebrations and more.
3. **From cloud AI to a local agent.** Building those, I realised the battery didn't need an AI to reason about it: it needed good maths. The battery plan now runs entirely locally. It does the calculation, proposes the settings, and only changes them once someone approves. That was a leap.
4. **Heating and hot water.** The latest, and still in progress: heating and hot water automations that work alongside the battery one, like two agents coordinating through a set of complex, changing conditions.

This journey is far from over.

## What's here

| File | What it does |
| --- | --- |
| [`automations/battery_smart_tou.yaml`](automations/battery_smart_tou.yaml) | The battery plan. Every evening it plans tomorrow from learned data (real evening peak use, how much the battery actually gains overnight, and the solar forecast against daytime and heating load) and asks for approval. After the night charge it re-runs the same maths on the real charge level and sets a daytime "peak shield" that keeps enough charge for the expensive evening peak. In the morning it sends a review with Keep and Revert buttons. |
| [`automations/hot_water.yaml`](automations/hot_water.yaml) | Hot water on the cheapest power. Routine heating only in the overnight tariff window, banking extra heat when energy is free or in surplus, and refusing any boost that would run into the evening peak. |

### Also in the house

Home Assistant runs more than energy. Two favourites:

- **A night alarm** that gets past Do Not Disturb and speaks a warning out loud on the phone until someone deals with it.
- **An away alarm** that flashes the lights red, plays a deterrent message through the speakers and sends the robot vacuum to where the movement was detected. A small nod to *Home Alone*.

Security automations are deliberately kept out of this repository: how an alarm decides when to fire is exactly what shouldn't be public.

### How decisions get made

The automations follow the same pattern: **the house proposes, a person approves.** The battery plan, heating starts and peak-time shutdowns all arrive as phone notifications with buttons, and nothing changes without a tap, except where waiting would cost money or comfort, in which case there's a clear default and a timeout.

## Built on

- **Home Assistant** on a Home Assistant Green
- **Sunsynk** inverter and battery, controlled through the SolarSynkV3 add-on
- **Solcast** solar production forecasts
- **Daikin Altherma** heat pump and hot water tank, with a **Hive** thermostat
- The **Home Assistant companion app** for actionable notifications
- Motion sensors, smart lights, speakers and a robot vacuum

## Using these

These are written for one specific house, so they won't drop straight into another:

- **All values are fictional.** Times, tariff windows and rates, temperatures, battery size, thresholds, delays and grace periods are made-up examples that keep the logic consistent; the real configuration differs. Tune them for your own home and tariff.
- **Entity names are placeholders** for anything personal: the inverter's serial number is replaced with `INVERTER_SERIAL`. Map it to your own entities.
- **Helpers and sensors aren't included yet.** The automations rely on helper entities and template sensors (for example `sensor.predicted_ashp_load`, `sensor.battery_peak_load_avg_7d`, `binary_sensor.heating_call_active` and the `input_boolean` switches), which will be added as packages.
- **Tariff rates and battery size** are set in the battery automation's `variables`.

## Status

**Running in the house:**
- Battery planning, reassessment and review
- Hot water scheduling
- Night and away alarms (kept private)

**Coming to this repository:**
- The heating automation (offset control, approvals, Heat Now, free-energy overdrive, defrost handling)
- The helper and sensor packages the automations depend on
- Lights, celebrations and the rest
- The original battery automation that used the Claude API, kept as the earlier approach

## Licence

Released under the [MIT licence](LICENSE).

## Built with

Designed and built by [Juliano Marchese](https://zerofriction.work), with AI coding agents.
