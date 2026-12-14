# Renesas RA projects | PR TechTalk

[PR TechTalk](https://prtechtalk.com) · [YouTube](https://www.youtube.com/@PRTechTalk) · [GitHub profile](https://github.com/PRTechTalk)

These two examples show how to read a sensor over I²C and drive a colour display over SPI. Each folder contains application source files to use with a Renesas Flexible Software Package (FSP) project.

## EK-RA2E1 · MCP9808 temperature sensor

[Watch the I²C tutorial on YouTube](https://youtu.be/D2lL7sIPB3U) · [Open the source files](./MCP9808/)

Connect the MCP9808 through the Grove connector. Start with [hal_entry.c](./MCP9808/hal_entry.c) to see how the application prints readings through SEGGER RTT. Follow the I²C transactions in [MCP9808.c](./MCP9808/MCP9808.c).

## RA2L1 · SSD1331 RGB OLED

[Watch the SPI display tutorial on YouTube](https://youtu.be/6IaG-pINMzI) · [Open the source files](./SPI%20OLED%20RA2L1/)

Start with [hal_entry.c](./SPI%20OLED%20RA2L1/hal_entry.c) and follow the initialization sequence in [SSD1331.c](./SPI%20OLED%20RA2L1/SSD1331.c). The example image data is in [img.h](./SPI%20OLED%20RA2L1/img.h).

## Using the examples

1. Create a project for your board in e² studio. If you’re new to the boards, see [RA2E1 setup](https://youtu.be/9UahkNNl14U) or [RA2L1 setup](https://youtu.be/7sZjo5vyLFI).
2. In FSP, configure the SCI I²C instance `g_i2c0` for the sensor or the SCI SPI instance `g_spi0` for the display. Match the pins and callbacks to the selected example.
3. Generate the FSP files. Use the example’s `hal_entry.c` in place of the generated entry point and include the supporting files from the same folder.
4. Build and debug on the board. Check the RTT output for the sensor or the OLED for the display example.

## License

MIT License © 2024 PRTechTalk
