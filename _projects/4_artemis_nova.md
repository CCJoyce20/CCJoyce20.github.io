---
layout: page
title: NICU Camera Mount → NOVA Trial
description: "ArtemisAI Labs: from consumer phone holder to hospital-deployable hardware, now fielding a Phase II neonatal trial"
img: assets/img/projects/artemis_mount.jpg
date_range: Jan 2026 to present
importance: 4
category: product development
---

ArtemisAI's NOVA trial needs a camera looking into an incubator, held steady for hours, at the bedside of the most fragile patients in the hospital. Version zero was a consumer gooseneck phone holder. My job was turning that into hardware a hospital can deploy.

<div class="row justify-content-center">
    <div class="col-sm-7">
        {% include figure.liquid loading="eager" path="assets/img/projects/artemis_mount.jpg" title="Camera mount over a NICU incubator" class="img-fluid rounded z-depth-1" %}
        <div class="caption">An earlier version of the mount over an incubator, holding the camera that feeds ArtemisAI's pose-tracking model.</div>
    </div>
</div>

### Constraints from the clinical side

1. **It cannot fall on the baby.** Weight belongs low and the clamp has to genuinely grip.
2. **The phone cannot be stolen.** Retention had to be designed in.
3. **The whole screen has to stay usable.** Nothing crosses the display and the charge port stays reachable.

I also aimed for as few custom parts as possible.

### Grip, not payload, sized the design

The phone, case, and hardware weigh roughly half a kilogram. What sizes the design is a caregiver snagging a cable or bumping the arm, which applies 10 to 25 lbf without trying. On an 18-inch arm, a 15 lbf snag becomes about 30 N·m at the pole clamp. The failure that matters is the clamp rotating or sliding down the pole, which ruins the camera framing. I benchmarked rough-handling loads against the IEC 60601-1 instability push test.

### Three specifications

I split the consumer unit into an IV pole clamp, a gooseneck arm, and a phone-holder interface, so each could be quoted, rated, and upgraded on its own. The clamp has to hold at 30 N·m or more with no slip. The gooseneck has to survive at least 10,000 reposition cycles while retaining at least 80% stiffness, since goosenecks sag rather than snap. The interface is a rear-mounted threaded boss machined into the case.

### Infection control

The mount is wiped with hydrogen peroxide daily and between patients, with no disassembly allowed. That ruled out 3D-printed parts and porous materials, and favored flush fasteners and mechanical fastening over adhesives.

### Making it buildable

I wrote the assembly protocol and bill of materials so labor could be quoted separately from parts. It takes eight steps and roughly 30 minutes a unit, with no soldering or adhesives.

That mount now fields the cameras for **NOVA (Neonatal AI Vision Assessment)**, ArtemisAI's Phase II multi-center clinical trial of computer-vision neurological monitoring of newborns, running at Mount Sinai. I'm currently qualifying assembly partners to kit and ship units to hospitals purchasing the device.
