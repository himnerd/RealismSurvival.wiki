---
title: Configuration
description: Reference for every NerdianRealism setting, including defaults, effects, and settings that currently do not affect behavior.
icon: mdi:cog
section: guides
order: 4
---

# Configuration

The default file is `plugins/NerdianRealism/config.yml`. Edit it while the server is running, then use `/survival reload` to reload it. The reload command rebuilds the HUD task so changes to `hud.update-ticks` take effect. Most other values are read from the configuration as the relevant mechanic runs.

Durations expressed in ticks use Minecraft's normal rate of 20 ticks per second. Values such as probabilities are decimals from 0 to 1: for example, `0.22` means 22%.

## HUD settings

### `hud.mode`

Selects how hydration is displayed.

- **Type:** String
- **Accepted values:** `actionbar` or `bossbar`
- **Default:** `actionbar`
- **Effect:** `actionbar` puts hydration, fatigue, temperature, and load in one action-bar message. `bossbar` displays hydration in a segmented boss bar and leaves fatigue, temperature, and load in the action bar. Any value other than `bossbar` behaves as action-bar mode.
- **Use it when:** Choose `bossbar` if you want hydration to remain visible in a persistent bar.
- **Avoid:** Values such as `bar` or `title`; they are not supported modes.

### `hud.update-ticks`

Controls how often the HUD refresh task runs.

- **Type:** Integer/long tick count
- **Accepted values:** Numeric values; the scheduled interval is clamped to at least 20 ticks.
- **Default:** `40` (about 2 seconds)
- **Effect:** A smaller interval refreshes the display more often; a larger interval updates it less often. The task starts at a short initial delay after startup or reload.
- **Use it when:** Increase it to reduce how frequently the HUD task runs, or decrease it for more frequent updates.
- **Avoid:** Setting it below 20 and expecting sub-second updates; the plugin enforces a 20-tick minimum.

## Hydration settings

### `hydration.movement-per-block`

- **Type:** Number
- **Default:** `0.004`
- **Intended effect:** Describes the ordinary movement drain per block.
- **Current behavior:** **Not read by the implementation.** Ordinary horizontal movement uses a hard-coded rate of 0.004 per block.
- **Avoid:** Changing this setting expecting movement drain to change.

### `hydration.sprint-per-block`

- **Type:** Number
- **Default:** `0.025`
- **Intended effect:** Describes the sprint drain per block.
- **Current behavior:** **Not read by the implementation.** Sprinting uses a hard-coded rate of 0.025 per horizontal block.
- **Avoid:** Changing this setting expecting sprint drain to change.

### `hydration.jump-cost`

- **Type:** Number
- **Default:** `0.15`
- **Intended effect:** Describes the ordinary jump hydration cost.
- **Current behavior:** **Not read by the implementation.** A detected jump costs a hard-coded 0.15 points unless the player is maximally burdened.
- **Avoid:** Changing this setting expecting jump cost to change.

### `hydration.damage-base-cost`

- **Type:** Number
- **Default:** `0.8`
- **Intended effect:** Describes the base hydration cost when a player takes damage.
- **Current behavior:** **Not read by the implementation.** Damage drain uses a hard-coded formula: `0.8 + final damage × 0.15`.
- **Avoid:** Changing this setting expecting damage drain to change.

### `hydration.damage-per-heart`

- **Type:** Number
- **Default:** `0.3`
- **Intended effect:** Describes additional hydration drain per heart of damage.
- **Current behavior:** **Not read by the implementation.** The implementation uses final damage multiplied by 0.15; it does not read this option.
- **Avoid:** Treating the configured 0.3 as the active damage multiplier.

### `hydration.passive-per-minute`

- **Type:** Number
- **Default:** `0.6`
- **Effect:** Sets passive hydration drain per Minecraft minute. The plugin applies one-sixth of this value on each 200-tick needs check, corresponding to approximately 10 seconds at normal tick speed.
- **Use it when:** Raise it to make hydration harder to maintain or lower it for a more forgiving pace.
- **Avoid:** Assuming this controls movement, damage, or jump drain; those are separate.

### `hydration.hot-biome-multiplier`

