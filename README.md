# Exudate-Assayed Squeeze Segregation Press for Removing Lead from Scrap Aluminium Cookware Melts

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Distributed Manufacturing](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=distributed-manufacturing)

---

### Why We Invented This Technology
Small backyard foundries across Africa, South and Southeast Asia and Central America melt mixed scrap (engine parts, cans, radiators, electronics) into the cheap aluminium pots that low-income families cook in every day, with no way to know or control what is in the melt. In published tests, about a third of 42 such pots from ten countries leached more than 1 µg of lead per serving (up to 1,426 µg), and every pot tested in Cameroon leached lead; pot makers also show raised blood lead. No source gives a population count, but the practice is described as widespread, so my estimate is that exposure plausibly reaches hundreds of millions of people, with the heaviest cost falling on children as permanent IQ loss. Nobody is acting because the foundries are informal, the harm is slow and invisible, and existing alloy analysers cost far more than a workshop earns in a year; meanwhile scrap is getting dirtier as e-waste and battery scrap grow, so the next 5-15 years are the window before another generation of contaminated pots is in kitchens.

### The Innovation
## Abstract
A retrofit press-and-die process removes lead from scrap aluminium at the bar-casting stage of informal cookware supply chains. Melt is frozen directionally in a heated, mesh-floored die. When a fused calorimetric estimate shows 8–25% liquid remaining, a hydraulic ram expels that liquid. It carries the lead, cadmium, tin and bismuth, which are nearly insoluble in solid aluminium. The expelled exudate is both the reject stream and a 4–12× enriched, homogenised assay sample, so cheap electrochemical sensors can certify the retained cake. Press timing follows a chance-constrained optimal switching policy, and pass count follows dynamic programming. Modelled lead reduction is about 4× per pass at about 88% yield (model estimate, not test data).

## Background & Prior Work
Field studies document lead leaching from artisanal pots (Weidenhamer et al., Cameroon, 2014; later multi-country work). A Ghana study describes a two-melt chain, recycler bars then pots, and found that scrap sorting alone did not stop metal transfer to food. In my search, XRF was the only detection method reported, and no foundry-level removal method appeared.

Lead is nobler than aluminium, so fluxing cannot oxidise it out. Vacuum distillation is rated about TRL 4 in the International Aluminium Institute mapping study. Fractional crystallisation (Alcoa process, cooled-finger and layer methods) targets Fe, Si and Cu.

The closest prior art is semi-solid squeezing:
- Backward extrusion of semi-solid alloy (Cho, Sugiyama, Yanagimoto, 2015–2016).
- Filter-pressing trials in a Brunel thesis, after Lux and Flemings.
- Super-gravity rheorefining of 7075.

These are open-loop laboratory processes on known alloys, aimed at alloying elements. None found uses the expelled liquid as the assay, or controls to a toxic-element limit in unknown mixed scrap.

## Competitive Landscape & Strategic Edge
Current responses are handheld XRF screening (instruments costing tens of thousands of dollars), scrap sorting, anodising or coating, and substitution with rolled stock. All are outside informal bar-makers' means or leave the melt untouched. Industrial refiners ignore the niche because lead is a trace tramp element and their segregation processes chase Fe and Si, which needs large rejects.

The blind spot is that Pb, Cd, Sn and Bi have near-zero solid solubility in aluminium. Only the final 10–15% of liquid must be rejected, and the alloy need not be purified of Si or Cu. That raises yield far above conventional fractional crystallisation. Public-health teams lack solidification metallurgy, and metallurgists lack the cookware brief. The hardware is a 20–50 t shop press plus a die.

## Core Concept
**Physical basis.** During freezing, elements with partition coefficient k≈0 stay in the liquid. With liquid fraction f remaining, liquid concentration is c_L ≈ C0/f. Pressing at f* and leaving a trapped liquid fraction ε gives cake concentration C_cake = C0·ε/[f*(1−f*+ε)] and yield Y = 1−f*+ε. For f*=0.15 and ε=0.03, C_cake ≈ 0.23·C0 at 88% yield. Two passes give about 0.05·C0 at 77%. These are model values for assumed ε; ε of 2–6% is an estimate needing measurement.

