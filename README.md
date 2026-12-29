# Touch-Steered Tendrils That Grow Beneath a Fallen Moonwalker and Become Rescue Litter Tracks

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Life Support](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=life-support)

---

### Why We Invented This Technology
Docket: open problem #12748 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
One astronaut cannot safely lift a limp, suited partner onto a stretcher, or drag them up a 20° lunar slope. This invention reverses the usual sequence: the vehicle grows between casualty and ground. Eight gas-filled tubes extend beneath the casualty by turning inside out at their tips. Touch steers them: small pouches vent freely to lunar vacuum until contact with the casualty blocks the vent, whereupon the pouch fills, shortens that side and curls the tube toward the body. Each tube closes into a loop, peels away a stationary slide liner, and becomes a motor-driven track. The casualty's own weight supplies traction. The estimated mass is 19 kg, and the 2 km, 20° requirement is met on paper.

## Background & Prior Work
[NASA's challenge](https://www.popsci.com/science/nasa-lunar-rescue-system/) specified a roughly 343 kg suited casualty, 2 km, 20° slopes, one rescuer and no rover. The winner, [VERTEX](https://www.nasa.gov/directorates/stmd/prizes-challenges-crowdsourcing-program/center-of-excellence-for-collaborative-innovation-coeci/coeci-news/nasas-lunar-rescue-system-challenge-supports-astronaut-safety), is a concept for a four-wheeled motorized stretcher. ESA's LESA (recalled) hoists the casualty onto a wheeled carrier. [Loop closure grasping](https://arxiv.org/pdf/2505.10552) grows tubes under a person, then lifts with winches. It does not turn those tubes into running gear.

**Incumbent and margin:** I know of no fielded device, so the fallback is dragging; this design improves the traction margin on a 20° slope about 4.4-fold.
**Basis (calculated):** dragging needs 503 N against 193 N of available boot traction (0.38); this design needs 240 N against 401 N (1.67); 1.67/0.38 = 4.4.

## Competitive Landscape & Strategic Edge
The alternatives are motorized stretchers such as VERTEX, hoist-and-carry devices such as LESA, and rovers, which may be absent or unable to reach the casualty. VERTEX is the strongest rival. Its reported 10 km range exceeds this design's, and I found no published mass or slope data for a fair numerical comparison. The advantage claimed here is narrower: no lifting step, no separate wheels, and eight independently sealed tracks. The blind spot is treating loading and transport as separate problems. A second is overlooking traction: even an ideal hand-pulled cart needs about 242 N on a 20° slope, more than the rescuer's boots can supply. Vacuum is also usually treated as a hazard, whereas here it is the exhaust that makes touch control simple.

## Core Concept
**Inversion.** Conventional rescue lifts the person onto a vehicle. Here the vehicle is threaded beneath the person, and the threading members become its tracks. The principle is thigmotropism, the tendril behavior in which touch on one side causes bending toward that side. Microbiome technology offered no better route and is not used.

**Hardware.** Two folding bars, each 1.3 m deployed, lie parallel to the body, one on each side. The drive bar holds two 250 W motors, 0.20 m grooved drums, a 500 Wh heated battery and 250 g of nitrogen. The idler bar carries matching free drums. Two arched telescoping arms cross above the casualty, fix the bars about 0.8 m apart and shield the chest controls. Eight tendrils sit in cassettes on the drive bar, in two groups of four. One group is centered on the life-support backpack and the other near the knees, about 0.8 m apart. The casualty's center of mass must lie between the groups. The helmet stays exposed.

**Tendril construction.** Each tendril is a sealed tube, 60 mm in diameter and 3.2 m long, stored inside out. Its skin is a Vectran-reinforced fluoropolymer or polyimide laminate of about 0.25 kg/m². Because new skin unrolls at the tip, material already laid does not slide against the suit or ground. The ground face carries 4 mm grousers and drive lugs. The casualty face carries three layers:

- **Touch pouches:** flat pouches with 40 mm active length at 45 mm pitch, fed by a 25 kPa pilot line.
- **Low-friction belt face:** PTFE-coated glass fabric over the pouches.
- **Release liner:** a filled-PTFE strip held by weak peel stitches, with ribs that keep its edges open to vacuum.

**Vacuum-vented touch logic.** Each pouch has a 0.20 mm inlet, protected by a 50 µm filter, and a 1.0 mm vent on a raised seat beneath the liner. For choked flow, neglecting discharge-coefficient differences:

p_pouch / p_pilot ≈ A_inlet / (A_vent + A_leak)

- **No contact:** the area ratio is 1:25, so the pouch stays near 1 kPa and remains flat.
- **Contact:** the suit presses the liner onto the seat. If residual leakage area is no more than 10% of the inlet area, the pouch reaches about 23 kPa. Overcoming the vent jet takes only about 0.02 N.

A filled pouch contracts about 25%, or 22% averaged over the pitch. Curvature is approximately strain divided by tube thickness, 0.22/0.06 = 3.7 m⁻¹, giving a bend radius near 0.27 m. Calculated pouch moment is about 0.8 N·m, against a 0.42 N·m tube wrinkling moment at 5 kPa. The ground face has no vents, so touching a rock triggers no curl toward it. The tube simply conforms over the rock.

**Eversion arming.** Pouches still inside the undeployed tail would otherwise inflate, because the tail is squeezed. Each inlet is therefore closed by a peel seal, tabbed to the opposite face of the folded tail. When the tip passes, those faces separate and pull the seal open. Each sensor is thus activated only when it reaches the outside.

**Operating sequence.**

1. Position both bars using long handles, stake them if on a slope, and fit the arms. Clear sharp rocks from the entry line.
2. Press the thin toe of the drive bar into the regolith beside the casualty.
3. Pressurize the tendrils to 5 kPa, with flow metered for 18 mm/s growth. Full length takes about 3 minutes. If growth stalls for 10 s, pulse to 10 kPa; if it stalls again, stop and reposition.
4. Tendrils pass under the body, curl around the casualty, idler bar and arms, and return to the drive bar. The rescuer may guide stray tips with a hooked pole.
5. Latch each tip batten to its base batten. Close the pilot supply so every pouch vents flat, removing the steering stiffness.
6. Raise tendrils to 20 kPa, seal them individually and disconnect the gas couplings.
7. Anchor the liners to the bars, then strap torso and legs to the frame. Extend the arms to tension the loops.
8. Jog the drums. The peel stitches break, leaving the liners stationary against the casualty while the eight tendrils circulate beneath and over them.
9. Drive at up to 0.6 m/s with a hold-to-run controller. Differential group speed provides steering. Reduce speed if estimated slip exceeds 25%.

Travel is sideways relative to the casualty's body, so the route needs about 2 m of clear width. The planned obstacle limit is 0.2 m, an estimate to be tested.

**Mass and stowage.** Estimated masses are: tendrils 2.2 kg, liners 0.8 kg, battery 3.5 kg, motors 1.6 kg, drive structure 2.5 kg, idler and arms 2.2 kg, gas system 1.0 kg, and electronics, straps and heaters 1.8 kg. The total is 15.6 kg, or about 19 kg with 20% margin, weighing roughly 30 N on the Moon. The target folded envelope is 0.65 × 0.25 × 0.25 m.

**Optional embodiment.** Omitting the frame and using the suit itself as the chassis would save mass, but could overload suit joints or life-support connections. It is disclosed as an unproven variant, not recommended for first use.

## Physics & Logical Feasibility
**Lift:** The casualty weighs 556 N. Tendrils at 5 kPa over about 0.29 m² can support 1.4 kN.

**Traction:** Assuming 0.17 kPa cohesion, a 35° friction angle, 0.38 m² contact and 20% slip, traction is about 401 N. A 362 kg loaded system on 20° needs 200 N against gravity plus an estimated 40 N for soil compaction.

**Energy:** Liner friction (assumed coefficient 0.25) adds 138 N and tube flexing an estimated 56 N, for 434 N total. Over 2 km that is 241 Wh, or 344 Wh at 70% efficiency. At 0.6 m/s, travel takes 56 minutes and draws about 372 W.

**Gas:** Inflation uses about 19 g; pouch leakage is at most about 100 g during growth.

**Drag comparison:** Assumes a 0.6 drag coefficient, a 343 kg suited rescuer and 0.1 m² of boot contact.

## Implementation Readiness & Key Constraints
Tube eversion, pouch actuators and small drives are established individually; their combination is not. The estimated $4.2 million program covers development through a qualification model, excluding launch and flight-unit production:

- **Months 0–9, $0.6M:** single tendril, vent logic and arming tests in vacuum.
- **Months 6–15, $0.8M:** cold flexing, dust abrasion and liner wear.
- **Months 12–26, $1.5M:** full engineering unit.
- **Months 22–32, $0.6M:** weight-offloaded slope trials with a suited dummy.
- **Months 30–42, $0.7M:** dusty thermal-vacuum qualification.

The first decision gate is one tendril growing under a dummy with a lunar-equivalent load in vacuum, closing, and circulating for 2 km. Latches must work with pressurized gloves. Cassettes should be warmed above about 200 K before growth, a provisional limit.

## Utility & Purpose
The design addresses the complete worst case: the casualty is limp, the rescuer is alone, and no vehicle is nearby. It removes the lifting step and shifts hauling effort from the rescuer's boots to powered tracks loaded by the casualty. The rescuer still positions equipment, makes latches, chooses the route and watches the casualty. Estimated setup is 10–12 minutes, so the 2 km trip takes about 68 minutes in total. The system could serve early two-person sorties and later base crews. Because it follows body contact rather than requiring a fixed posture, it is intended for supine, prone or side-lying casualties, though each posture needs testing.

## Potential Applications & Impact
The same mechanism could recover equipment that is awkward to lift, including instruments, tanks and disabled small robots. On Earth, threaded tracks might help extract people from mud, snow or confined ground. Those versions would need higher tube pressures and a small vacuum line or different valve, because atmospheric air changes the venting behavior.

The wider contribution may be the vacuum-vented touch pouch: a simple contact-responsive actuator with no local electronics. It could guide lunar cable laying, wrap insulation around pipes or secure irregular cargo. Demonstrated self-growing running gear would also give designers a new option for vehicles stored as fabric and assembled around their payload. A credible solo rescue plan could influence how far crews are permitted to walk from shelter.

## Market/Adoption Feasibility (If Applicable)
The initial market is small: space agencies, suit suppliers and lunar surface contractors. Adoption will depend on safety evidence and mass allocation more than unit price. A flight-unit cost cannot be responsibly estimated before qualification requirements are known. Repeated components help manufacturing, since all eight tendrils are identical and can be leak-tested separately. Training units could use the same frame with different pressures and off-board vacuum. The main barriers are suit-interface approval, long-term folded storage and competition from motorized stretchers. Open publication lets agencies and suppliers build compatible versions, although implementers must still check freedom to operate for existing tube, actuator and drive patents.

## Risk & Counterarguments
A conventional motorized stretcher may prove simpler if its loading step is easy. This design earns its complexity only if no-lift threading works reliably. Dust could hold vents open, clog inlets or raise liner friction above 0.25; hooked-pole guidance is the backup for steering failure. Sharp rocks may puncture tubes, though separate seals preserve the others. Casualties wedged between boulders must first be freed. Drive failure on a steep slope could leave the pair stranded, so a brake and manual release are required. Moving tracks must remain clear of hoses, sublimator outlets and gloves. Suit compression, movement of spinal injuries and authority to stop transport need medical and regulatory review.

## Open Questions & Future Research Directions
Key measurements include vent sealing after dust exposure, tip force beneath a backpack edge, and tube fatigue near permanently shadowed ground. Liner friction and wear must be measured over at least 4 km, twice mission distance. Tests should compare touch-steered tendrils with permanently pre-curved tubes. If pre-curved tubes work equally well across postures, the simpler version should be chosen. Other questions are the best tendril count, whether three groups better support the legs, and how accurately slip can be estimated. Later versions could use removable rover batteries, passive warming from the rescuer's equipment, or a winch attachment for slopes above 20°.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is [loop closure grasping](https://arxiv.org/pdf/2505.10552), which already teaches growing a tube beneath a person and closing its end. That feature is not claimed as new. A [bistable fabric gripper](https://www.science.org/doi/10.1126/sciadv.ads8734) already uses contact to close an air leak. The asserted differences are: circulating the closed growth tubes as load-bearing tracks around the casualty; depositing a peel-away liner that remains stationary; and steering with vacuum-vented pouches armed individually by eversion. The searches surfaced no document describing this combination. They were limited, relied on excerpts, and do not establish patentability.

## References & Prior Art Checks
- [NASA, Lunar Rescue System winners](https://www.nasa.gov/directorates/stmd/prizes-challenges-crowdsourcing-program/center-of-excellence-for-collaborative-innovation-coeci/coeci-news/nasas-lunar-rescue-system-challenge-supports-astronaut-safety)
- [Popular Science, challenge requirements](https://www.popsci.com/science/nasa-lunar-rescue-system/)
- [Loop closure grasping](https://arxiv.org/pdf/2505.10552)
- [Bistable fabric mechanism](https://www.science.org/doi/10.1126/sciadv.ads8734)
- [Lunar EVA rescue-system paper](https://www.researchgate.net/publication/399849905_Design_of_a_Rescue_System_for_Lunar_EVA_Emergency_Transport) (search listing only; full text not reviewed)
- Recalled, not searched: ESA LESA; pouch-motor vine robots; standard lunar-soil traction relations.

**Prior art searched:**
1. "NASA South Pole Safety Lunar Rescue System challenge winner VERTEX self-deploying motorized stretcher requirements 2 km 20 degree slope single astronaut". Used: NASA, Popular Science, ResearchGate listing.
2. "everting vine robot grows under person loop closure grasping lift patient transfer inflated tube sling". Used: arXiv 2505.10552.
3. "thigmotropic tendril soft robot contact-triggered pneumatic vent hole blocked by touch passive curling everting tube pouch actuator without electronics". Used: Science Advances ads8734.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/touch-steered-tendrils-that-grow-beneath-a-fallen-moonwalker-and-become-rescue-litter-tracks)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-touch-steered-tendrils-that-grow-beneath-a-fallen-moonwalker-and-become-rescue-litter-tracks)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-touch-steered-tendrils-that-grow-beneath-a-fallen-moonwalker-and-become-rescue-litter-tracks)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Touch-Steered-Tendrils-That-Grow-Beneath-a-Fallen-Moonwalker-and-Become-Rescue-Litter-Tracks.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Touch-Steered-Tendrils-That-Grow-Beneath-a-Fallen-Moonwalker-and-Becom.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Touch-Steered-Tendrils-That-Grow-Beneath-a-Fallen-Moonwalker-and-Bec.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/YUwOq8BxI1BUOCl5FBQkfnh_CwkApFxrhaoxtXUF5Ks)
- [View Implementation Guide on Arweave](https://arweave.net/QiCeSRg5RF5rdRZieaDcPu-HPPA_cloGZQRviKz4IHo)

**Suggested Citation:**
> Unpatentable.org (2026). *Touch-Steered Tendrils That Grow Beneath a Fallen Moonwalker and Become Rescue Litter Tracks.* Defensive Publication Series.
> https://unpatentable.org/innovation/touch-steered-tendrils-that-grow-beneath-a-fallen-moonwalker-and-become-rescue-litter-tracks

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Life Support",
  "published": "2026-12-29",
  "arweave_main_tx": "YUwOq8BxI1BUOCl5FBQkfnh_CwkApFxrhaoxtXUF5Ks",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "QiCeSRg5RF5rdRZieaDcPu-HPPA_cloGZQRviKz4IHo",
  "value_unlocked": "$12B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
