# Bird quadcopter

A 3D-printed quadcopter shaped like a scarlet macaw, about 39 cm across the wings. Four 3-inch propellers sit inside guard rings in the wings. It flies with a normal ExpressLRS drone remote.

![Animation of the bird quadcopter flying](docs/bird-quadcopter-flying.gif)

![The bird quadcopter from four sides](docs/bird-quadcopter.png)

*These are 3D animation and pictures from the CAD, not photos.*

## Status

**Designed, not built or flown yet.** Weight, balance, lift and arm strength were only worked out on a computer.

| | |
|---|---|
| Weight | About 236 g with the battery, plus wires, solder, strap and glue |
| Lift at the 50% power limit | About 2.5 times its weight, from published motor tests. A simpler simulation gives much less, so hover carefully first |
| Prints | About 40 g of PETG and 101 g of PLA, on a 256 mm bed |

The motors' hole pattern wasn't published, so measure your motors before you print the frame.

## What's here

| Folder | Contents |
|---|---|
| [`cad/`](cad) | Design source, a STEP file, STLs and print plates |
| [`flight-controller/`](flight-controller) | Wiring and Betaflight setup |
| [`docs/build-steps.md`](docs/build-steps.md) | How to print, assemble and fly it |
| [`parts.csv`](parts.csv) | Everything to buy |
