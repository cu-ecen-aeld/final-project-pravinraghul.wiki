## Overview
Develop an application to connect and control the development kit from the Raspberry Pi 3B+ board using a custom GPIO Bit banding method for communication with the development kit.

### Motivation
Main motivation is to study and develop a custom simple serial communication driver to transfer data between devices. This project involves activities like device driver development, User space python application development and integration.

However the application is simple, which is to test the board specific components like GPIO pins, led, buttons & sensor etc. Focusing on the test tool development for industrial hardware's. Here we have used (STM32/ESP32) development kit as a DUT (Device Under Test).

## Block Diagram
![block-diagram](https://github.com/cu-ecen-aeld/final-project-pravinraghul/blob/master/docs/block-diagram.png)

## GPIO-BIT Protocol design
[docs.md](https://github.com/pravinraghul/ECEN-5713-Project/blob/master/gpiobit-driver/docs.md)

## Target Build System
Buildroot will be used as the target build system for simplicity.

## Hardware Platform
I've planned to use target hardware as.,
- [Raspberry Pi 3 Model B+](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/)

## Open Source Projects Used
I've planned to use,
- MicroPython: This is used to develop test software for (STM32/ESP32) development board as DUT.

## Previously Discussed Content
- Buildroot
- Socket application

## New Content
- Custom GPIO Driver 
- Python application deployment
- Micropython

## Shared Material
- Python application for Raspberry PI 3B+ Board: https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Adding-python-packages-to-Buildroot

## Source Code Organization
- [Buildroot Project](https://github.com/cu-ecen-aeld/final-project-pravinraghul)
- [GPIO-Bit Device Drivers](https://github.com/pravinraghul/ECEN-5713-Project/tree/master/gpiobit-driver)
- [Python Application](https://github.com/pravinraghul/ECEN-5713-Project/blob/master/rpi/app.py)

## Schedule Page
[Project Schedule Page](https://github.com/users/pravinraghul/projects/4/views/1)