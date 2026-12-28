# Meerkat Monochrome

Meerkat Monochrome is a black-and-white digital camera that I am building as a hobby. This repository contains the full design: the mainboard PCB, the firmware, and supporting tools.

![Mainboard prototype](images/pcb.jpg "Mainboard prototype")

## Hardware

The camera is built around four main parts:

- **MT9M001C12STM**: monochrome image sensor
- **RP2354A**: microcontroller that runs the camera
- **APS6404L-3SQR**: QSPI PSRAM for the frame buffer
- **FM25L16B**: F-RAM for permanent data, such as the frame count

The sensor supports clock speeds up to 48 MHz, but this design runs the pixel clock at 6.5 MHz because the PSRAM cannot accept data any faster. The lower speed also keeps the mainboard simple, as it does not need a high-speed layout.

The mainboard uses tiny 0402 components. You can assemble it by hand with a reflow oven, but you will need a steady hand.

## Firmware

The firmware is written entirely in Rust and is under active development.

There was no Rust library for the image sensor when I started, so I made a tool that generates one from a JSON description of the sensor. See the `mt9m001` project for details.

## Example Photos

This photo was taken while testing the prototype mainboard:

![Example photo](images/315.png "Example photo")

If you look closely, you can see fixed pattern noise. It is easier to see when the sensor is evenly lit:

![Fixed pattern noise under even light](images/381.png "Fixed pattern noise under even light")
