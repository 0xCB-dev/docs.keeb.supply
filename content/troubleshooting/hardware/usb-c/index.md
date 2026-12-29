---
title: "USB-C"
description: "Your USB-C port is not working?"
summary: "Your USB-C port is not working?"
date: 2020-10-13T15:21:01+02:00
lastmod: 2020-10-13T15:21:01+02:00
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

## Intro

Is your keyboard not working after you soldered everything? Most of the time, the USB port has too little / too much solder and shorts out.
This applies to most through-hole kits...

Here are some simple steps you can follow to rule out different errors:

### Use a data cable

This shouldn't be a problem with USB-C but you never know...

### Check for USB warnings

If you see a warning that the device is not recognized or draws too much power you may continue with the steps below. Otherwise, you should try to reflash the [firmware]({{< relref "basics/firmware/flashing" >}}).

### Look for USB devices

Check Device Manager on Windows:

![devicemanager](device_manager.jpg)

or `dmesg -w` on Unix-like distros when plugging in your board:

![dmesg](dmesg.png)

You can also use `lsusb` on Linux to check for USB devices specifically:

![lsusb](lsusb.png)

The ones above are good examples of what it should look like - if you don't see anything, or see error messages, and you have tried to reflash, then you should look into the solder joints.

### Bad soldering

Maybe just one solder joint is missing a tad bit of solder and your whole board won't work.
Please refer to our solder guide [here]({{< relref "basics/soldering/solder-advice" >}}).

### Still broken?

Please don't hesitate to contact us for help :)