**Apparatus (existing components).** The die is steel, 150–250 mm bore, and takes a 1.7–4.7 kg puck 40 mm thick.
- **Die floor:** a perforated support plate (3 mm holes) carries a boron-nitride-coated stainless mesh or woven glass foundry filter cloth with 0.2–0.4 mm apertures.
- **Base heating:** the base is held 20–40 K above the melt's solidus by thermal mass, insulation or a 1–2 kW band heater.
- **Ram:** the ram face starts at 200–300 °C, so freezing proceeds top-down toward the drain. Gravity also moves dense lead-rich liquid that way.
- **Capillary valve:** the mesh retains melt under gravity and opens only under ram pressure, so no shutter is needed.
- **Instrumentation:** one sheathed type-K thermocouple in the puck, paired thermocouples at 2 and 10 mm depth in ram and base (heat flux q = k_steel·ΔT/Δx), a ram load cell, a displacement sensor, and a load cell under the exudate tray. A microcontroller samples at 5–10 Hz.

**Sensor fusion for liquid fraction.** Mixed scrap has unknown composition, and during a eutectic arrest the liquid fraction changes at constant temperature. Temperature alone therefore cannot locate f. An extended Kalman filter carries the state [f_l, T, interface conductance, permeability scale d, ε]. The enthalpy balance is

f_l(t) = 1 − [∫(q_top+q_base)·A dτ + Q_side − m·c_p·(T_0 − T)] / (m·L_eff).

A first "scout" puck from each melt is frozen fully without pressing. It calibrates L_eff and Q_side and records liquidus, arrests and solidus. During pressing, tray mass and ram displacement update the estimate through a Darcy/Kozeny–Carman flow model:

ṁ_e = ρ·A·K·(P − P_cap)/(μ·H), with K = f_l³·d²/[180·(1−f_l)²].

Trapped liquid follows as ε̂ = f̂_l(t_end), the fused estimate of liquid still in the cake when flow stops.

**Optimal control.** In this reduced model, exudation is affine in ram pressure P ∈ [0, P_max] and the cost is linear in expelled mass. The Hamiltonian is then linear in P, so the optimal input is bang-bang with one switch. Pressure stays at zero until f̂_l = f*. It then goes to P_max (5–20 MPa, estimate) until exudate flow falls below about 1% of its peak, or base temperature comes within 5 K of solidus. A hand-pump operator needs only a "press now" lamp.

The switching point f* is the smallest value satisfying three constraints:
1. **Chance constraint:** P(C_cake > C_lim) ≤ 0.05 under the posterior for C0 and ε. C_lim is configurable, for example 100 ppm.
2. **Saturation constraint:** f* ≥ C0,upper/c_sat. This keeps c_L below the level where a second, lead-rich liquid forms droplets that solid can engulf. The design value is c_sat ≈ 0.5 wt%. The binary Al–Pb monotectic liquid is about 1.4 wt% as recalled, and multicomponent values need measurement.
3. **Connectivity floor:** f* ≥ about 0.08 (estimate).

Pass count comes from the dynamic programme V_n(C) = min_f {(f−ε) + λ_E + V_{n+1}(C·ε/[f(1−f+ε)])}, where λ_E prices remelt fuel and time.

**Exudate assay and certification.** The exudate is a mixed liquid composite of the lead-bearing phase from the whole puck. This avoids the sampling error of drilling a solid in which lead sits as discrete particles. It is enriched by 1/f*, so 100 ppm in the melt becomes about 0.07–0.1 wt%.

The assay uses about 50 mg of filings, acid-digested and diluted into acetate buffer. Lead is read by square-wave anodic stripping voltammetry on disposable screen-printed electrodes with an open-source potentiostat, using standard addition. Enrichment allows 100–1000× dilution, which suppresses Al and Cu matrix effects. A rhodizonate colour spot gives a go/no-go backup.

Three estimates of cake lead are fused:
- **Direct:** Ĉ_cake = ε̂·c_final-drip/(1−m_e/m_0), from a separately caught final-drip sample.
- **Mass balance:** C0·m_0 − ∫c dm_e.
- **Check assay:** a direct reading on the remelted cake.

Disagreement beyond 2σ flags occluded lead or sensor fault and forces another pass or diversion.

**Workflow.** Scout puck and exudate assay take about 10 minutes (estimate). If the upper bound on C0 is below C_lim/2, the melt is cast directly with no yield loss. Otherwise all metal is cast as pressed pucks at the bar-making stage. That replaces ordinary bar casting, so the first pass adds no remelt. Exudate is cast into notched, visibly marked ingots for non-food castings or sale to secondary smelters.

**Optional embodiment.** After pressing, the base heater partially remelts the cake by a further 5–8% liquid to dilute trapped liquid before a second squeeze. The model gives about 12× reduction at 82% yield in one die cycle. The risk is non-uniform remelting, so this is secondary.

