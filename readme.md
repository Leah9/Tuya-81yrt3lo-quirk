# Tuya 81yrt3lo Zigbee 2-Channel Clamp Energy Meter — ZHA Quirk

A custom [ZHA](https://www.home-assistant.io/integrations/zha/) device quirk (handler) for the Tuya **MatSeePlus PJ-1203A** bidirectional 2-channel CT clamp energy meter, sold under Zigbee model IDs **`TS0601` / `_TZE204_81yrt3lo`** and **`_TZE284_81yrt3lo`**.

Without this quirk, the device joins a Zigbee network and routes traffic perfectly — but Home Assistant shows **no usable entities**, or all metering entities as **unavailable**.

---

## Why this file is needed

Tuya devices do not follow the Zigbee Cluster Library (ZCL). Instead of reporting measurements on standard clusters (Electrical Measurement, Metering, etc.), this meter publishes its readings as proprietary **Tuya Datapoints (DPs)** on Tuya's custom cluster `0xEF00`.

Out of the box, ZHA cannot decode these datapoints, so it treats the meter as a generic TS0601 device:

- ❌ No power (W), current (A), voltage (V), or frequency (Hz) sensors
- ❌ No forward/reverse energy (kWh) counters
- ❌ No per-channel (clamp A / clamp B) or combined A+B totals
- ❌ Cannot set the reporting interval or calibration values

The quirk translates the Tuya DPs into standard ZCL clusters so ZHA can expose them as normal entities:

| Tuya DP | Measurement | HA entity |
|---|---|---|
| 101 / 105 | Power channel A / B | Power sensor per channel |
| 106 / 108 | Energy delivered A / B | Energy sensor per channel |
| 107 / 109 | Energy received (export) A / B | Energy sensor per channel |
| 102 / 104 | Energy flow direction A / B | Used to sign the power values |
| 113 / 114 | RMS current A / B | Current sensor per channel |
| 110 / 121 | Power factor A / B | Power factor sensor per channel |
| 111 / 112 | AC frequency / voltage | Frequency & voltage sensors (combined endpoint) |
| 129 | Reporting interval (5–60 s) | Config entity |
| 116–128 | Calibration coefficients | Disabled config entities |

### Firmware bug workaround

These meters have a long-standing firmware bug: the **energy flow direction** datapoint arrives one reporting interval *late*. After power reverses direction (e.g. solar export starting), the quirk's computed signed power is briefly wrong. The quirk includes optional config switches (**"Mitigate flow A/B delay"**) that hold values for one interval to compensate. Leave them off if power only ever flows one direction.

## Compatibility

- Written for **ZHA** (Home Assistant's built-in Zigbee integration) with the modern **quirks v2** API (`TuyaQuirkBuilder`).
- Confirmed working with **Home Assistant 2026.12** (zha / zigpy / zha-quirks 2.x stack).
- Earlier HA versions that ship `zigpy.quirks.v2` should also work, but only 2026.12 has been verified on real hardware.

> **2026.12 migration note:** If you used an older copy of this quirk (widely shared in zigpy/zha-device-handlers issue [#3658](https://github.com/zigpy/zha-device-handlers/issues/3658)), it stopped loading with Home Assistant 2026.12 because:
> 1. the quirks API moved out of `zigpy` — `from zigpy.quirks.v2.homeassistant import ...` is deprecated and must become `from zhaquirks.builder import ...`, and
> 2. `ZCLAttributeDef` now validates ZCL data types, rejecting `t.uint32_t_be` (which has no ZCL type ID) — use `t.uint32_t` instead.
>
> When an import fails, ZHA logs one `Unexpected exception importing custom quirk` error and quietly ignores the file: the device still joins, still routes (appears green in the Zigbee map), but every entity shows as unavailable. This repo contains the updated, working version.

## Installation

1. On your Home Assistant instance, create a `zha_quirks` folder next to `configuration.yaml` (e.g. `/config/zha_quirks/`).

2. Download [`ts0601_power_matseeplus.py`](./ts0601_power_matseeplus.py) and place it in that folder.

3. Add the following to `configuration.yaml` (adjust the path if your config lives elsewhere):

   ```yaml
   zha:
     enable_quirks: true
     custom_quirks_path: /config/zha_quirks/
   ```

4. Restart Home Assistant.

5. Reload ZHA (**Settings → Devices & services → ZHA → ⋮ → Reload**). If the meter was paired before the quirk existed, remove and re-pair it so the quirk is applied during the device interview.

6. Verify: open the device page in ZHA — the **Zigbee info** section should now list a quirk (instead of showing no quirk line at all). Entities populate on the meter's next reporting interval (default ~5–60 s).

If nothing happens, check **Settings → System → Logs** for `Unexpected exception importing custom quirk` — that indicates the file failed to load on your stack version.

## Background & credit

- Device support discussion: [zigpy/zha-device-handlers #3658](https://github.com/zigpy/zha-device-handlers/issues/3658) (`_TZE284_81yrt3lo`) and [#2549](https://github.com/zigpy/zha-device-handlers/issues/2549) (`_TZE204_81yrt3lo`)
- This quirk is based on the community quirk shared in those threads, updated for the 2026.12 zigpy/zha-quirks 2.x refactor.
- An equivalent implementation exists for Zigbee2MQTT as `PJ-1203A`.

## Contributing

If a future Home Assistant update breaks this quirk again, please open an issue here with the `Unexpected exception importing custom quirk` traceback — these breakages are usually a one-line import/type fix.

## License

Provided as-is for the community. Feel free to reuse and improve. A pull request has been submitted upstream to zigpy/zha-device-handlers so that one day no custom quirk is needed at all.
