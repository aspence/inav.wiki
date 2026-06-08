## Went to maintenace 10.x to be on top of airspeed and other thigns
https://chatgpt.com/g/g-p-68f8224a52388191bba47c74bd47c84b/c/695e9563-56bc-8325-86a6-2ca505dd0b80

patched from chat... made branc... ajs--- does it build?

It just builds...

```
mkdir build && cd build 
cmake ..
make -j8 NEXUSX
```

BUILD on 6/7/2026!!!

File is:

aspence@circuits build % pwd
/Users/aspence/inav/build

-rw-r--r--   1 aspence  staff  -       1.2M Jun  7 21:01 inav_9.1.0_NEXUSX.hex


### Notes:

Updated for the `maintenance-10.x` source you uploaded. The patch applies cleanly against that tree.

[[Download the INAV 10 manual servo midpoint adjustment patch](sandbox:/mnt/data/inav_manual_servo_trim_adjustments_maintenance_10.patch)](sandbox:/mnt/data/inav_manual_servo_trim_adjustments_maintenance_10.patch)

From your repo root, on `ajs-servo-midpoint-adjustments`:

```bash
git apply --check /path/to/inav_manual_servo_trim_adjustments_maintenance_10.patch
git apply /path/to/inav_manual_servo_trim_adjustments_maintenance_10.patch

git diff --check
git diff --stat
git diff
```

Then build your target.

## What this patch adds

Three new adjustment functions:

```c
ADJUSTMENT_SERVO_MID_ROLL  = 61
ADJUSTMENT_SERVO_MID_PITCH = 62
ADJUSTMENT_SERVO_MID_YAW   = 63
```

Each uses a default step of **5 axis units**.

A trim-channel bump reaches:

```text
EdgeTX AUX channel
  → INAV adjustment machinery
  → adjustServoMidpointByAxis()
  → matching servo mixer outputs
  → live servo midpoint update
```

The helper:

* walks the active servo mixer
* finds rules sourced from stabilized roll, pitch, or yaw
* adjusts each physical target only once
* accounts for mixer rate and servo rate/direction
* clamps midpoint to `1300–1700 µs`
* reduces the corresponding PID I accumulator
* marks the configuration dirty

The adjusted midpoint is used immediately from RAM.

## Save behavior

The patch tracks whether the aircraft has been armed. After a manual midpoint adjustment:

```text
fly → trim → land → disarm → saveConfigAndNotify()
```

It saves once on the armed-to-disarmed transition, then clears the dirty flag.

One review question worth flagging to maintainers: most ordinary INAV adjustments are not automatically saved. This patch intentionally treats servo trim more like servo autotrim, because persistent aircraft trim is normally what the pilot expects. They may prefer explicit saving for consistency.

## Files changed

```text
src/main/fc/rc_adjustments.h
src/main/fc/rc_adjustments.c
src/main/flight/servos.h
src/main/flight/servos.c
docs/Inflight Adjustments.md
docs/development/msp/inav_enums.json
docs/development/msp/inav_enums_ref.md
```

I verified that the patch itself applies cleanly and passes `git diff --check`. I have not compiled it in your complete checkout, so the next build is the real compiler tribunal.

## Suggested commit

```bash
git add \
  src/main/fc/rc_adjustments.h \
  src/main/fc/rc_adjustments.c \
  src/main/flight/servos.h \
  src/main/flight/servos.c \
  "docs/Inflight Adjustments.md" \
  docs/development/msp/inav_enums.json \
  docs/development/msp/inav_enums_ref.md

git commit -m "adjustments: add fixed-wing servo midpoint trim"
```

## PR title

```text
adjustments: add fixed-wing servo midpoint trim
```

## Summary

Adds three in-flight adjustment functions for manually trimming fixed-wing servo midpoints:

* `SERVO_MID_ROLL`
* `SERVO_MID_PITCH`
* `SERVO_MID_YAW`

These allow transmitter trim switches or other three-position controls to adjust servo neutral positions through INAV's existing adjustment system.

## Motivation

Traditional transmitter trims alter the incoming RC command before stabilization. This means the trim is interpreted as a continuing pilot command and may interact poorly with Manual, Acro, Angle, servo autotrim, and other stabilized modes.

This change applies trim at INAV's servo midpoint layer instead. Manual and stabilized modes therefore share the same corrected physical neutral positions.

Using the existing adjustment system also avoids requiring:

* a custom transmitter Lua script
* a new MSP command
* transmitter-specific support

Any transmitter capable of driving an INAV adjustment channel can use the feature.

## Implementation

Three step adjustments are added:

* `ADJUSTMENT_SERVO_MID_ROLL = 61`
* `ADJUSTMENT_SERVO_MID_PITCH = 62`
* `ADJUSTMENT_SERVO_MID_YAW = 63`