## Physics & Logical Feasibility
- **Capillary valve:** threshold ≈ 4γ/d = 4×0.9 N/m ÷ 0.3 mm ≈ 12 kPa, against a 40 mm metal head of about 0.9 kPa. The mesh holds until pressed.
- **Press force:** 10 MPa on a 150 mm puck needs about 18 t, and on 250 mm about 50 t. Both are within shop-press range.
- **Drainage:** at f=0.1 and d=100 µm, K ≈ 7×10⁻¹⁴ m², giving superficial velocity of order 10 mm/s at 10 MPa. Drainage is limited by skeleton compaction, not permeability.
- **Freezing time:** a coated die with a hot base gives an estimated 3–8 minutes, slow enough for 5–10 Hz estimation.
- **Mass conservation:** lead leaves only in exudate.

Critical assumptions are that most lead stays in interconnected liquid and is not occluded inside dendrites, and that ε stays in single-digit percent. Fe, As and Sb form solid compounds and are not removed.

## Implementation Readiness & Key Constraints
- **Year 1–2:** bench trials on synthetic Al–Si–Cu melts doped with 100–5000 ppm Pb and Cd. Measure ε, occlusion and c_sat, and validate the estimator against laboratory analysis.
- **Year 2–4:** build an open hardware and firmware kit and run pilots with bar-makers' associations. Kit cost is an estimated US$2–5k, mostly press and die set.
- **Year 4–8:** regional die fabrication, electrode supply and audit laboratories.

Dependencies are consistent die preheat in crude furnaces, mesh life, electrode logistics, and a buyer for exudate ingots. Programme cost is an estimated US$30–80 million, far below the ceiling. Each extra pass costs a remelt, roughly 1–2 kWh of fuel per kg in inefficient crucibles (estimate).

## Utility & Purpose
The system gives informal bar-makers and pot-casters a way to measure and remove lead with tools they can maintain. Beneficiaries are households using cast aluminium pots, foundry workers and public-health agencies. Immediate uses are screening each melt, upgrading contaminated melts to pot-grade bars, and issuing batch records that market inspectors can audit. Cadmium, tin and bismuth leave by the same route. Clean melts pass untouched, so costs fall only on contaminated batches.

## Potential Applications & Impact
Beyond cookware, the same press could polish secondary aluminium for food packaging, strip lead and bismuth from free-machining scrap, and serve as a low-cost assay preconcentrator for scrap dealers. The fused liquid-fraction estimator applies to rheocasting and semi-solid forming of uncharacterised alloys.

For distributed manufacturing, it makes a certified-feedstock node possible at neighbourhood scale. Small foundries could buy tested bars without sending metal to distant refiners. Longer term, routine exudate data would map lead in regional scrap streams and show regulators where e-waste leaks into household metal. Open publication keeps the control logic and die design free for local fabricators.

## Market/Adoption Feasibility (If Applicable)
Adoption depends on yield loss and price. A 12% reject on contaminated melts is tolerable only if exudate ingots sell near scrap value and certified bars earn a premium or regulatory preference. Enabling factors are the existing bar-then-pot supply chain, widely available shop presses, cheap open-source potentiostats and growing cookware-lead regulation. Barriers are operator training, electrode supply, fuel for extra passes and trust in certificates. Association-owned shared presses at bar-making hubs are the likeliest entry point, at an estimated 30–45 kg/h per four-die station.

## Risk & Counterarguments
- **Occlusion:** lead trapped inside dendrites or engulfed droplets could cap removal well below the model.
- **Trapped liquid:** ε may exceed 6% in oxide-laden scrap.
- **Mesh clogging:** oxide films could block the mesh.
- **Sensing errors:** tin interferes with stripping voltammetry in chloride media, and the latent-heat calibration drifts if composition changes mid-melt.
- **Leakage of reject metal:** exudate ingots are lead-enriched and could re-enter cookware unless marked and tracked.
- **Safety:** pressing semi-solid metal needs splash skirts and dry tooling.
- **Scope:** the process leaves aluminium, arsenic and iron leaching unaddressed.
- **False assurance:** a certificate could mislead if audits lapse.

