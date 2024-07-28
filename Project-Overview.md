## Overview
Develop an application to connect and control the STM32F429 disco board from the Raspberry Pi 3B+ board using a custom SPI driver for communication with the STM32F429 disco board.

### Motivation
Main motivation is to test the board specific components like GPIO pins, led, buttons & sensor etc. Focusing on the test tool development for industrial hardware's. Here we have used STM32f429 Disco board as a DUT (Device Under Test).

## Block Diagram
![block-diagram](https://github.com/cu-ecen-aeld/final-project-pravinraghul/blob/master/docs/block-diagram.png)

## Target Build System
Buildroot will be used as the target build system for simplicity.

## Hardware Platform
I've planned to use target hardware as.,
- [Raspberry Pi 3 Model B+](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/)

## Open Source Projects Used
I've planned to use,
- MicroPython: This is used to develop software for STM32 discovery board.

## Previously Discussed Content
- Buildroot
- Socket application

## New Content
- SPI Driver development

## Shared Material
- Wifi Configuration for the Raspberry PI 3B+ Board: [Wifi Configuration](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Wifi-Configuration)

## Source Code Organization
[Project Link Page](https://github.com/cu-ecen-aeld/final-project-pravinraghul)

## Schedule Page
[Project Schedule Page](https://github.com/users/pravinraghul/projects/4/views/1)