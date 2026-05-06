# ESP32-S3_TOUCHSCREEN

A TFT_ESPI dialpad example implementation for the ILI9341 touchscreen display running on an ESP32-S3 microcontroller, with Wokwi simulation support and PlatformIO configuration.

## Overview

This project demonstrates how to create an interactive touchscreen dialpad UI using the TFT_ESPI library. It's designed for the ESP32-S3 microcontroller paired with an ILI9341 TFT display, and includes simulation capabilities for testing without physical hardware.

## Features

- **ESP32-S3 Support**: Optimized for the ESP32-S3 microcontroller
- **ILI9341 Display Control**: Uses the TFT_ESPI library for efficient display management
- **Dialpad UI**: Interactive touchscreen dialpad example implementation
- **Wokwi Simulation**: Browser-based simulation for rapid prototyping and testing
- **PlatformIO Integration**: Pre-configured for streamlined development workflow

## Getting Started

### Prerequisites

- [PlatformIO](https://platformio.org/) installed
- ESP32-S3 development board with ILI9341 touchscreen
- USB cable for programming and power

### Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/carthach/ESP32-S3_TOUCHSCREEN.git
   cd ESP32-S3_TOUCHSCREEN
   ```

2. Open the project in PlatformIO

3. Configure your board settings in `platformio.ini` if needed

4. Build and upload to your ESP32-S3 board

### Wokwi Simulation

To test the project using Wokwi simulation:

1. Open the project in PlatformIO
2. Use the Wokwi simulation environment to test the dialpad without physical hardware
3. This is useful for rapid development and debugging

## Hardware Requirements

- ESP32-S3 Development Board
- ILI9341 TFT Display with touch support
- Appropriate connection pins configured for your setup

## Usage

Once uploaded to your ESP32-S3:

1. The dialpad UI will initialize on the ILI9341 display
2. Touch the dialpad buttons to interact with the interface
3. The touchscreen input is processed by the TFT_ESPI library

## Project Structure

```
ESP32-S3_TOUCHSCREEN/
├── platformio.ini          # PlatformIO configuration
├── src/                    # Source code
└── README.md              # This file
```

## License

This project is provided as-is for learning and development purposes.

## Contributing

Feel free to submit issues and enhancement requests!

## References

- [TFT_ESPI Library](https://github.com/Bodmer/TFT_eSPI)
- [ESP32-S3 Documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/)
- [Wokwi Simulator](https://wokwi.com/)
- [PlatformIO](https://platformio.org/)
