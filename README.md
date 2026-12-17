# Home Assistant blueprints

Blueprints I use in my own Home Assistant and share with the community.

| Blueprint | Description |
| --- | --- |
| [🧹 Vacuum Maintenance & Off-Peak Charging (Roborock)](#-vacuum-maintenance--off-peak-charging-roborock) | Consumables, errors, dock water levels and solar/price-driven off-peak charging for Roborock vacuums |
| [🚗 Tibber Smart Charging — Departure Times from Calendar](#-tibber-smart-charging--departure-times-from-calendar) | Sets the weekly Tibber smart-charging departure times from your calendar |
| [❄️ Car Preconditioning Before Departure](#%EF%B8%8F-car-preconditioning-before-departure) | Preconditions the car before you leave, with a Cancel button on your phone first |
| [🔔 Doorbell Press with Frigate GIF](#-doorbell-press-with-frigate-gif) | Snapshot notification at once, replaced by the animated Frigate GIF a few seconds later |

---

## 🧹 Vacuum Maintenance & Off-Peak Charging (Roborock)

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ffbloemhof%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fvacuum-maintenance.yaml)

One blueprint to monitor a Roborock vacuum (and optionally its dock) through the
official [Roborock integration](https://www.home-assistant.io/integrations/roborock/).
Pick the vacuum and dock devices; all entities are detected automatically.

<img src="docs/images/vacuum-notifications.png" alt="Notifications on Android: battery boost, dock clean water empty, vacuum trapped with Locate/Resume buttons, main brush overdue with Reset button" width="400">

<details>
<summary>Setup screenshots</summary>

<img src="docs/images/vacuum-setup.png" alt="Blueprint setup: vacuum, dock, notify action and feature toggles" width="700">

<img src="docs/images/vacuum-description.png" alt="Blueprint description in the automation editor" width="700">
<img src="docs/images/vacuum-timing.png" alt="Timing and threshold settings, including solar peak and price sensor" width="700">

</details>

### Features

- 🧹 **Consumable parts**: main brush, side brush, filter and sensors on the vacuum,
  strainer and cleaning brush on the dock. The notification has a **Reset** button
  that presses the matching `button.reset_*_consumable`.
- 📅 **Hasn't cleaned in a while**: daily check against the last clean.
- 🚨 **Errors**: vacuum and dock error sensors with readable names, which you can
  override or translate. **Locate** and **Resume** buttons when the robot is trapped
  or its wheels are off the ground. Sent and cleared the moment the state changes,
  plus a daily reminder while it is still active.
- 💧 **Dock water levels**: clean water tank empty, dirty water tank full. Sent and
  cleared immediately, with a daily reminder while the tank is still empty or full.
- ⚡ **Off-peak charging window**: sets `time.*_off_peak_start` / `_end` around
  tomorrow's solar peak (for example from Solcast), or otherwise on the cheapest
  consecutive block of tomorrow's [Nord Pool](https://github.com/custom-components/nordpool)
  prices. Works with both hourly and 15-minute prices.
- 🔋 **Battery boost**: if a round ends early on a low battery (an aging battery that
  can't finish a full round), off-peak charging is paused so the dock charges right
  away. It is switched back on once the battery is full.
- 🌐 Every notification text can be changed, so you can translate the blueprint
  completely.

Each feature can be switched off on its own.

### Requirements

- Home Assistant **2024.10** or newer
- The Roborock integration
- The [Companion app](https://companion.home-assistant.io/) for notifications
  (`notify.mobile_app_*`)
- Optional: a solar forecast sensor with a timestamp of tomorrow's peak, and/or a
  Nord Pool (custom integration) price sensor with a `raw_tomorrow` attribute

### Good to know

- **Entity detection** works by entity-ID suffix (for example `_main_brush_time_left`,
  `_dirty_box_full`). English and Dutch entity names are supported. If you renamed
  an entity ID, or your model doesn't have the entity, that feature does nothing.
  There are no errors.
- **Dock**: on auto-empty/auto-wash models the dock is a separate device in Home
  Assistant. Select it under *🔌 Dock* for water levels and dock consumables.
- **Errors, water levels and battery boost** react immediately: template triggers
  follow the auto-detected entities, so there is no polling. A safety-net check runs
  3 times a day and catches anything a trigger missed (for example during a
  restart). A push message is only sent when a state changes, so the 500-per-day
  push limit of the Companion app is not at risk.
- **After a restart** while a tank is still empty/full or an error is still active,
  the notification is sent again.
- **Off-peak window**: if neither a solar peak nor tomorrow's prices are available,
  the current window is left unchanged. Select the price sensor in the blueprint so
  the window is recalculated as soon as tomorrow's prices arrive.
- **Battery boost** turns `switch.*_off_peak_charging` back on at the "full"
  threshold. It does not do this if you switched it off yourself in Home Assistant.
- **iOS**: notifications and buttons work. Sticky/persistent notifications and
  custom icons are Android-only.
- **Multiple vacuums**: create one automation per vacuum. Notification tags and
  buttons are unique per robot.

### Changelog

- **2026-11-23 (2)**: errors, water levels and battery boost now react immediately
  through template triggers instead of a 5-minute poll; a safety-net check runs 3
  times a day. An error or tank that recovers quickly is cleared right away. Error
  and water entities are matched by domain, so `button.*_resolve_dock_error` can no
  longer be mistaken for the dock error sensor.
- **2026-11-23**: a skipped poll (restart, busy Home Assistant) no longer swallows an
  error or water-level change: changes are checked since the previous run. Problems
  that are still active are re-sent at the daily check time.
- **2026-11-22**: first public release. Errors and water levels now only notify on a
  state change, and the off-peak window supports 15-minute prices. There is a new
  price sensor input, and the window is kept when no prices are known. Notification
  buttons are only handled by the instance that owns the entities, and tags are
  unique per vacuum. The optional dock picker no longer
  shows "unknown device" when left empty.

## 🚗 Tibber Smart Charging — Departure Times from Calendar

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ffbloemhof%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftibber-departure-times.yaml)

Tibber smart charging needs a departure time for each weekday. This blueprint keeps
those in sync with a calendar, so the car is ready when you actually leave and
Tibber can charge at the cheapest hours on days you stay home.

Every day at a time you choose, it reads the next 7 days of the calendar and works
out a departure time for each weekday:

- 🏢 **Keyword events**: an event whose title contains one of your keywords (for
  example `office`) sets a fixed departure time (default 07:30).
- 🏷️ **Tagged events**: an event whose title contains the tag (default `[car]`,
  for example *Dentist [car]*) sets the departure time to the event start minus an
  offset (default 60 minutes). All-day tagged events use the fixed time.
- 🕳️ **No matching event**: the departure time for that day is cleared, or left
  as it is if you switch that option off.

With several matching events on one day, the earliest time wins. Only days that
change are sent to Tibber.

### Features

- 📋 Optional persistent notification with the week plan and what changed,
  dismissed automatically after a time you choose.
- 🚨 Your own actions (for example a phone notification) when the calendar can't
  be read. The departure times are left alone in that case.
- 🌐 Weekday names and summary texts can be changed, so you can translate it.
- 🔄 Optionally reloads the integration first, so changes made in the Tibber app
  are seen before comparing.

### Requirements

- Home Assistant **2024.10** or newer
- The [Tibber Grid Reward](https://github.com/JohNan/homeassistant-tibber_grid_rewards)
  custom integration (HACS), which provides `tibber_grid_reward.set_departure_time`
  and the `time.*_departure_time_<weekday>` entities
- A calendar entity (Google, CalDAV, local calendar, ...)

### Good to know

- **Entity detection**: the departure-time entities of the selected car are found
  by their entity-ID suffix (`_departure_time_monday` and so on). If you renamed
  them, that day is skipped and named in the logbook entry.
- **7 days**: Tibber stores one time per weekday, so planning further ahead isn't
  possible.
- **Event dates**: an event counts for the day it starts on.
- **Multiple cars**: create one automation per car.

### Changelog

- **2026-11-22**: first public release.

## ❄️ Car Preconditioning Before Departure

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ffbloemhof%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcar-precondition.yaml)

Preconditions the car shortly before you leave, but asks first. A few minutes in
advance a notification with a **Cancel** button goes to one or more phones. If
nobody cancels, your preconditioning actions run.

### Features

- ⏰ **Any departure source**: an `input_datetime` (date + time), a timestamp
  sensor, or a time-only entity (taken as today). Only departures today count.
  Combine it with the [Tibber blueprint](#-tibber-smart-charging--departure-times-from-calendar)
  rules or your own planner.
- 🔔 **Cancel first**: the notification goes out *time to cancel + lead time*
  before departure. Pressing **Cancel** on any phone stops it and clears the
  notification on all of them.
- 🔥 **Your own actions**: turn on a `climate` entity, a climate switch, press a
  wake-up button first; any brand or integration works.
- ✅ **Only when it makes sense** (all optional): outside temperature below a
  threshold (weather entity or sensor), car at home (checked again right before
  preconditioning), an event today with one of your keywords, and your own extra
  conditions.
- 🌐 Title, message and button text are configurable. Use `{{ departure }}` and
  `{{ lead }}` in the message.

### Requirements

- Home Assistant **2024.10** or newer
- The [Companion app](https://companion.home-assistant.io/) for the notification
  (`notify.mobile_app_*`). Without notify targets the actions simply run at the
  lead time.
- A way to turn on your car's climate from Home Assistant

### Good to know

- **Timing**: the automation starts when the departure time minus *lead time* and
  *time to cancel* is reached. If Home Assistant restarts inside that window, that
  departure is skipped.
- **Changing the departure** after the notification went out doesn't restart it.
- **iOS**: notification and button work; channel and sticky options are
  Android-only.

### Changelog

- **2026-11-22**: first public release.

## 🔔 Doorbell Press with Frigate GIF

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ffbloemhof%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fdoorbell-frigate-gif.yaml)

When someone rings, you get a notification with a snapshot **at once**. A few
seconds later the same notification is replaced (silently) by the **animated
GIF** of the Frigate review that covers the press, so you see the visitor walk up.

<details>
<summary>Setup screenshots</summary>

<img src="docs/images/doorbell-description.png" alt="Blueprint description in the automation editor, including the helper sensor YAML" width="700">

<img src="docs/images/doorbell-setup.png" alt="Blueprint setup: doorbell, review sensor, external URL, camera, notification and timing options" width="700">

</details>

### Features

- 📸 **Snapshot first**: the notification goes out right away, from the
  doorbell's own camera or the Frigate camera, with **View camera** and
  (optional) **View snapshot** buttons.
- 🎞️ **Then the GIF**: visitors walk into view before they ring, so Frigate is
  usually already running a review. The blueprint picks it up (or waits briefly
  for one) and replaces the notification with its preview GIF plus a
  **View animation** button.
- 🤷 **No review, no problem**: nobody detected or outside your required zones?
  The snapshot notification simply stays.
- 🔔 Works with a doorbell `binary_sensor` (off → on) or an `event` entity.
- 🌐 Title, message, icon, button texts, channel and timing are configurable;
  leave a button text empty to hide that button.

### Requirements

- Home Assistant **2024.10** or newer
- [Frigate](https://docs.frigate.video/) with the
  [Frigate integration](https://github.com/blakeblackshear/frigate-hass-integration)
  and its **notification proxy** enabled (integration options)
- Frigate reviews published over MQTT, plus the small trigger-based template
  sensor from the blueprint description (it remembers the latest review id;
  Frigate exposes no entity for it)
- The [Companion app](https://companion.home-assistant.io/) (`notify.mobile_app_*`)
- An **external URL** for Home Assistant (e.g. Nabu Casa), so the phone can load
  the GIF away from home

### Good to know

- **Android** shows the GIF animated; on **iOS** it is an attachment. The
  *View camera* button, the icon and the channel are Android-only.
- The **GIF delay** (default 10 s) decides how much of the visitor at the door
  is in the GIF; **Wait for a review** (default 15 s) covers rings without a
  running review.
- *View snapshot* copies the snapshot to `/config/www/<folder>/notify/` under an
  unguessable name (media-source links don't open from a notification). These
  files are not cleaned up by the blueprint.
- Runs in `single` mode: extra presses during a run are ignored.

### Changelog

- **2026-12-17**: notification icon is now an input (default `mdi:doorbell-video`),
  so a mailbox or gate sensor can use its own icon.
- **2026-12-13**: first public release.

## License

[MIT](LICENSE)
