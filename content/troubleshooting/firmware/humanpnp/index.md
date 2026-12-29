---
title: "Human PnP"
description: "What is a Human PnP and how do you use it?"
summary: "What is a Human PnP and how do you use it?"
date: 2020-10-13T15:21:01+02:00
lastmod: 2020-10-13T15:21:01+02:00
draft: false
weight: 20
toc: true

params:
  seo:
    title: ""
    description: ""
    canonical: ""
    robots: ""
---

## Intro

The HumanPnP is a great tool to make populating PCBs or fixing them a breeze.
It's a KiCad plugin - you can find the git [here](https://github.com/openscopeproject/InteractiveHtmlBom).
{{< callout context="note" title="Note" icon="outline/info-circle" >}}
It's now also available via the PCM (Plugin and Content Manager) inside KiCad
{{< /callout >}}

This is an overview of the HumanPnP site - you can browse our HumanPnPs [here](https://files.0xcb.dev/):
![overview](overview.png)

## BOM

You get a BOM (bill of materials) and the PCB view (you can toggle which side to display via the F, FB, and B buttons at the top right of the window).

As soon as you hover over a row in the BOM it will highlight all corresponding components - this makes it pretty straightforward to hand assemble an SMT PCB (after placing a component you can check the checkbox to not lose track of the components already placed).

## Nets

Another important feature is the Nets tab. It allows you to see all the different traces of the PCB and follow them through their layers.
This allows you to locate faults and assess repairs.

For example, you could imagine the reset trace is damaged somewhere between the ICSP 6-pin header and the Atmega chip.
You also see that the reset switch is connected to the net.

With that knowledge, you can narrow down the fault region by measuring from:

- chip to header
- header to switch
- switch to chip

Say you come to the conclusion that the trace is broken between the header and the switch, and also between the header and the chip, but switch to chip is fine.

This means that the trace has to be broken just after the junction goes to the header from the chip/switch, and an easy fix would be a bodge wire from the switch to the header.

This method works for a lot of problems regarding PCBs.

![nets](nets.png)

Just select the net on the left and it will be highlighted in red on the PCB.

## Make your own

- First of all, install the plugin from the PCM.
- Then open your PCB in KiCad and you should see a new plugin in the top bar
- Open it and try it with the default settings
- Then play with the settings until you like it

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
The generated file is an HTML file - you can open it in any modern browser or upload it to a web server
{{< /callout >}}

![generation](generation.png)
