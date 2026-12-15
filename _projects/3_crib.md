---
layout: page
title: "CRIB: Can Robots Handle Infants?"
description: "Clinical Robotics for the Infant Bedside: benchmarking robots against the clinical safety limits for handling babies (project lead; first author, submitted to ICRA 2027)"
img: assets/img/projects/crib_pickup.jpg
date_range: 2024 to 2026
importance: 3
category: research
---

Roughly **500,000 US infants** are admitted to a neonatal intensive care unit each year, and the World Health Organization projects a shortage of **11 million healthcare workers by 2030**. Our clinical partners have started asking when they can have a humanoid robot of their own. So we asked the prerequisite question: **can current robots physically handle an infant safely enough to help?**

> The paper is submitted to ICRA 2027.

<video controls playsinline preload="metadata" style="width:100%;border-radius:8px;">
    <source src="/assets/video/crib_video.mp4" type="video/mp4">
</video>
<div class="caption">The CRIB project video: teleoperated and learned-policy runs of infant pickup and CPAP mask repositioning, each with its live safety readings.</div>

### Two tasks, two kinds of risk

**Bimanual pickup.** Infants in the NICU are handled for roughly **2.5 hours every day**. The risk is inertial and postural.

**CPAP nasal-mask repositioning.** Masks need frequent repositioning (our clinical partners reported up to **50 times a day**). Too little force and the seal leaks, too much and contact pressure causes skin breakdown.

<div class="row justify-content-center">
    <div class="col-sm-9">
        {% include figure.liquid loading="eager" path="assets/img/projects/crib_pickup.jpg" title="Safe and unsafe pickup" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Top: head–torso pitch beyond the clinical limit. Bottom: a lift within limits.</div>
    </div>
</div>

### Turning clinical judgment into numbers

I worked with **four neonatal clinicians** to convert "safe handling" into quantities measured on the infant rather than on the robot, so the same scoring applies to a human, a teleoperated robot, and a learned policy.

- **Pickup:** head–torso pitch and head acceleration, checked throughout the lift.
- **CPAP:** contact force at three sites on the nose, exclusion zones around the eyes and mouth, and a 15-second deadline to reseat the mask.

### The benchmark

Pickup runs on a **Unitree G1 humanoid** and CPAP on an **OpenArm**, both with an instrumented infant manikin. For CPAP, I rebuilt a clinical infant nasal mask so it measures the force it applies to the face.

<div class="row justify-content-center">
    <div class="col-sm-8">
        {% include figure.liquid loading="lazy" path="assets/img/projects/crib_mask_force.jpg" title="Instrumented mask, safe vs. excessive force" class="img-fluid rounded z-depth-1" %}
        <div class="caption">The instrumented mask seated with a safe level of force (left) and pressing too hard (right).</div>
    </div>
</div>

We compared **direct human handling** (ten participants), **expert and novice teleoperation**, and an **autonomous learned policy (ACT)** trained on the expert's demonstrations. All 641 instrumented trials are scored against the same clinical limits.

### What we found

| | Pickup success | CPAP success |
|:--|:--:|:--:|
| Direct human handling | 100% | 1.7% |
| Expert teleoperation | 91% | 61% |
| Novice teleoperation | 87% | 5.6% |
| Learned policy (ACT) | 83% | 32% |
{: .table .table-sm}

**On pickup, humans win.** The three robot conditions don't differ statistically from one another, and the policy performs within range of the expert it learned from. Head acceleration almost never mattered (2 of 288 pickups exceeded it). Posture did.

**On CPAP, the ordering reverses.** People seat the mask easily but press too hard, a median of 20.9 kPa against the 12.9 kPa bound. The expert teleoperator stayed inside the bound 61% of the time. The policy's usual failure was stopping short, without ever loading all three sites.

<div class="row justify-content-center">
    <div class="col-sm-10">
        {% include figure.liquid loading="lazy" path="assets/img/projects/crib_traces.jpg" title="Single-trial safety traces" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">Single-trial safety traces: pickups crossing the neck-angle and acceleration limits, the policy's characteristic CPAP failure, and a safe expert placement.</div>
    </div>
</div>

The remaining problem is sustaining force regulation through contact. That points the next steps at tactile and force sensing on the robot, the same gap PHABS attacks from the teleoperation side.

### What went wrong

The first robot hands we tried lacked the degrees of freedom to work under the infant, and their fingers caught on the bedding. We replaced them with smooth, rigid plastic hands, which forced a scoop strategy. That leaves the head and back less supported at load transfer, and it explains why posture is the binding limit.

Project lead and first author.
