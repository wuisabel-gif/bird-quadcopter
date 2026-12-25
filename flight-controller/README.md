# Flight controller

The bird uses a ready-made board (GEPRC Taker F405 AIO) running [Betaflight](https://betaflight.com), so there is no custom code. Do all of this with the **propellers off**.

## Wiring

![Wiring diagram: battery, capacitor and four motors to the flight controller, seen from above with the tail toward you](wiring.png)

The pad positions depend on your board. Check them against its own diagram.

| From | To |
|---|---|
| Battery lead red | Board plus pad |
| Battery lead black | Board minus pad |
| 35 V low-ESR capacitor | Across the same two pads, striped side to minus |
| Motor 1, rear right | Board motor 1 pads |
| Motor 2, front right | Board motor 2 pads |
| Motor 3, rear left | Board motor 3 pads |
| Motor 4, front left | Board motor 4 pads |

Each motor's three wires can go in any order. Set the direction in Betaflight.

Seen from above with the tail toward you, motors 1 and 4 turn clockwise, and 2 and 3 turn counterclockwise.

## Betaflight settings

| Setting | Value | Why |
|---|---|---|
| Arming | AUX1 | ExpressLRS expects the arm switch there |
| Angle mode | On over its whole range | Meant to level the bird when you let go of the sticks |
| Failsafe | Drop | Meant to stop the motors if the signal is lost |
| `motor_output_limit` | 50, in every PID profile | Full power would draw far more than the battery is rated for |

In the command line, for each PID profile:

```
set motor_output_limit = 50
save
```

Read it back with `get motor_output_limit`, and check it again after any reset or update.

Then follow steps 12 to 14 of the [build steps](../docs/build-steps.md), which include testing that the motors stop when the signal is lost.
