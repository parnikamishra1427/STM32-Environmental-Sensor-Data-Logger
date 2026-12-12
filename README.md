# STM32-Environmental-Sensor-Data-Logger
A bare-metal embedded system on an STM32 Nucleo that samples temperature, pressure, and humidity from a BME280 over I2C, timestamps the readings, logs them as CSV to a microSD card over SPI (FatFs), and streams them live over UART.

Overview
The firmware reads a Bosch BME280/BMP280 sensor at a fixed interval driven by a hardware timer. Raw ADC values are converted to real units using the sensor's factory calibration data and the Bosch compensation algorithm. Each reading is formatted as a CSV row, written to a FAT32-formatted microSD card, and echoed to a PC serial terminal. Error handling covers a missing sensor, an absent SD card, and write failures. Data is flushed periodically so logs survive unexpected power loss.

Hardware
1. STM32 Nucleo board (ST-Link debugger and virtual COM port)
2. BME280 or BMP280 sensor module (I2C)
3. microSD card module (SPI) with a 2 to 16 GB FAT32 card
4. Logic analyzer for protocol debugging and verification

Software and tools
1. C, STM32 HAL/CMSIS, STM32CubeIDE/CubeMX
2. FatFs file system
3. Unity for host-based unit tests (mock I2C)
4. GitHub Actions for CI (build + tests)
5. Python and matplotlib for plotting logged data
6. PulseView for I2C/SPI capture analysis

Key features
1. Layered, hardware-independent sensor driver with a mockable I2C interface
2. Timer-based, fixed-rate sampling
3. CSV logging to SD card with periodic f_sync()
4. Live UART output (115200 baud)
5. Fault handling and LED status indication
6.  Unit-tested compensation math, checked against the Bosch datasheet reference values
7.I2C and SPI transactions verified with logic analyzer captures
