---
layout: page
title: ARCSnake
description: "Amphibious screw-propelled snake robot with NASA JPL: IROS 2026, ISRR 2024, ICRA 2023"
img: assets/img/projects/arcsnake.jpg
date_range: Jun 2021 to Sep 2025
importance: 7
category: research
---

Four years on an amphibious, screw-propelled snake robot developed with NASA JPL, from my first paper to the full-system publication at [IROS 2026](https://arxiv.org/abs/2511.11970), which was co-led by Sara Wickenhiser and Elizabeth Peiros (I am third author). I also led the mechanical integration for validating the full robot in underwater testing.

<div class="row justify-content-center">
    <div class="col-sm-9">
        {% include figure.liquid loading="eager" path="assets/img/projects/arcsnake.jpg" title="ARCSnake amphibious testing" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

{% include figure.liquid loading="lazy" path="assets/img/projects/arcsnake_system.jpg" title="ARCSnake V2 system and mechanical design" class="img-fluid rounded z-depth-1" %}
<div class="caption">ARCSnake V2 fully assembled, above its mechanical design.</div>

### System design improvements

On ARCSnake V2 I worked on the propulsion system, **increasing screw output torque by 40%**. The gains came from raising the torque ratio, aligning the belt drive, and cutting parasitic friction. I built a physical testbed to validate each change.

### The screw testbed

I engineered a mobile testbed that isolates a single screw sub-unit and measures its performance across media with a 6-DOF force-torque sensor. It is portable enough to run in real terrain.

<div class="row justify-content-center">
    <div class="col-sm-9">
        {% include figure.liquid loading="lazy" path="assets/img/projects/screw_results.png" title="Mechanical advantage across media" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Screws are inefficient at low torque everywhere, and most media only cross the 25% efficiency line above roughly 1.25 Nm.</div>
    </div>
</div>

That characterization became [Mobility Analysis of Screw-Based Locomotion and Propulsion in Various Media](https://ieeexplore.ieee.org/document/10160777) (co-first author, ICRA 2023). The lab has since reused the testbed for further screw-locomotion studies.

### NASU: ISRR 2024

[NASU (Novel Actuating Screw Unit)](https://arxiv.org/abs/2310.00184) is the first Archimedes-screw locomotion design with a **dynamically reconfigurable angle of attack** (first author, ISRR 2024).

{% include figure.liquid loading="lazy" path="assets/img/projects/nasu_media.png" title="NASU across media: gravel, sand, rocks, grass, mulch" class="img-fluid rounded z-depth-1" %}

<iframe src="https://www.youtube.com/embed/6ElKiwgMTSA" style="width:100%;aspect-ratio:16/9;border:0;border-radius:8px;" allowfullscreen title="NASU ISRR 2024 video"></iframe>
<div class="caption">NASU, ISRR 2024 video.</div>

### The Voodoo Doll

A 10-DOF joint-matching teleoperation controller I built to command ARCSnake V2's joint positions.