The default step value is 5.

When an adjustment is applied, INAV walks the active servo mixer rules and updates each unique servo target associated with the selected stabilized axis.

The physical midpoint delta accounts for mixer and servo rate/direction:

```c
servoDelta = lrintf(delta * mixerRate * servoRate);
```

This supports configurations such as:

* reversed servos
* dual ailerons
* unusual mixer rates
* asymmetric servo direction settings

Each physical servo target is updated only once per adjustment event.

Servo midpoint values are constrained to the existing servo-autotrim center range of 1300–1700 µs.

After a successful midpoint change, the corresponding PID error accumulator is reduced using `pidReduceErrorAccumulators()`. This transfers the steady control bias from the integrator into the servo midpoint and avoids temporarily applying both corrections.

## Persistence

Midpoint changes take effect immediately in RAM.

After an adjustment, a dirty flag is set. The configuration is written once on the next armed-to-disarmed transition using `saveConfigAndNotify()`.

The intended pilot workflow is:

1. Trim the aircraft during flight.
2. Land.
3. Disarm.
4. Retain the new midpoint values after reboot.

No flash writes occur for individual trim-switch presses during flight.

The automatic save-on-disarm behavior is intentional because servo trim is normally expected to persist, although maintainer feedback on consistency with other in-flight adjustments is welcome.

## Intended transmitter setup

A transmitter trim switch can drive an AUX channel with three states:

* low: decrement midpoint
* center: neutral
* high: increment midpoint

Returning the channel to center resets INAV's existing step-adjustment latch. Each trim-switch click therefore generates one adjustment event.

A typical setup uses:

* one AUX channel for roll trim
* one AUX channel for pitch trim
* an optional third channel for yaw trim

## Documentation

The new adjustment IDs are added to:

* `docs/Inflight Adjustments.md`
* generated MSP enum JSON
* generated MSP enum reference documentation

## Testing plan

* Build representative F4, F7, and H7 targets.
* Verify roll, pitch, and yaw midpoint changes on the bench.
* Verify correct movement with reversed servos.
* Verify dual-aileron behavior and ensure each servo is updated once.
* Verify behavior in Manual, Acro, and Angle modes.
* Verify midpoint persistence after armed-to-disarmed transition.
* Verify no repeated flash writes while remaining disarmed.
* Flight-test roll and pitch trim using transmitter trim switches.

## before updating
That pitot patch landing in the release is genuinely awesome. Tiny 80-byte seed, now growing in the official firmware garden 🌱✈️

I made a patch against the source archive you just uploaded:

[[Download the manual servo trim adjustments patch](sandbox:/mnt/data/inav_manual_servo_trim_adjustments.patch)](sandbox:/mnt/data/inav_manual_servo_trim_adjustments.patch)

From the INAV repository root:

```bash
git switch -c ajs-manual-servo-trim-adjustments
git apply --check /path/to/inav_manual_servo_trim_adjustments.patch
git apply /path/to/inav_manual_servo_trim_adjustments.patch
git diff
```

Then build your target normally.

## What the patch adds

Three new step adjustments:

```c
ADJUSTMENT_SERVO_MID_ROLL  = 61
ADJUSTMENT_SERVO_MID_PITCH = 62
ADJUSTMENT_SERVO_MID_YAW   = 63
```

Each adjustment uses a nominal **5-unit axis step**.

The helper then converts that into the appropriate physical midpoint movement using both:

```c
currentServoMixer[i].rate
servoParams(target)->rate
```

That matters for dual ailerons, reversed servos, and asymmetric mixer rates. A positive roll trim moves each affected servo in the direction corresponding to positive roll, rather than blindly adding `+5 µs` to every output.

The core conversion is:

```c
servoDelta = lrintf(delta * mixerRate * servoRate);
```

So with ordinary 100% mixer and servo rates, each click is 5 µs. A reversed surface gets the opposite midpoint movement automatically.

## What happens to the I-term

After a successful adjustment:

```c
pidReduceErrorAccumulators(delta, axis);
```

That mirrors the continuous-autotrim approach. Instead of completely wiping all integrators on every tiny trim click, it transfers the equivalent axis bias out of the I-term and into the physical servo midpoint.

That should make the trim transition gentle in stabilized modes.

## Saving behavior

The patch:

1. Applies midpoint changes immediately in RAM.
2. Marks the manual trim as dirty.
3. Watches for the armed-to-disarmed transition.
4. Calls `saveConfigAndNotify()` once after disarm.
5. Clears the dirty flag.

So the workflow is:

```text
trim in flight → land → disarm → new midpoints saved
```

It specifically uses a disarm edge, rather than merely checking whether the FC is disarmed. That avoids repeatedly writing flash if a trim channel is accidentally held high while sitting on the bench.

