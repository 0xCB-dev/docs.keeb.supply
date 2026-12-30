---
title: "VIAL and VIA"
description: "Basics about VIAL and VIA."
summary: "Basics about VIAL and VIA."
date: 2020-10-13T15:21:01+02:00
lastmod: 2020-10-13T15:21:01+02:00
draft: false
weight: 400
toc: true

params:
  seo:
    title: ""
    description: ""
    canonical: ""
    robots: ""
---

## VIAL

![VIAL](vial.png)

### Overview

VIAL is a great and easy way to modify the mapping of your keyboard without having to reflash every time you edit the keymap.

But VIAL has more features than just remapping keys - to name a few: switching layouts, macros, tap dances, advanced RGB lighting, rotary encoder support, and many more quirks.

You also don't have to submit your keyboard.json to a central GitHub repository, unlike VIA, as it is stored inside the keyboard, which makes development way more enjoyable.

### Quick start guide

- make sure your board has a VIAL firmware [flashed]({{< relref "flashing" >}})

- download VIAL [here](https://get.vial.today/download/) - there is also a web version available [here](https://vial.rocks/)

- open the app and select your board from the dropdown menu

- from here you can explore the numerous features VIAL offers - see VIAL's manual for a [full explanation](https://get.vial.today/manual/first-use.html)

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
For some features you have to unlock the keyboard by holding the specified keys shown to you in a dialogue - this is done for security reasons - please see matrix testing below for an example
{{< /callout >}}

### Firmware

If your board has no VIAL firmware available yet, or you'd like to enable/disable specific features, you can port your keyboard with these great [instructions](https://get.vial.today/docs/porting-to-via.html).

## VIA

![VIA](via.png)

### Overview

VIA also allows changing keycodes on the fly, macros, layout switching, remapping rotary encoders, and controlling the lighting, including RGB Matrix. Which of these you can use depends on your keyboard's firmware and its VIA definition.
Unlike VIAL, it has no menus for combos, tap dances, or MIDI keycodes.

VIA also does **not** offer the security provided by VIAL, which makes your board vulnerable to the injection of malicious macros that can, for example, result in privilege escalation.

One aspect favoring VIA right now is that its user base is currently larger, making finding firmware with VIA baked in easier.

### Quick start guide

- make sure your board has a VIA firmware [flashed]({{< relref "flashing" >}}) - ready-made ones are available [here](https://www.caniusevia.com/docs/download_firmware)

- open the VIA web app [here](https://usevia.app/) - the [desktop app](https://github.com/the-via/releases/releases) is deprecated and may not support current features

- your board will show up and display its current mapping

- here you can just click the key you want to remap and then select a new keycode from the bottom menu, where you can cycle through almost all QMK keycodes

- in the left menu you can change your layout, edit macros, control the lighting and back up/restore your config

### Firmware

If your board has no VIA firmware available yet, or you'd like to enable/disable specific features, you can port your keyboard with these [instructions](https://www.caniusevia.com/docs/specification).

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Keep in mind that it takes some time until your keyboard.json is accepted into the VIA repo, so your board won't be recognized by VIA right away - in the meantime you can load your JSON manually via the design tab (can be enabled in the settings)
{{< /callout >}}

## Matrix Testing

This is the best feature to ensure your PCB is fully functional even before soldering in any switches, and we recommend testing your PCB before soldering, as this will save you a lot of headaches.

### VIAL

![VIAL matrix](vial-matrix.png)

- go to the matrix tester tab

- unlock the keyboard at the bottom right and follow the directions

- test every key and check if every position works

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Use tweezers on a bare PCB - just connect the two pins of the switch with the tweezer tips (make sure they are conductive)
{{< /callout >}}

### VIA

![VIA matrix](via-matrix.png)

- open the key tester from the top menu

- toggle `Test Matrix`

- test every key and check if every position works

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Use tweezers on a bare PCB - just connect the two pins of the switch with the tweezer tips (make sure they are conductive)
{{< /callout >}}
