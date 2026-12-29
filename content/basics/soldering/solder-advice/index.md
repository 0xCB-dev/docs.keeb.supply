---
title: "Soldering advice"
description: "Here's some general soldering advice for you to get started!"
summary: "Here's some general soldering advice for you to get started!"
date: 2020-10-13T15:21:01+02:00
lastmod: 2020-10-13T15:21:01+02:00
draft: false
weight: 200
toc: true

params:
  seo:
    title: ""
    description: ""
    canonical: ""
    robots: ""
---

If you are completely new to soldering, you might also like this [awesome guide by Adafruit](https://learn.adafruit.com/adafruit-guide-excellent-soldering) and this [more in-depth tutorial by Kylar Mack](https://kylarmack.com/blogs/news/how-to-solder-metal) (thanks for the recommendation, Brendan!).

## Safety first

- wear eye protection when soldering
  - flux sometimes sputters and you don't want 350°C acid in your eye.
  - when using flush cutters, the waste is nearly accelerated to earth escape velocity

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Keep the diode legs for hotswapping microcontrollers
{{< /callout >}}

- extract the solder fumes (they're really, really bad for your health)
- use lead-free solder (lead...)

## It's easier with the right tools

Try to avoid cheap solder and flux as most of the time they will make your life harder.

Use a fine-tipped soldering iron and not a gutter soldering iron

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
If you are willing to invest / need a new soldering iron anyway, we can recommend the Pinecil V2 (we use them all the time and couldn't be happier)
{{< /callout >}}

Flush cutters are dope!

## Use the right temperature

You might be inclined to set your soldering iron way too hot to avoid cold joints and make it easier to solder bigger joints, but don't overdo it, as you can easily damage the PCB with too much heat.

![hot](toomuchheat.jpg)

## Flux, Flux, and more Flux

Flux is your friend!

It allows the solder to flow nicely and removes+prevents oxidation at the joint.

![chart](temperature.jpg)

## Use the right amount of solder

If you don't use enough solder, it's hard to verify if your joint made a good connection. Likewise, if you use too much, it's hard to verify that the solder has flowed into the pad.

![joint](solderjoint.png)