## Important first-test checks

Before flying, verify the behavior with props removed:

1. Configure adjustment 61 or 62 through CLI.
2. Center the adjustment channel.
3. Pulse it high once.
4. Confirm the appropriate midpoint moves by roughly 5 µs.
5. Pulse low once and confirm it returns.
6. Test dual ailerons carefully. Their midpoint values may move in opposite numeric directions, which can be correct depending on mixer and servo reversal.
7. Arm, apply one adjustment, disarm, reconnect, and confirm the midpoint persisted.

Also test a target with unusual mixer rules. The helper deliberately updates each physical target only once per click.

## One ecosystem wrinkle

The firmware now knows adjustment IDs 61–63, but INAV Configurator may not yet display friendly names for them. You can still configure them numerically through CLI while testing.

A complete feature may eventually need a small companion Configurator change adding:

```text
61 Servo midpoint roll
62 Servo midpoint pitch
63 Servo midpoint yaw
```

That can be a separate PR if the maintainers prefer keeping firmware and Configurator changes isolated.

## Suggested commit

```bash
git add src/main/fc/rc_adjustments.h \
        src/main/fc/rc_adjustments.c \
        src/main/flight/servos.h \
        src/main/flight/servos.c

git commit -m "adjustments: add fixed-wing servo midpoint trim"
```

## Draft PR

**Title:**

```text
adjustments: add fixed-wing servo midpoint trim
```

## Summary

Adds three fixed-wing in-flight adjustment functions for manually trimming servo midpoints:

* `SERVO_MID_ROLL`
* `SERVO_MID_PITCH`
* `SERVO_MID_YAW`

These allow transmitter trim switches or other three-position controls to adjust the corresponding fixed-wing control-surface neutral positions through INAV's existing adjustment system.

## Motivation

Traditional transmitter trims alter the incoming RC command before stabilization. That can create undesirable interactions with Angle, Acro, servo autotrim, and other stabilized modes.

This change instead adjusts INAV's servo midpoint configuration directly, allowing Manual and stabilized flight modes to share the same mechanically trimmed neutral position.

It also avoids requiring a custom transmitter Lua script or a new MSP command. Any transmitter capable of driving an INAV adjustment channel can use the feature.

## Implementation

Three new step adjustment functions are added:

* `ADJUSTMENT_SERVO_MID_ROLL = 61`
* `ADJUSTMENT_SERVO_MID_PITCH = 62`
* `ADJUSTMENT_SERVO_MID_YAW = 63`

The default adjustment step is 5.

For each adjustment, INAV walks the active servo mixer rules and updates every unique servo target using the selected stabilized axis as its source.

The midpoint delta accounts for both mixer direction/rate and servo direction/rate:

```c
servoDelta = lrintf(delta * mixerRate * servoRate);
```

This supports reversed servos, dual ailerons, elevons, and other fixed-wing mixer arrangements without applying the same raw PWM direction to every servo.

Servo midpoints are constrained to the existing servo autotrim midpoint range of 1300–1700 µs.

After an adjustment, the equivalent axis bias is removed from the PID error accumulator using `pidReduceErrorAccumulators()`, following the same general transfer approach used by continuous servo autotrim.

## Persistence

Midpoint changes take effect immediately in RAM.

When a midpoint adjustment is made, a dirty flag is set. The updated configuration is saved once on the next armed-to-disarmed transition using `saveConfigAndNotify()`.

This avoids flash writes during flight and provides the expected fixed-wing workflow:

1. Trim the aircraft in flight.
2. Land.
3. Disarm.
4. Retain the new servo midpoints after reboot.

## Intended transmitter setup

A transmitter trim switch can drive an AUX channel with three states:

* low: decrement midpoint
* center: neutral
* high: increment midpoint

Returning to center resets the existing INAV step-adjustment latch, allowing each trim-switch press to produce one adjustment step.

Roll and pitch adjustments normally require two AUX channels. Yaw is optional.

## Testing planned

* Compile on NEXUSX and representative F4/F7/H7 targets.
* Verify roll, pitch, and yaw midpoint changes on the bench.
* Verify correct direction with reversed and dual-servo mixer rules.
* Verify adjustment behavior in Manual, Acro, and Angle modes.
* Verify persistence after armed-to-disarmed transition.
* Verify no repeated flash writes while remaining disarmed.
* Flight-test roll and pitch trimming on a fixed-wing model.

## Configurator

The firmware adjustment IDs can initially be configured numerically through CLI. A companion INAV Configurator update may be required to expose friendly names for adjustment functions 61–63 in the adjustment UI.

One thing I would explicitly ask the maintainers during review is whether they prefer automatic save-on-disarm or consistency with ordinary adjustments, which normally require an explicit config save. The patch currently implements the behavior you and I liked: trim, land, disarm, done.