## Open Questions & Future Research Directions
- What fraction of lead is occluded, as a function of cooling rate and grain size?
- What is the lead saturation limit of multicomponent eutectic liquids at 500–580 °C?
- Does grain refinement or mild vibration reduce ε?
- Can in-die partial remelt washing be made uniform?
- How well does the bang-bang policy hold under a full compaction model?
- Would exudate lead content justify recovery?
- Can low-cost spark emission replace wet assay?
- Can pressing be combined with pot preforming to save a remelt?

## Novelty Threshold Justification
**Medium Novelty.** The squeeze-segregation physics is published: [Cho et al. via this review](https://iopscience.iop.org/article/10.1088/2053-1591/ac5b03), a [Brunel thesis](https://bura.brunel.ac.uk/bitstream/2438/22849/1/FulltextThesis.pdf), and [super-gravity rheorefining](https://www.mdpi.com/2075-4701/8/9/701). I therefore narrowed the claim to four elements:
1. Using the exudate as an enriched composite assay, with a trapped-liquid certification estimator.
2. Fused calorimetric liquid-fraction estimation that permits pressing inside eutectic arrests of unknown scrap.
3. Chance-constrained bang-bang switching with a second-liquid saturation constraint and pass-count dynamic programming.
4. Targeting k≈0 toxic elements at bar-making scale.

Three searches found none of these, which is not proof of absence.

## References & Prior Art Checks
- Weidenhamer et al. 2014, cookware lead in Cameroon: https://www.sciencedirect.com/science/article/abs/pii/S0048969714010316
- Ghana artisanal cookware study, 2022: https://docs.okinternational.org/Metal-exposures-artisanal-cookware-2022-j4xg.pdf
- Review of recycled aluminium pots: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7495850/
- Melt refining review, describing Cho et al.: https://iopscience.iop.org/article/10.1088/2053-1591/ac5b03
- Brunel thesis: https://bura.brunel.ac.uk/bitstream/2438/22849/1/FulltextThesis.pdf
- Super-gravity rheorefining: https://www.mdpi.com/2075-4701/8/9/701
- IAI mapping study: https://international-aluminium.org/wp-content/uploads/2024/04/Mapping-Study_Full-Report_Final.pdf
- From recall: Cho, Sugiyama, Yanagimoto, Materials Transactions 57(3), 2016; Kozeny–Carman relation; Newtonian cooling-curve analysis.

**Prior art searched:**
1. "semi-solid squeezing purification aluminium scrap tramp elements liquid phase separation compression Yanagimoto" — used the IOP review, Metals 2018 8(9) 701 and the Brunel thesis.
2. "removal of lead from molten aluminium scrap fractional crystallization OR "vacuum distillation" OR "semi-solid" Pb removal aluminum recycling" — used the IAI mapping study and the Brunel thesis. No Pb-from-Al squeezing data found.
3. "artisanal aluminium cookware lead contamination foundry intervention low-cost lead detection removal scrap melt" — used Weidenhamer 2014, the Ghana 2022 study and the PMC review. No foundry-level removal method found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/exudate-assayed-squeeze-segregation-press-for-removing-lead-from-scrap-aluminium-cookware-melts)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-exudate-assayed-squeeze-segregation-press-for-removing-lead-from-scrap-aluminium-cookware-melts)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-exudate-assayed-squeeze-segregation-press-for-removing-lead-from-scrap-aluminium-cookware-melts)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Exudate-Assayed-Squeeze-Segregation-Press-for-Removing-Lead-from-Scrap-Aluminium-Cookware-Melts.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Exudate-Assayed-Squeeze-Segregation-Press-for-Removing-Lead-from-Scrap.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Exudate-Assayed-Squeeze-Segregation-Press-for-Removing-Lead-from-Scr.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/munYGyahy_YEb41obGFNzT13li-nJqY0CoyuZHBju64)
- [View Implementation Guide on Arweave](https://arweave.net/yV7aFvQueQ7qeGvX0hJ--CmY0RYQjgeNirld2XlUUgA)

**Suggested Citation:**
> Unpatentable.org (2026). *Exudate-Assayed Squeeze Segregation Press for Removing Lead from Scrap Aluminium Cookware Melts.* Defensive Publication Series.
> https://unpatentable.org/innovation/exudate-assayed-squeeze-segregation-press-for-removing-lead-from-scrap-aluminium-cookware-melts

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Distributed Manufacturing",
  "published": "2026-12-11",
  "arweave_main_tx": "munYGyahy_YEb41obGFNzT13li-nJqY0CoyuZHBju64",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "yV7aFvQueQ7qeGvX0hJ--CmY0RYQjgeNirld2XlUUgA",
  "value_unlocked": "$19B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
