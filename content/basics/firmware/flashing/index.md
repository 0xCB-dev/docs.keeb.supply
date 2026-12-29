---
title: "Flashing Controllers"
description: "How to flash different types of controllers."
summary: "How to flash different types of controllers."
date: 2020-10-13T15:21:01+02:00
lastmod: 2020-10-13T15:21:01+02:00
draft: false
weight: 410
toc: true

params:
  seo:
    title: ""
    description: ""
    canonical: ""
    robots: ""
---

## RP2040

The RP2040 has a uf2 bootloader in ROM (etched into the die), meaning it can't be bricked or overwritten, which is great news.

### Enter bootloader mode

To get RP2040 boards into bootloader mode you have to disable the flash on startup. You can accomplish this on [Helios](https://keeb.supply/products/0xcb-helios) by using the reset button / reset pin and pushing it / pulling it to GND for over 500ms (while it's plugged into a PC of course).

The method varies for other boards, but on the [Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/), for example, you can hold the BOOTSEL button while plugging it in and it should also enter the bootloader.

The controller should reboot and enter bootloader mode automatically - you will see a flash drive pop up on your PC called **RPI-RP2**

### Copy firmware

You can take your `keyboardfirmware.uf2` file and copy it to the mounted drive. It will unmount and reboot itself. If the firmware flashing process succeeded, you will have a working keyboard. If not, please repeat the procedure. Since the bootloader is etched into ROM, it can't be bricked. You are very unlikely to break something.

## WCH

WCH chips are low-cost integrated circuits (ICs) that use [FAK firmware](https://github.com/semickolon/fak-config). Getting your firmware onto your board consists of two different steps. You will fork the fak-config repository and use GitHub Actions to create your firmware, and after that use WCHISP to flash said firmware onto your controller.

### Setting up WCHISP

WCHISP is a flashing utility designed for WCH chips. It's a command-line tool that detects chips in bootloader mode, resets them and flashes them with your specified firmware. Download the latest WCHISP release from [here](https://github.com/ch32-rs/wchisp). You can also find great instructions on what the tool does and how it works over there.

### Setting up the repo

Next, you will need to fork the [FAK repository](https://github.com/semickolon/fak-config) and enable workflows under the actions tab in order to compile and download your .ihx firmware file. If you make changes to the repository, the workflow will automatically compile your firmware. Otherwise, you will have to manually run the workflow from the actions tab. This will generate a ZIP file that you can download once it is complete.

### Flashing Firmware

1. Extract the archive and move the firmware `.ihx` file into the same folder as WCHISP.
2. Enter the bootloader mode. Most WCH boards have a _boot_ and a _reset_ button. Hold the _boot_ button while plugging in the board, then run `wchisp info` to see your chip information.
3. Run `wchisp flash ./firmware.ihx` (adjust for your firmware file name). Once complete, unplug and replug the board.

## AVR (Atmega)

### Using QMK Toolbox

![QMK Toolbox](toolbox.png)
Download and install [QMK Toolbox](https://github.com/qmk/qmk_toolbox).
When you open it, you can select your keyboardfirmware.hex in the local file dialog (1).
Then select the MCU (2).

Now this part differs per keyboard (different bootloaders, different bootmagic configs), but in general you can hold escape while plugging the board in or press reset while the board is plugged in to enter DFU mode.

You will see a yellow message in the toolbox console stating that a DFU device connected (pink frame).

Now you can press Flash (3) and wait for "Validating... Success"

Your keyboard was flashed successfully and you are good to go.

Consult your keyboard's manual for other methods.

### Using make

Run this command in the QMK code directory and edit it to reflect your keyboard and keymap:
`make 0xcb/1337:default:flash`

## ARM

Please refer to the [RP2040]({{< relref "#rp2040" >}}) guide for uf2 (bootloader not in ROM) and to the [AVR]({{< relref "#avr-atmega" >}}) guide for dfu-util (you don't have to select the MCU for ARM).
