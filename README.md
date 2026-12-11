# <img src="https://cdn.jsdelivr.net/gh/krobipd/ioBroker.hueemu@main/admin/hue-emu-logo.svg" width="48" align="top" /> ioBroker.hueemu

**Release:** [![npm version](https://img.shields.io/npm/v/iobroker.hueemu)](https://www.npmjs.com/package/iobroker.hueemu) ![stable](https://iobroker.live/badges/hueemu-stable.svg) ![Installations](https://iobroker.live/badges/hueemu-installed.svg) [![npm downloads](https://img.shields.io/npm/dt/iobroker.hueemu)](https://www.npmjs.com/package/iobroker.hueemu)

**Build:** [![Test and Release](https://github.com/krobipd/ioBroker.hueemu/actions/workflows/test-and-release.yml/badge.svg)](https://github.com/krobipd/ioBroker.hueemu/actions/workflows/test-and-release.yml) ![Node](https://img.shields.io/badge/node-%3E%3D22-brightgreen) ![TypeScript](https://img.shields.io/badge/TypeScript-strict-blue) [![License](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Sentry](https://img.shields.io/badge/error%20reporting-Sentry-362d59?logo=sentry&logoColor=white)](https://github.com/ioBroker/plugin-sentry#plugin-sentry)

**Support:** [![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b?logo=ko-fi)](https://ko-fi.com/krobipd) [![PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://paypal.me/krobipd)

> [!IMPORTANT]
> This adapter cannot be installed from github

Emulates a [Philips Hue](https://www.philips-hue.com) Bridge (v2, BSB002) so that ioBroker devices appear as Hue lights to clients that only support the Hue API.

It is meant for older devices and apps that only speak the Hue API — Logitech Harmony Hub, Bosch Smart Home Controller, legacy Echo firmware, in-wall touch panels, old control systems with a Hue plugin. Modern Alexa, Google Home and Apple Home support Matter directly; for them use the [ioBroker Matter adapter](https://github.com/ioBroker/ioBroker.matter).

[🇺🇸 Documentation](./docs/en/README.md) · [🇩🇪 Dokumentation](./docs/de/README.md)

---

## Features

- **Hue API v1** — Bridge model BSB002 (Hue Bridge v2)
- **UPnP/SSDP Discovery** — found automatically by clients that search via SSDP (Alexa, Harmony); any other client connects by the bridge's IP address
- **Direct state mapping** — Point to any ioBroker state, no bridge scripts
- **Device assistant** — scan ioBroker for mappable lights and add them automatically, or add and edit each light by hand
- **Light types** — On/Off, Dimmable, Color Temperature, Color, Color without white
- **Per-device value scale** — detected from the source state where it is declared, and always adjustable by hand
- **Lights without a switch** — a dimmer that only offers a brightness state is driven by that state
- **Relative commands** — "a bit darker", "a bit warmer" and dimmer rockers adjust the current value
- **Persistent bridge identity** — restarts keep the same identity, clients never have to search for the bridge again
- **Localized state names** — admin labels follow the ioBroker system language
- **Automatic migration** — legacy `createLight` setups are converted to the admin configuration on first start

---

## Sentry / Error reporting

**This adapter uses Sentry libraries to automatically report exceptions and code errors to the developers.** Reporting is active by default. It stays off when the ioBroker diagnostics setting is `none` (`diag` in the system configuration), when data reporting is disabled for this instance or its host (`disableDataReporting`), and on CI systems. A report contains the error with its stack trace and technical context such as versions and platform, plus an anonymous installation ID.

For details and how to disable it, see the [Sentry plugin documentation](https://github.com/ioBroker/plugin-sentry#plugin-sentry). Error reporting requires js-controller 3.0 or newer.

---

## Requirements

- **Node.js >= 22**
- **ioBroker js-controller >= 7.2.5**
- **ioBroker Admin >= 8.3.5**

---

## Ports

| Port | Protocol  | Purpose                                                 | Configurable                        |
| ---- | --------- | ------------------------------------------------------- | ----------------------------------- |
| 8080 | TCP/HTTP  | Hue Bridge API (Alexa needs 80)                         | Yes — clients are informed via SSDP |
| 1900 | UDP       | SSDP/UPnP Discovery                                     | No — fixed by the UPnP standard     |
| —    | TCP/HTTPS | Optional, only with **Use HTTPS** (newer Echos try 443) | Yes                                 |

---

## Configuration

### Network Settings

The instance is created stopped: choose the Host / IP and the port first, then start it.

| Option                           | Description                                                                                                                                                  | Default        |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------- |
| **Host / IP Address**            | Address the bridge listens on. `0.0.0.0`: all interfaces, each client is told the host's address in its network. A set address limits it to that network     | 0.0.0.0        |
| **Port**                         | HTTP port for the Hue API                                                                                                                                    | 8080           |
| **MAC Address**                  | Bridge MAC (auto-generated if empty)                                                                                                                         | —              |
| __Trust X-Forwarded-* headers__  | Only behind a trusted reverse proxy that strips client-supplied forwarding headers; the forwarded address then shows in the debug log instead of the proxy's | off            |
| **Use HTTPS**                    | Only for newer Echos — see "HTTPS" below. HTTP keeps running beside it                                                                                       | off            |
| **HTTPS Port**                   | Shown with **Use HTTPS**. Newer Echos try `443`                                                                                                              | —              |
| Certificate fields               | Shown with **Use HTTPS**: a certificate ioBroker holds (system settings → Certificates), optionally Let's Encrypt collections of the acme adapter            | ioBroker's own |

### HTTPS

HTTPS is an option for one case only, and it is the user's matter:

- **HTTPS is only for newer Echos**, which also try port 443 — so the **HTTPS Port** must be `443`.
- **The Harmony uses HTTP only**, as do the network announcement and older Echos: switching HTTPS on gains the Harmony nothing, and HTTP always keeps running.
- **HTTPS protects nothing here**: the Echo does not check the certificate, and HTTP stays open beside it.

The bridge takes the certificate chosen in the certificate fields from ioBroker — it no longer makes one of its own. A certificate ioBroker does not hold stops the instance with a notification until the settings are fixed; HTTPS on without an HTTPS port does the same. An installation that served HTTPS with an earlier version keeps it: the update switches **Use HTTPS** on once when an HTTPS port was set.

### Deleting Datapoints

When the adapter no longer provides a datapoint — a light deleted on its card, an object of an earlier version — it deletes it. These two options decide what happens to a datapoint you record (history, sql, influxdb):

| Option                               | Description                                                                                  | Default |
| ------------------------------------ | -------------------------------------------------------------------------------------------- | ------- |
| **Delete datapoints with recording** | Off: a datapoint with recording stays and is counted in the log — check it manually          | on      |
| **Delete the recorded data too**     | Shown with the first option. Each recording instance deletes the data of the datapoint first | off     |

### Adding Devices

Open the **Devices** tab. There are two ways to add lights:

**Manually** — click **Add light**, enter a name, choose a light type, and map the ioBroker states with the object browser.

**Automatically** — click **Search lights**. The adapter scans your objects for things that look like lights (on/off, dimmers, color-temperature and color lights) and shows the mappable ones as a checklist — tick the ones you want and only those are added. Whatever it finds but cannot map is counted in the result message, so nothing disappears without a word.

A light the assistant adds keeps its value scales on "Automatic": at every start the adapter reads them from the bound state — a hue that runs 0–360 as degrees, a brightness with `%` or a 0–100 range as percent. Where a state declares neither a unit nor a range, the adapter's default applies — check it on the light's card if a color or brightness looks off, and set it by hand.

Each light shows as a card — use **Edit** to change its mapping or **Delete** to remove it. A change takes effect at once, without a restart. Every light is also a device in the object tree (`hueemu.0.lights.<n>`, see below); its number stays with it for good — a deleted light's number is never handed out again.

### Lights Without an On/Off State

Some dimmers expose only a brightness state and no separate switch (a HomeMatic dimmer channel, for example). Those work: brightness carries on/off, so a source value of 0 reads as off and anything above as on. Switching off writes 0; switching on writes full brightness, because a source sitting at 0 no longer knows what it used to be.

### Supported Light Types

| Type                    | States                                | Hue Model |
| ----------------------- | ------------------------------------- | --------- |
| **On/Off**              | `on` (clients see a dimmable light)   | LWB007    |
| **Dimmable**            | `on`, `bri`                           | LWB010    |
| **Color Temperature**   | `on`, `bri`, `ct`                     | LTW001    |
| **Color Light**         | `on`, `bri`, `ct`, `hue`, `sat`, `xy` | LCT003    |
| **Color without white** | `on`, `bri`, `hue`, `sat`, `xy`       | LST001    |

A lamp that has color but no white temperature (a light strip, for example) is picked as **Color without white** by hand — the search offers every color lamp as **Color Light**. The client then shows no white slider.

### Pairing

Before any client can connect, pairing must be activated:

1. ioBroker Objects → `hueemu.0` → set **`startPairing`** to `true`
2. Start the device search / pairing in your client app within **50 seconds**
3. After successful pairing a new entry appears under `hueemu.0.clients.*`

A client-supplied username longer than 64 characters is replaced by a generated one.

### Connecting with Alexa (older Echo without Matter)

> If you have a current Echo, use the [Matter adapter](https://github.com/ioBroker/ioBroker.matter) instead.

Alexa is strict about how it reaches a Hue bridge:

- Set the **Port** to `80` — current Echo devices only look for the bridge there.
- Switch **Use HTTPS** on and set the **HTTPS Port** to `443` — newer Echo firmware also tries HTTPS and reports the lights as unresponsive when nothing answers there. See "HTTPS" above.
- A port below 1024 needs the right to bind it; the ioBroker installer grants that to Node.js on Linux. If the log says the port cannot be bound, that right is missing.
- First-generation Echo devices no longer support the Hue bridge path.
- Alexa handles at most 49 lights per bridge — with more, it finds none.
- Use one emulated bridge per Alexa account: two instances announce lights under the same identifiers and Alexa mixes them up.

1. Activate pairing (see above)
2. Alexa App → Devices → `+` → Philips Hue → choose **Philips Hue V1**
3. If you have several Echo devices, let only one of them search
4. The bridge is discovered automatically

### Connecting with Logitech Harmony Hub

1. Activate pairing (see above)
2. In the MyHarmony desktop software: Devices → Add Device → Scan for devices (or Lighting → Philips Hue)
3. Confirm pairing within 50 seconds

---

## State Tree

```
hueemu.0.
├── info/
│   ├── connection       — Whether the bridge is answering Hue clients
│   └── error            — Why it is not answering (empty while it works)
├── startPairing         — Enable pairing mode for 50 seconds (button)
├── disableAuth          — Disable authentication (switch)
├── clients/             — Paired client devices
│   └── {model}-{xxxx}   — The device type a client paired with (xxxx: last 4 characters of its key, kept in the instance data folder)
└── lights/              — The lights the bridge offers
    └── {n}              — One light, named as in the device manager; n is its Hue light number
```

If `info.connection` stays `false` after a start, look at `info.error`: an error from the
system (a port that is already taken, for example) appears there as it is; for a problem
the adapter diagnoses itself (no port set, no usable address) it shows `Unknown` and the
log carries the explanation.

---

## Troubleshooting

### Upgrading from 0.x / legacy createLight mode

If you used the old `createLight` JSON state to define lights, your devices are **automatically migrated** on first start. The adapter reads your existing device objects and turns them into lights under `hueemu.0.lights` — no restart needed. No manual action required — your existing scripts and automations continue to work as before.

**Optional improvement:** The old system used internal adapter states as intermediaries, requiring separate scripts to control the actual devices. You can now open the adapter settings and change the state mappings to point **directly** to your device states (e.g. `hm-rpc.0.dimmer.LEVEL` instead of `hueemu.0.1.state.bri`).

### Bridge not found

- Ensure the UPnP port (1900) is not blocked by a firewall
- With **Host / IP** on `0.0.0.0` the bridge tells each client the host's address in that client's network — a client in a network the host is not part of gets no answer
- Check firewall rules on the ioBroker host

### Client finds no devices / pairing fails

- Set `startPairing` to `true` in ioBroker Objects → `hueemu.0` **before** starting the device search in your client — you have 50 seconds
- Ensure at least one device is configured
- Check adapter logs for errors

### State changes not working

- Verify state IDs in device configuration
- The scale is normally determined from the datapoint itself (its unit and its range) and applies to reading AND writing. Pick it by hand only for a datapoint that declares neither — for brightness and saturation `Percent (0..100)`, `Normalized (0..1)`, `Raw (1..254 Hue)` or `Byte (0..255)`; for color temperature `Native (no conversion)` (mired), `Kelvin` or `Percent (0..100, 0 = cold)`.
- `ct` range is 153–500 (Mireds)

### Deleting a paired client

Delete its entry under `hueemu.0.clients` — the key stops working at once, no restart needed.

### Downgrading

Going back to an older version is not supported. Version 1.19.0 and older keep the bridge identity and the lights in the instance settings and find neither in their new places: they create a new identity, so every client has to search for the bridge and pair again, and they offer no lights until you add them anew. Below 1.18.0 the older version also no longer finds the listen address under its new key and numbers the lights anew, so Alexa sees different lamps.

---

## Changelog

<!--
    Placeholder for the next version (at the beginning of the line):
    ### **WORK IN PROGRESS**
-->

### **WORK IN PROGRESS**

- New: The used ports (HTTP and, with HTTPS on, the HTTPS port) are reported to js-controller 8, which warns when a port is used twice.

### 2.0.0 (2026-11-20)

- New: Two new options decide whether a vanished datapoint you record is deleted and whether its recorded data goes too.
- Changed: The bridge now answers only clients in its own networks, with a chosen address only those in that network.
- Changed: Saving the settings can no longer reset the bridge identity.
- Changed: A damaged identity file stops the start with an error.
- Changed: The lights moved from the settings into the object tree (lights) — a change in the device manager takes effect without a restart.
- Changed: A paired client's object is now named after its device type, e.g. clients.harmony-hub-ac37; every pairing stays.
- Improved: The keys of paired clients no longer show in the object tree.
- Changed: An alias on a paired client's object follows it to the new object.
- Changed: Going back to 1.19.0 or older is not supported — that version creates a new bridge identity and finds no lights.
- Changed: The undocumented /health route is gone.
- Changed: Pairing has no limit any more — every device that asks within the 50 seconds is paired.
- Fixed: A text switch (e.g. EIN/AUS) that a client switched on is now read back as on.
- Fixed: A light bound to another datapoint no longer keeps the old datapoint's scale.
- Fixed: A client's pairing date no longer changes with every rename or object update.
- Fixed: A UDN or MAC that is not text no longer stops the start.
- Fixed: A stray write to one of the adapter's read-only datapoints is no longer confirmed.
- Fixed: Opening the device manager right after the instance started no longer fails.
- Fixed: A new instance shows "Unknown" as the reason until its first start instead of an empty text.
- Fixed: A bridge that cannot start, for example on a taken port, now ends with an error and js-controller restarts it.
- New: A wrong setting, for example an invalid port, stops the instance with a notification in the admin — it starts again when you save the settings.
- Changed: Listening on all addresses, the bridge now works in every network of the host.
- Fixed: A message the adapter does not know (sendTo from a script) now gets an error answer instead of none.
- New: Light type "Color without white".
- Improved: A chosen address the host does not have no longer stops the bridge — it listens on every address and warns once.
- Improved: The settings always open on the first tab, Configuration.
- Changed: HTTPS is switched on with the new option "Use HTTPS" and takes a certificate ioBroker holds instead of its own; an HTTPS port set before keeps HTTPS on.

### 1.19.0 (2026-09-25) — stable

- Fixed: With an HTTPS port the instance no longer restarts endlessly — the certificate key is now really stored encrypted, and a key that does not fit its certificate is replaced.
- Fixed: Clients that send no or another content type (phue, curl) can pair and switch again instead of getting error 901 from the bridge.
- Fixed: The number of a deleted light is never handed out again, not even the highest one — Alexa no longer mistakes a new lamp for the old one.
- New: Color temperature in percent (e.g. tradfri) and brightness from 0 to 255 are recognized and converted, and both can be chosen by hand on the light's card.
- Improved: Values are fitted to the target datapoint — clamped to its range, never written into a read-only state, and a text switch gets its own ON/OFF.
- Fixed: Switching off with a brightness in the same command now stays off for every light, and a group the bridge does not have no longer switches all lights.
- Fixed: Deleting a paired client in the admin now revokes its access at once instead of only at the next restart of the instance.
- Improved: The light search also finds relays and dimmers assigned to the function Light, and offers a lamp with a device and channel level only once.
- Fixed: openHAB's Hue binding can read the bridge again (time stamps in the bridge's format), and a color set by hue and saturation is shown as such in apps.

### 1.18.0 (2026-09-15) — stable

- Changed: The listen address and port are now stored under the standard keys the admin's port-conflict check reads — another adapter set to the bridge's port is warned before it collides.
- Improved: Your configured Host / IP address survives the update unchanged — nothing to re-enter, and the bridge keeps listening where it did before.
- Fixed: Every light now keeps its number for good — deleting or reordering a light no longer shifts the others, so Alexa keeps switching the lamp it was set up with (numbered once, one restart).
- Fixed: A light whose datapoint is written by a script, vis or 0_userdata now follows every change — the bridge used to ignore values no device had confirmed.
- Fixed: A dimmer without an on/off state is no longer offered and stored again on every "Search lights" run, and a light named by a translated object name is offered under that name instead of its id.
- Fixed: Two lights bound to the same datapoint get two separate cards — deleting the second one used to remove the first.
- Fixed: A client that pairs while the bridge is still loading its client list no longer risks being refused until the next restart.
- Fixed: A light whose datapoint was deleted now reports itself unreachable with default values instead of serving the last value it had seen.
- Changed: A state attribute no Hue light has is answered with the bridge's own error 6 instead of a success — for single lights and groups alike.

### 1.17.1 (2026-09-07)

- Improved: The switch that turns off authentication now warns what it really does — every client on the network is then served without a key and can pair itself.

### 1.17.0 (2026-09-06)

- Fixed: Brightness and saturation left on "Auto" are now written in the unit the datapoint really uses — a percent dimmer no longer receives Hue values like 127 or 254.
- Fixed: The scale of a light added by hand is now determined from the datapoint as well, exactly like a light found by the search.
- Fixed: A pairing that could not be stored is no longer reported as successful — the client retries instead of losing access at the next restart.
- Fixed: A client key is now checked exactly as it was issued; a key that merely resembles a paired one is rejected.
- New: The instance now shows in the object tree whether the bridge is answering, and why not when it is not.
- Fixed: On a host with Docker or a VPN, the automatically announced address is now the real network address instead of a virtual one.
- Fixed: A light whose configured datapoint does not exist is reported as unreachable instead of pretending to work.
- Fixed: Edit and delete in the devices tab always act on the light you clicked, even when the list changed in the meantime.
- Improved: The first start after this update completes the scales of lights added earlier — if it finds anything to complete, the instance restarts once.

[Older changelogs can be found there](CHANGELOG_OLD.md)

## Credits

This adapter would not exist without [Christopher Holomek](https://github.com/holomekc), who built the original Hue bridge emulator on GitHub back in 2020. The code has since been rewritten from the ground up — but the idea, and the proof that it works, are his.

---

## Support

- [ioBroker Forum](https://forum.iobroker.net/)
- [GitHub Issues](https://github.com/krobipd/ioBroker.hueemu/issues)

### Support Development

This adapter is free and open source. If you find it useful, consider buying me a coffee:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/krobipd)
[![PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg?style=for-the-badge)](https://paypal.me/krobipd)

---

## License

MIT License

Copyright (c) 2020-2021 Christopher Holomek <holomekc.github@gmail.com>  
Copyright (c) 2026 krobi <krobi@power-dreams.com>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

_Developed with assistance from Claude.ai_
