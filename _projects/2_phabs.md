---
layout: page
title: PHABS
description: "Portable Haptic Assisted Bimanual System: letting a teleoperator feel the force between their two hands (project lead; first author, submitted to ICRA 2027)"
img: assets/img/projects/phabs_device.jpg
date_range: 2025 to present
importance: 2
category: research
---

Manipulation policies are trained on data that is blind to force. Teleoperation usually withholds force from the demonstrator, who judges contact by eye and over-grips.

PHABS is a handheld bimanual teleoperation device built to produce **force-annotated demonstrations**. It renders per-hand pinch force and the **internal force between the two hands** on a shared object. That internal force separates crushing an object from merely supporting it.

> The first paper is submitted to ICRA 2027, and the project is ongoing.

<video controls playsinline preload="metadata" style="width:100%;border-radius:8px;">
    <source src="/assets/video/phabs_video.mp4" type="video/mp4">
</video>
<div class="caption">The PHABS project video: the device, its two force channels, and the egg and vase tasks from the user study.</div>

<div class="row justify-content-center">
    <div class="col-sm-9">
        {% include figure.liquid loading="eager" path="assets/img/projects/phabs_device.jpg" title="The PHABS device held in both hands" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Two pincher handles share one rail. Each hand feels its own pinch force, and the rail renders the force the hands exert on each other.</div>
    </div>
</div>

### How it works

The inter-hand force is reacted from one hand to the other through the device's own frame, so the 1.94 kg device needs no table or worn frame. Rendered pinch force tracks a reference load cell to 0.13 N RMS error.

### What the user study showed

Ten participants completed 247 recorded trials in simulation, on an egg hand-off and a vase lifted only by squeezing it between the hands.

<div class="row justify-content-center">
    <div class="col-12">
        {% include figure.liquid loading="lazy" path="assets/img/projects/phabs_study.png" title="User study results" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">Each grey dot is one participant's median. N: no feedback, I: inter-hand only, P: pinch only, B: both channels.</div>
    </div>
</div>

- **Pinch feedback cut egg grip crushes from 33% to 6%** of trials and grip force by more than two-thirds (1.65 to 0.47 N), lower for all ten participants.
- **The inter-hand channel nearly halved the squeeze on the vase** (5.81 to 3.02 N), and with both channels, press crushes on the egg fell from 18% to 2%.
- **Demonstrations stayed well below the crush force.** The 95th-percentile force fell from 0.82 to 0.44 of the crush force on the vase and from 0.67 to 0.31 on the egg.
- **Operators knew how hard they were squeezing.** On the egg, rated awareness rose from 1 to 5.5 out of 10 with pinch feedback.

### Next: a real robot

The follow-up moves PHABS onto a physical two-arm robot (an OpenArm). This work is submitted to RSS 2027 as an extended abstract.

<div class="row justify-content-center">
    <div class="col-sm-9">
        {% include figure.liquid loading="lazy" path="assets/img/projects/phabs_robot_setup.jpg" title="Two-arm OpenArm squeezing a box" class="img-fluid rounded z-depth-1" %}
        <div class="caption">The real-robot setup: a two-arm OpenArm holds a box, and the squeeze is fed back to the operator through PHABS.</div>
    </div>
</div>

Patent in preparation.
