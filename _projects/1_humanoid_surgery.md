---
layout: page
title: Humanoids for Medicine
description: "Can general-purpose humanoids do clinical work? Three studies, led by our Nature 2026 paper on humanoids in live surgery."
img: assets/img/projects/nature_surgery.webp
date_range: 2024 to 2026
importance: 1
category: research
---

Purpose-built surgical robots cost millions and do one thing. A general-purpose humanoid is cheaper and mobile. Can it actually do clinical work? Our lab spent three studies answering that, and I built the hardware that let a humanoid hold a surgeon's instruments in all of them.

---

### In vivo feasibility: *Nature*, 2026

The [*Nature* study](https://doi.org/10.1038/s41586-026-10796-x) is the full evaluation, including benchtop characterization, dry-lab user studies, and **in vivo porcine surgeries**.

{% include figure.liquid loading="eager" path="assets/img/projects/nature_surgery.webp" title="In vivo porcine surgery" class="img-fluid rounded z-depth-1" %}
<div class="caption">Two Unitree G1 humanoids at the operating table during in vivo porcine surgery.</div>

{% include figure.liquid loading="lazy" path="assets/img/projects/nature_system.webp" title="Teleoperation system and tool mounts" class="img-fluid rounded z-depth-1" %}
<div class="caption">The operating console, the G1 with instruments at their RCM points, and the tool-mount hardware.</div>

The results locate humanoid teleoperation between manual laparoscopy and purpose-built surgical robots on accuracy and workload measures.

{% include figure.liquid loading="lazy" path="assets/img/projects/nature_benchtop.webp" title="Benchtop and user-study results" class="img-fluid rounded z-depth-1" %}
<div class="caption">Dry-lab tasks and results across the humanoid, dVRK/da Vinci Xi, and manual laparoscopy.</div>

**My contribution:** the tool-mount system that lets the humanoid actuate standard medical instruments, mechanical setup for every surgical session, and coordinating our 10-person robot-clinician team through the live surgeries, turning surgeon feedback into hardware revisions between sessions.

<iframe src="https://www.youtube.com/embed/QrHq9Xr1Bxk" style="width:100%;aspect-ratio:16/9;border:0;border-radius:8px;" allowfullscreen title="Humanoids in Hospitals / Surgie video"></iframe>

### LapSurgie (ICRA 2026)

[LapSurgie](https://arxiv.org/abs/2510.03529) took the platform into laparoscopy, with a humanoid holding handheld laparoscopic instruments under teleoperation. I contributed mechanical work to this version and helped present it at ICRA 2026.

### Where it started: Humanoids in Hospitals

The [first study](https://arxiv.org/abs/2503.12725) (arXiv 2025, co-second author) asked whether a humanoid can perform dexterous medical interventions using the equipment clinicians already use.

{% include figure.liquid loading="lazy" path="assets/img/projects/humanoids_tasks.jpg" title="Humanoid medical task study" class="img-fluid rounded z-depth-1" %}
<div class="caption">The medical interventions evaluated, performed by a humanoid on manikins and simulators.</div>

**My contribution:** I designed the mount system that lets a humanoid operate standard medical tools, optimizing mass and center of mass, verifying rigidity under load, and validating it in bench and simulation studies.

<div class="caption">Figures from the papers; © the authors.</div>
