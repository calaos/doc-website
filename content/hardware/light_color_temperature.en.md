+++
title = 'Colour temperature'
date = 2026-12-15T00:00:00Z
weight = 45
summary = 'Warm to cold white on MQTT and Zigbee lights: configuration, rules, scripts and interfaces'
+++

## What it is

A dimmable or RGB light can also expose its **colour temperature**: the shade of its white, from warm (candle-like) to cold (daylight). Calaos handles it in **kelvins**, whatever the unit used by the device.

Colour temperature is available on MQTT lights (including Zigbee lights through [Zigbee2MQTT]({{% relref "hardware/zigbee" %}})) of type `MqttOutputLightDimmer` and `MqttOutputLightRGB`. It is **only active when the light is configured with `path_color_temp`**: without it, the light behaves exactly as before and no interface shows a temperature control.

It needs `calaos-server` 4.10.0 or later.

## Configuring the IO

In addition to the usual [MQTT parameters]({{% relref "hardware/mqtt" %}}), add the following parameters to the Dimmer or RGB light:

| Name | Type | Mandatory | Description |
|---|---|---|---|
| path_color_temp | string | yes | Path of the colour temperature in the payload received from the broker. Enables the feature. |
| data_color_temp | string | yes | Payload sent to set the temperature. `__##VALUE_COLOR_TEMP##__` is replaced by the value. |
| color_temp_unit | string | no | Unit used by the broker: `mired` (default, as Zigbee2MQTT does) or `kelvin`. |
| color_temp_min | int | no | Lowest value accepted by the lamp, in the broker's unit. Default 150 (mired) or 2000 (kelvin). |
| color_temp_max | int | no | Highest value accepted by the lamp, in the broker's unit. Default 500 (mired) or 6667 (kelvin). |
| path_color_mode | string | no | RGB light only. Path telling whether the lamp is in colour or white mode. Default `color_mode`. |

- If `color_temp_min` and `color_temp_max` are inverted, Calaos swaps them. This is handy because mired and kelvin run in opposite directions.
- The value sent to the broker is always kept within these bounds. A value of zero or less read from the broker is ignored.
- Calaos interfaces always show kelvins: the default range 150 to 500 mired is displayed as 2000 to 6667 K.
- On an RGB light, the mode is read from `path_color_mode`: `color_temp` means white mode, `hs` or `xy` mean colour mode.
- Asking for a temperature on a light that is off **turns it on first** (using `data_on`), then applies the temperature. An RGB light therefore needs `data_on` to be switched on this way.

### Example: Zigbee RGB ceiling light

Configuration of an `MqttOutputLightRGB` for a lamp named `plafonnier` in Zigbee2MQTT:

| Name | Value |
|---|---|
| topic_sub | `zigbee2mqtt/plafonnier` |
| topic_pub | `zigbee2mqtt/plafonnier/set` |
| path_state | `state` |
| path_brightness | `brightness` |
| path_x | `color/x` |
| path_y | `color/y` |
| data_on | `{"state":"ON"}` |
| data_off | `{"state":"OFF"}` |
| data | `{"color":{"x":__##VALUE_X##__,"y":__##VALUE_Y##__},"brightness":__##VALUE_BRIGHTNESS##__}` |
| path_color_temp | `color_temp` |
| path_color_mode | `color_mode` |
| data_color_temp | `{"color_temp":__##VALUE_COLOR_TEMP##__}` |
| color_temp_min | `153` |
| color_temp_max | `500` |

For a dimmer-only lamp, use `MqttOutputLightDimmer` with the same `path_color_temp`, `data_color_temp` and bounds: a dimmer is always in white mode.

## Setting the temperature

The command is the value `set_ct` followed by a temperature in kelvins, or by a preset:

| Value | Meaning |
|---|---|
| `set_ct 3000` | 3000 K |
| `set_ct warm` | warm white, 2700 K |
| `set_ct neutral` | neutral white, 4000 K |
| `set_ct cold` | cold white, 6500 K |

The temperature is clamped to the bounds of the light, and an off light is turned on. On a light without colour temperature, the command is refused.

### In rules

In an output action of a [rule]({{% relref "calaos_installer/rules" %}}), use `set_ct 3000` or `set_ct warm` as the action value, on a Dimmer or RGB light that has colour temperature.

### In a Lua script

```lua
calaos:setIOValue("living_room_ceiling", "set_ct 3000")
calaos:setIOValue("living_room_ceiling", "set_ct warm")
```

### With the MCP assistant

The `set_io_state` tool accepts `set_ct <kelvin>` or `set_ct warm|neutral|cold` on lights that have colour temperature. `get_io_state` returns the current temperature, its bounds and the mode (`color` or `temp`).

## In the interfaces

When a light announces its temperature range, the interfaces show a control for it. Nothing is shown for other lights.

- **Web interface and Calaos Home**: a dimmer gets a *Color temperature* row with a gradient slider and **Warm / Neutral / Cold** shortcuts. A shortcut outside the range of the lamp is replaced by its **Min** or **Max** limit. An RGB light gets a **Color / White** switch in its colour picker, and its tile shows the white tint with the temperature in kelvins when it is in white mode. The slider sends its value when released, and the interface shows the new value only once the light has confirmed it.
- **Remote UI screens**: a light tile shows its brightness and temperature, for example `70% · 3200 K`. The detail view, opened from the tile, has On/Off, a brightness slider (dimmer), the temperature slider and the Warm, Neutral and Cold presets. For an RGB light, a Color / White switch changes the mode. The firmware needs `calaos-server` 4.10.0 ([waveshare-86-panel]({{% relref "hardware/remote_ui/waveshare_86_panel" %}}) 1.3.0 or later).
