# VL53L8A1 Blind Assistance System

## Current Working Milestone

- VL53L8A1 ToF sensor integrated with STM32F401RE
- Distance measurement working
- 4x4 zone ranging enabled

### LED Logic

- Distance between 1000 mm and 300 mm → LED Blinks
- Distance below 300 mm → LED Solid ON
- Distance above 1000 mm → LED OFF

### Issues Resolved

- VL53L8A1 initialization issue resolved
- 4x4 zone obstacle detection bug fixed
- Minimum distance across all zones used for obstacle detection

### Next Steps

- Passive buzzer integration using PWM
- Distance-based beep frequency
- Blind stick prototype implementation

---

To ensure the program operates correctly, execute the following steps:

 - WARNING: before opening the project with any toolchain be sure your folder
   installation path is not too in-depth since the toolchain may report errors
   after building.
 - Open STM32CubeIDE.
   Alternatively you can use the Keil uVision toolchain or the IAR toolchain.
 - Rebuild all files and load your image into target memory.
 - Run the example.
 - Alternatively, you can download the pre-built binaries in "Binary" 
   folder included in the distributed package.

### <b>License</b>

Copyright (c) 2022 STMicroelectronics.
All rights reserved.

This software is licensed under terms that can be found in the LICENSE file
in the root directory of this software component.
If no LICENSE file comes with this software, it is provided AS-IS.

</div>
:::

:::
:::
