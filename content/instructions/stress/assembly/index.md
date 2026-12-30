---
title: "Assembly"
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

## PCB

Let's start the assembly with the PCB. It does not matter if you have the barebones or case variant here.
![pcb](pcb.jpg)

<br>You can start by soldering on your hotswap sockets. You can find instructions on how to solder hotswap sockets [here]({{< ref "basics/soldering/hotswap#choc-low-profile" >}}).
![hotswap](hotswap.jpg)

<br>Now solder on the 6 through-hole buttons. They have an orientation, so you can't put them in the wrong way. Now just add a little bit of solder onto the back side.
![buttons](buttons.jpg)
{{< callout context="note" title="Note" icon="outline/info-circle" >}}
The buttons in the two different versions are different! The ones in the barebones kit are shorter than the ones in the case version. In the pictures here you will only see the long ones, but yours might be short...
{{< /callout >}}

<br>After that you can solder on your controller. You can lay the Waveshare Zero compatible controller directly onto the PCB and solder it on there. You can find instructions on how to solder a controller directly onto the PCB [here]({{< ref "basics/soldering/promicro#pcb-mount" >}}).
![controller](controller.jpg)

<br>You should now test if your PCB is fully working. You need to flash the controller with a version of GP2040, a firmware for fightpads, that you can find [here](https://files.keeb.supply/firmware/Stress/). Please read through the docs [here](https://gp2040-ce.info/#/) to make yourself familiar with the software.

A good tester can be found [here](https://hardwaretester.com/gamepad).

<br>Skip to the next section depending on the kit you have:
<br>[barebones version]({{< ref "/instructions/stress/assembly#barebones-assembly" >}})
<br>[case version]({{< ref "/instructions/stress/assembly#case-assembly" >}})

## Barebones assembly

If you have the barebones kit, assembly is almost finished now. As a next step you can put in your switches.
![barebones-switches](barebones-switches.jpg)

<br>After that put on your keycaps.
![caps](caps.jpg)

<br>Now you just have to put on your rubber feet and you are done!
![rubberfeet](rubberfeet.jpg)

## Case assembly

<br>You can start by pushing on the small rubber keycaps for the THT buttons at the top.
![case-buttons](case-buttons.jpg)

<br>In the case version you will have to put the switch plate between the switches and PCB. So take your top half of the case, and push in the switches through the switch plate into the PCB.
![case-switches](case-switches.jpg)

<br>Now that your top half of the case is ready, you can just snap it onto the bottom half. Since the magnets come preinstalled, you don't have to do anything here.
![case-bottom](case-bottom.jpg)

<br>And your Stress is finished!
![case-caps](case-caps.jpg)
