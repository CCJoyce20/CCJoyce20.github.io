---
layout: page
title: Autonomous Continuum Robot Navigation
description: "A learned policy that steers a flexible continuum robot into the branches of patients' aortic arches, in simulation (ARPA-H & DARPA project)"
# img: assets/img/projects/continuum.jpg  # TODO: add cover frame
date_range: Jul 2026 to present
importance: 5
category: research
---

> **This project is in active development.** All results are from simulation and unpublished.

Endovascular procedures mean steering a flexible device through branching blood vessels under X-ray, and outcomes depend heavily on the operator's experience. The goal is autonomy that makes these procedures repeatable while keeping the force on the vessel wall low.

<video controls autoplay muted loop playsinline preload="metadata" style="width:100%;border-radius:8px;">
    <source src="/assets/video/vmr0236_all_inputs_innominate.mp4" type="video/mp4">
</video>
<div class="caption">The learned policy steering the simulated robot into the innominate artery of an aorta it never trained on, in real time. Anatomy: <a href="https://www.vascularmodel.com">Vascular Model Repository</a> model 0236 (Wilson et al., 2013). This version of the policy sees inputs a real robot wouldn't have.</div>

### Results

The policy was trained on aortic arches from 40 patients and tested on 42 patients it had never seen. An attempt only counts if the robot reaches the target branch without ever pressing on the vessel wall harder than 1 N or moving its tip too fast.

<div class="row justify-content-center">
    <div class="col-sm-10">
        {% include figure.liquid loading="lazy" path="assets/img/projects/continuum_success_by_inputs.png" title="Success on new patients by policy inputs" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">Success on patients never seen in training, by what the policy can see. Lighter bars count only the 1 N wall-force rule; dots are separate training runs.</div>
    </div>
</div>

The right bar is the realistic one: on a real robot, the tip position comes from X-ray images every few seconds. The two right bars use no force sensing.

### My role

I train the navigation policy and own the safety rules it is scored against, its validation on new patients, and the patient anatomy it trains on. The robot and the shared simulator are built by teammates across the program.
