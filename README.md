# Differential Pan-Tilt Platform

A compact pan-tilt mechanism that achieves **2 degrees of freedom** (pan + tilt) using only **two stepper motors**.

Instead of traditional independent servo/pan-tilt setups, this design uses **differential drive**: the direction is controlled by the **speed difference** and **direction difference** between the two motors.

Inspired by the excellent original design by [darmaal](https://www.thingiverse.com/thing:5438369).

## Features

- True 2-DOF motion using only **2 motors**
- No gears or belts on the output axes (low backlash potential)
- Compact form factor
- Suitable for lightweight cameras, LiDARs, laser modules, antennas, etc.
- Open hardware + open firmware

## Safety Warning

**Mechanical hazard.**  
Moving parts can cause **pinch injuries** or **entrapment**.  
**Do not** put fingers or loose clothing near the mechanism while powered.

If you are new to building motorized mechanisms, proceed with **extra caution** and always keep hands clear during testing.

## Directories

* `3DModel`: STL or STEP files ready for 3D printing.
* `Circuit`: Electronics design in [KiCad](https://kicad-pcb.org/) projects.
* `Code`: Control code.
* `Doc`: Detailed documents.

## License

Distributed under the MIT License. See [LICENSE](./LICENSE) for more information.

