---
title: "ASSEMBLY"
description: ""
summary: ""
date: 2020-10-06T08:48:45+00:00
lastmod: 2020-10-06T08:48:45+00:00
draft: false
weight: 40
toc: true

params:
  seo:
    title: ""
    description: ""
    canonical: ""
    robots: ""
---

## SOLDERING

Here is an overview of where and on which side each component needs to be soldered.<br />
![overview](overview.png)

### GENERAL

#### HOTSWAP SOCKETS

Apply some solder on one of the pads first.
![hotswap_01](hotswap_01.jpg)

<br />Then place the switch socket in the silkscreen markings. The orientation matters here too, especially if you plan on using the case.
![socket_dark](socket_dark.svg)
![hotswap_02](hotswap_02.jpg)

<br />Then reheat the solder. Apply some pressure with a pair of tweezers to make sure the socket is fully seated.
![hotswap_03](hotswap_03.jpg)

Now you can add solder to the second pad.

#### RESET BUTTON

Insert the button into the top of the PCB.
![reset_01](reset_01.jpg)

<br />We placed the footprint a bit more towards the edge than it's meant to be, to integrate it better into the case. Therefore the tiny stabilizer on the bottom of the switch doesn't touch the PCB anymore. Make sure it aligns with the PCB vertically, so it's oriented correctly.
![reset_02](reset_02.jpg)

<br />Then solder the four pins on the bottom to the PCB.
![reset_03](reset_03.jpg)

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Please clip off the legs of the button as short as possible. The case is designed to be as low profile as we can get so the tolerances are pretty tight.
{{< /callout >}}

#### MICROCONTROLLER

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
When you buy the kit through KeebSupply, you will get preflashed controllers. The controller with the yellow dot is the controller for the left side!!! Orientation is very important here!
{{< /callout >}}

<br />Place the microcontroller in its place.
Apply some flux and try to hold the iron at an angle where you touch the pads of the microcontroller and the PCB, while adding solder.
![MCU_01](MCU_01.jpg)

<br />The pads on the back are a bit fiddly to solder, so you should add a lot of flux to the pads on the microcontroller first. Then apply the same technique as on the front: Try to touch the pads on the microcontroller and the PCB before adding solder.
![MCU_02](MCU_02.jpg)

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
When you buy the Bluetooth version of the kit, don't forget to solder the BT- and BT+ connections!
{{< /callout >}}

### WIRED

You will only need to solder these parts when building the wired version of the TOTEM.

#### TRRS JACKS

Install the TRRS jack on the bottom side of the PCB. The place where you should insert it is marked with a white line.
![trrs_01](trrs_01.jpg)

<br />You may want to use some masking or kapton tape to hold it in place, since you need to solder it on the bottom.
![trrs_02](trrs_02.jpg)

<br />Then solder the pins on the bottom to the PCB.
![trrs_03](trrs_03.jpg)

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Please clip off the legs of the TRRS jack as short as possible. The case is designed to be as low profile as we can get so the tolerances are pretty tight.
{{< /callout >}}

<br />Once you are done with the parts for the wired version, you can skip to [here]({{< ref "/instructions/totem/assembly#cleaning" >}}) to continue.

### BLUETOOTH

You will only need to solder these parts when building the Bluetooth version of the TOTEM.

#### POWER SWITCH

Apply a tiny bit of solder on the bigger, outer pads on top of the PCB.
![power_01](power_01.jpg)

<br />The power switch has some tiny knobs on its bottom, which fit into the PCB holes. Hold it in place with tweezers and then reheat the solder on the pad. After this you can solder the other pad and the three pins.
![power_02](power_02.jpg)

#### BATTERY

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Be incredibly careful when working with batteries! Don't let the leads touch each other!
{{< /callout >}}

<br />You probably need to shorten the cables of the 751517 lithium polymer battery and tin them, since they need to be pretty short to fit.
![battery_01](battery_01.jpg)

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Before attaching the battery in any way to the PCB set the power switch to off (right on both sides).
{{< /callout >}}

<br />You can see which cable needs to go in which eye by the silkscreen below the eyes. Red is + / Black is -.
![batt_face](batt_face.jpg)

<br />Attach the wires of the battery to the pads and solder them in.
![it_stings](it_stings.jpg)

<br />Once you are done with the parts for the Bluetooth version, you can skip to [here]({{< ref "/instructions/totem/assembly#cleaning" >}}) to continue.

### CLEANING

When you are done soldering, you should clean your PCB with isopropanol or PCB cleaner to make it look nice again.

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
After you have cleaned the PCB it is good practice to check if your keyboard is working. Please do that now.
{{< /callout >}}

## CASE

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
We're using the transparent version of the case, so it's easier to see where everything goes, but it's identical to the black/white case.
{{< /callout >}}

<br />First install the standoffs from below into the top of the case.
![case_top_standoffs](case_top_standoffs.jpg)

<br />Next screw them in from above.
![case_top_screws](case_top_screws.jpg)

<br />Now insert the board into the top and put in your switches. Be sure to support the hotswap sockets from below!
![switches](switches.jpg)

<br />Put your rubber feet into the designated spots in the bottom piece.
![case_bottom_bump](case_bottom_bump.jpg)

<br />You can then attach the bottom to the case and screw it in.
![case_bottom_screws](case_bottom_screws.jpg)

## FINAL BUILD

When you buy the kit through KeebSupply, the TOTEM comes preflashed. The wired version uses a [VIAL]({{< ref "/basics/firmware/viaandvial#vial" >}}) config and should pop right up when plugging it in. The Bluetooth version runs ZMK, so it will not show up in VIAL.

This is what the final keyboard will probably look like.
![final](final.jpg)