- **Type:** Number
- **Default:** `1.8`
- **Effect:** Multiplies hydration drain in the Nether and in Desert, Badlands, or Savanna biomes.
- **Use it when:** Increase it to make hot-region travel more demanding.
- **Avoid:** Expecting it to affect temperature directly; temperature has its own rules.

### `hydration.heatstroke-multiplier`

- **Type:** Number
- **Default:** `3.0`
- **Effect:** Additional multiplier applied to hydration drain while body temperature is above `temperature.heatstroke-threshold`. In a hot location the hot-biome and heatstroke multipliers both apply.
- **Use it when:** Increase it to make heatstroke accelerate dehydration more strongly.
- **Avoid:** Setting a negative multiplier; use a non-negative value.

### `hydration.raw-water-restore`

- **Type:** Number
- **Default:** `22.0`
- **Effect:** Hydration points restored by drinking untreated water directly or consuming an ordinary water bottle.
- **Use it when:** Adjust how rewarding raw water is compared with purified water.
- **Avoid:** Expecting this value to remove the risk of illness; that is controlled separately.

### `hydration.purified-water-restore`

- **Type:** Number
- **Default:** `100.0`
- **Intended effect:** Describes the restoration amount for Purified Water.
- **Current behavior:** **Not read by the implementation.** Consuming Purified Water sets hydration to 100%, so changing this value has no effect.
- **Avoid:** Changing this setting expecting to make purified water restore less than full hydration.

### `hydration.raw-water-illness-chance`

- **Type:** Number
- **Default:** `0.22`
- **Effect:** Chance that untreated water causes illness. When illness occurs, the plugin randomly applies Nausea or Hunger for 300 ticks (15 seconds).
- **Accepted range:** Use `0.0` through `1.0` for a probability from 0% through 100%.
- **Use it when:** Set to `0` to disable illness by chance, or raise it to make raw water riskier.
- **Avoid:** Values outside 0–1; they do not represent a useful probability.

### `hydration.critical-threshold`

- **Type:** Number
- **Default:** `10.0`
- **Effect:** At or below this hydration percentage, the player receives Nausea and takes damage on each needs check. Below 25% also causes Slowness independently of this setting.
- **Use it when:** Raise the threshold to make critical dehydration begin sooner, or lower it to delay the severe effect.
- **Avoid:** Confusing it with the fixed 25% Slowness threshold.

## Fatigue settings

### `fatigue.full-exhaustion-days`

- **Type:** Number
- **Default:** `2.5`
- **Effect:** Number of Minecraft world days of elapsed time required to build from no fatigue to full fatigue. Fatigue accumulation pauses while the player is sleeping or has an active cocoa stimulant deadline.
- **Use it when:** Increase it to slow fatigue buildup; decrease it to make rest more frequent.
- **Avoid:** Using zero or a negative value; choose a positive number of days.

### `fatigue.blindness-chance-per-check`

- **Type:** Number
- **Default:** `0.08`
- **Effect:** Chance per needs check of brief Blindness while fatigue is at least 75%.
- **Accepted range:** Use 0–1 for 0–100%.
- **Use it when:** Set to 0 to disable this random effect or raise it for a greater chance.
- **Avoid:** Values outside 0–1.

### `fatigue.campfire-rest-seconds`

- **Type:** Integer
- **Default:** `30`
- **Effect:** Required stationary sneaking time near a campfire for a short-rest attempt. Progress is counted in needs checks, each approximately 10 seconds apart; the configured seconds are divided by 10 and rounded down, with a minimum of one check.
- **Use it when:** Raise it to make campfire rests take longer.
- **Avoid:** Expecting precise second-by-second timing; progress is checked periodically.

### `fatigue.short-rest-recovery`

- **Type:** Number
- **Default:** `30.0`
- **Effect:** Fatigue points removed by a successful sleeping-bag or campfire short rest. Fatigue cannot fall below zero.
- **Use it when:** Adjust how much recovery a short rest provides.
- **Avoid:** Assuming it changes the separate full-bed rest, which clears fatigue entirely.

### `fatigue.short-rest-cooldown-seconds`

- **Type:** Integer/long seconds
- **Default:** `600` (10 minutes)
- **Effect:** Time that must pass before another short rest succeeds. The same cooldown applies to sleeping bags and campfire rests.
- **Use it when:** Raise it to limit short-rest frequency or lower it to allow more frequent rests.
- **Avoid:** Assuming the cooldown is measured in Minecraft world ticks; it uses server wall-clock time.

