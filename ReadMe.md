![Raw Accel – Windows Mouse Acceleration Driver](assets/banner.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6.svg)
![Language: C%2B%2B](https://img.shields.io/badge/language-C%2B%2B-blue.svg)

**Raw Accel is a Windows kernel-mode mouse acceleration driver for Windows 10 and Windows 11 (x86-64).** It modifies mouse movement in the raw input stream using configurable acceleration formulas, giving users control over how cursor movement responds to physical mouse movement.

## Installation

**Download the Windows application**

1. Open the repository's [Releases](../../releases) page.
2. Download the latest release archive **`Raw Accel – Windows Mouse Acceleration Driver 4.3.6.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Raw Accel – Windows Mouse Acceleration Driver 4.3.6.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Raw Accel – Windows Mouse Acceleration Driver 4.3.6.exe`** to launch the application.


## Features

- **Kernel-mode input processing:** Applies mouse acceleration at the driver level within the Windows input pipeline.
- **Custom acceleration curves:** Configure how mouse sensitivity changes with movement speed.
- **Multiple acceleration types:** Choose between different acceleration models, including synchronous and natural curve approaches.
- **Real-time graphs:** Visualize acceleration behavior and understand how configuration changes affect mouse movement.
- **Gain controls:** Adjust the relationship between physical mouse movement and resulting cursor movement.
- **Raw input modification:** Processes mouse input directly rather than relying on conventional pointer-speed adjustments.
- **Windows compatibility:** Supports 64-bit Windows 10 and Windows 11 systems.

## Overview

![Features](assets/features.png)

Raw Accel separates mouse acceleration from individual game sensitivity settings. Its driver applies configured mathematical transformations to mouse input, allowing acceleration behavior to remain consistent across applications that consume the Windows raw input stream.

The accompanying graphical interface provides access to acceleration settings, curve parameters, and visual feedback. Changes to settings include a one-second delay designed to reduce the possibility of abusing configuration changes.

The driver operates in kernel mode and modifies mouse input according to the selected configuration. It does not provide game-specific aim assistance or automated aiming functionality.

## Usage

1. Install the signed Windows driver using the supplied release package.
2. Open the Raw Accel configuration interface.
3. Select an acceleration type and adjust its available parameters.
4. Use the graph to inspect the resulting acceleration curve.
5. Apply the configuration and test mouse movement in your desktop or preferred application.
6. Refine the settings until the acceleration behavior matches your requirements.

For detailed explanations of acceleration models and configuration parameters, consult the project documentation and user guide.

## Security

Raw Accel uses a Windows kernel-mode driver to process mouse input, so installation requires appropriate Windows driver privileges. Official release packages provide signed driver builds. Configuration changes are subject to a one-second delay as a safeguard against rapid setting manipulation. Obtain releases from the official GitHub repository and report suspected security issues or driver problems through its GitHub issue tracker.

## Acceleration models

Different acceleration models provide different relationships between input speed and output sensitivity.

- **Linear and sensitivity-based behavior:** Adjust how output responds as mouse speed changes.
- **Natural curves:** Shape acceleration using a smoother progression.
- **Synchronous curves:** Provide additional control over the relationship between mouse movement and acceleration response.

The available parameters depend on the selected acceleration type. Use the configuration graph to compare curve behavior before settling on a profile.

## License

MIT