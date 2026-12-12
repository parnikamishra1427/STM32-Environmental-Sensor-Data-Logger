# STM32-Environmental-Sensor-Data-Logger
A bare-metal embedded system on an STM32 Nucleo that samples temperature, pressure, and humidity from a BME280 over I2C, timestamps the readings, logs them as CSV to a microSD card over SPI (FatFs), and streams them live over UART.
