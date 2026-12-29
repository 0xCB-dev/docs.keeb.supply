---
title: "Quick Start Guide"
description: ""
summary: ""
date: 2020-10-06T08:48:45+00:00
lastmod: 2020-10-06T08:48:45+00:00
draft: false
weight: 10
toc: true

params:
  seo:
    title: ""
    description: ""
    canonical: ""
    robots: ""
---

## General information

Miao is a [XIAO](https://www.seeedstudio.com/xiao-series-page) compatible microcontroller developed by [kilipan](https://github.com/kilipan/miao). It uses a [ch552t](https://www.wch-ic.com/products/CH552.html) chip, which is very handy and cost efficient, including:

- Built-in 16KB Code Flash, 1KB XRAM and internal 256B iRAM
- Built-in USB controller and USB transceiver
- 2 full-duplex UARTs
- SPI
- 8-bit ADC
- Built-in 24MHz clock

For the ch552t you write firmware using [FAK](https://github.com/semickolon/fak) by semickolon.
FAK uses Nickel to write configurations, which makes things way simpler and less error-prone compared to QMK.

## XIAO compatibility {#xiao-compatability}

Miao is pin-compatible with the XIAO, and there are even additional pins at the top. Underneath you can find 2 pads to reset - just like the XIAO.

## Flashing

For flashing you use wchisp and to build the firmware (and also flash) you can follow the getting started [guide for FAK](https://github.com/semickolon/fak?tab=readme-ov-file#getting-started).

If you have trouble flashing the firmware as a regular user on Linux, you might need an additional `udev` rule to get access to the bootloader:

1. Create a file named `50-wchisp.rules` in the folder `/etc/udev/rules.d/`.
2. Write the following content in that file:

```
# file: /etc/udev/rules.d/50-wchisp.rules
# WCH ISP bootloader
SUBSYSTEMS=="usb", ATTRS{idVendor}=="4348", ATTRS{idProduct}=="55e0", GROUP="uucp", MODE="0666"
```

3. Add yourself to the group `uucp`.
4. Log out as a user and log back in. This is necessary to enable the group and reload the `udev` rules.

## ESD protection

To avoid accidentally shocking your Miao while plugging it in, there's an onboard ESD protection circuit to ensure longevity!

## Split capability

FAK handles the halves independently which makes configuring them [very easy](https://github.com/semickolon/fak?tab=readme-ov-file#split-support).

## Jumpers

There are two solder jumpers onboard.
They configure the bus output and the LED function - please consult the pinout for help.

### Bus

You can choose between UART and SPI mode for the bottom right pin.

### LED

You can choose between a power LED and a user LED.
The user LED is addressed by pin 3.3.

## Pinout

![Pinout](miao-export.png)