### `fatigue.stimulant-delay-seconds`

- **Type:** Integer/long seconds
- **Default:** `300` (5 minutes)
- **Effect:** How long Brewed Cocoa delays fatigue accumulation. Repeated cocoa extends the deadline from the later of now or the existing deadline.
- **Use it when:** Adjust how long cocoa keeps fatigue from increasing.
- **Avoid:** Expecting cocoa to remove existing fatigue; it delays future accumulation instead.

### `fatigue.stimulant-speed-seconds`

- **Type:** Integer/long seconds
- **Default:** `60` (1 minute)
- **Effect:** Duration of the Speed effect granted by Brewed Cocoa.
- **Use it when:** Adjust the length of cocoa's movement boost.
- **Avoid:** Confusing this duration with the fatigue delay; they are separate settings.

## Temperature settings

### `temperature.default`

- **Type:** Number, in °C
- **Default:** `37.0`
- **Effect:** Starting temperature for new player data and the baseline used to calculate environmental target temperature.
- **Use it when:** Choose a different normal body-temperature baseline for your server.
- **Avoid:** Values outside the plugin's 25–45°C stored-temperature range; current temperature is clamped to that range.

### `temperature.approach-per-check`

- **Type:** Number
- **Default:** `0.22`
- **Accepted range:** Clamped to 0–1.
- **Effect:** Fraction of the gap between current temperature and the environmental target that is closed on each needs check. A value of 0 prevents temperature from changing; 1 moves directly to the target.
- **Use it when:** Lower it for slower temperature changes or raise it for faster changes.
- **Avoid:** Values outside 0–1; they are clamped.

### `temperature.hypothermia-threshold`

- **Type:** Number, in °C
- **Default:** `32.0`
- **Effect:** Below this temperature, players accumulate freeze ticks, receive Slowness, and take damage on each needs check.
- **Use it when:** Raise it to make cold danger start at a warmer temperature, or lower it to make players more cold-resistant.
- **Avoid:** Confusing this with the 25°C storage clamp.

### `temperature.heatstroke-threshold`

- **Type:** Number, in °C
- **Default:** `40.0`
- **Effect:** Above this temperature, players receive Nausea and take damage on each needs check. Hydration drain is also multiplied by `hydration.heatstroke-multiplier`.
- **Use it when:** Lower it to make heatstroke start sooner, or raise it to make it less common.
- **Avoid:** Expecting the threshold to change hot-biome temperature bonuses.

## Encumbrance settings

### `encumbrance.sprint-limit`

- **Type:** Number
- **Default:** `180.0`
- **Effect:** Players whose calculated weight is strictly greater than this limit cannot sprint; an existing sprint is stopped as well.
- **Use it when:** Lower it to make heavy inventories restrict sprinting sooner.
- **Avoid:** Assuming equality is enough to block sprinting; the check is greater than the limit.

### `encumbrance.maximum-limit`

- **Type:** Number
- **Default:** `300.0`
- **Effect:** At or above this weight, players receive Slowness II and qualifying jumps use the maximum-burden hydration cost.
- **Use it when:** Lower it to make maximum encumbrance easier to reach.
- **Avoid:** Setting it below the sprint limit unless you deliberately want maximum-burden effects before the sprint restriction.

### `encumbrance.extra-jump-cost-at-maximum`

- **Type:** Number
- **Default:** `0.65`
- **Intended effect:** Describes extra hydration cost for jumping at maximum burden.
- **Current behavior:** **Not read by the implementation.** A maximum-burden jump costs a total of 0.8 hydration points, hard-coded in the jump handler; the configured 0.65 is not added to the ordinary cost.
- **Avoid:** Changing this setting expecting maximum-burden jump cost to change.

## Settings that are not currently applied

The following shipped options appear in `config.yml` but currently have no effect because the code does not read them: `hydration.movement-per-block`, `hydration.sprint-per-block`, `hydration.jump-cost`, `hydration.damage-base-cost`, `hydration.damage-per-heart`, `hydration.purified-water-restore`, and `encumbrance.extra-jump-cost-at-maximum`. Their active behavior is described above where relevant. Editing them does not change the corresponding mechanic.
