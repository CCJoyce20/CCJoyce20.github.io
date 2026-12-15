---
layout: page
title: Haptic Shoulder
description: "A phantom shoulder so robots can practice on something other than a person: ICRA 2025 (co-first author), provisional patent"
img: assets/img/projects/haptic_shoulder.jpg
date_range: Jan 2024 to Jun 2024
importance: 6
category: research
---

Robots that reposition, dress, or rescue people have to move human limbs, but developing those behaviors on humans is slow, risky, and hard to repeat. We built a phantom shoulder, a stand-in body robots can practice on.

<div class="row justify-content-center">
    <div class="col-sm-7">
        {% include figure.liquid loading="eager" path="assets/img/projects/haptic_shoulder.jpg" title="Haptic Shoulder device" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### Why the shoulder is hard

The shoulder's reachable range depends on the configuration you are already in, so the limits are coupled across axes. A device with fixed per-axis limits doesn't feel like a shoulder.

<div class="row justify-content-center">
    <div class="col-sm-8">
        {% include figure.liquid loading="lazy" path="assets/img/projects/hs_coupling.jpg" title="Coupled joint limits" class="img-fluid rounded z-depth-1" %}
        <div class="caption">The rendered range of motion shifts with humeral rotation.</div>
    </div>
</div>

### The mechanism

An inverted U-joint arrangement gives the device an anatomically shaped workspace, with one motor-encoder module per anatomical degree of freedom.

### Testing robots on it

<div class="row justify-content-center">
    <div class="col-sm-10">
        {% include figure.liquid loading="lazy" path="assets/img/projects/hs_experiment.png" title="Robot interaction experiment" class="img-fluid rounded z-depth-1" %}
        <div class="caption">A robot manipulating the phantom arm with no human subject in the loop.</div>
    </div>
</div>

<div class="row justify-content-center">
    <div class="col-sm-6">
        {% include figure.liquid loading="lazy" path="assets/img/projects/hs_force.png" title="Force with and without rendered joint limits" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Peak interface force rises only from 10.17 N to 10.84 N, about 7%, when the device renders joint limits.</div>
    </div>
</div>

Published at [ICRA 2025](https://ieeexplore.ieee.org/document/11127862) (co-first author). Provisional patent in progress.

<iframe src="https://www.youtube.com/embed/MKJiqIRkErY" style="width:100%;aspect-ratio:16/9;border:0;border-radius:8px;" allowfullscreen title="Haptic Shoulder video"></iframe>
