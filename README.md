# Awesome Lactate Threshold Testing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources on lactate threshold testing and threshold-based training for endurance athletes and coaches — covering the physiology of lactate metabolism, testing protocols, equipment comparisons, analysis software, training zone derivation, and practical implementation.

Lactate testing is moving from elite laboratories into mainstream coaching, driven by falling equipment costs and increasing athlete interest in data-driven training. This list serves coaches, sports scientists, and serious amateur athletes navigating the field.

---

## Contents

- [The Physiology of Lactate](#the-physiology-of-lactate)
- [Key Threshold Concepts](#key-threshold-concepts)
- [Testing Protocols](#testing-protocols)
- [Lactate Analysers — Equipment Guide](#lactate-analysers--equipment-guide)
- [Analysis Methods & Zone Derivation](#analysis-methods--zone-derivation)
- [INSCYD & Power-Based Testing](#inscyd--power-based-testing)
- [Software & Data Tools](#software--data-tools)
- [Training Zone Models](#training-zone-models)
- [Landmark Research Papers](#landmark-research-papers)
- [Practical Guides & Coaching Resources](#practical-guides--coaching-resources)
- [Podcasts & Lectures](#podcasts--lectures)
- [Communities](#communities)

---

## The Physiology of Lactate

### Lactate Is Not a Waste Product

The view of lactate as metabolic waste — a fatigue-causing by-product of anaerobic exercise — was overturned by George Brooks (UC Berkeley) in 1986 with the discovery of the **lactate shuttle**.

Lactate produced by glycolytic (fast-twitch) muscle fibres is actively transported to adjacent slow-twitch fibres, the heart, liver, and kidneys, where it is oxidised as a fuel via the monocarboxylate transporter (MCT) system. At low to moderate intensities, lactate production and clearance are in equilibrium.

- [Brooks (1986) — The Lactate Shuttle During Exercise and Recovery](https://pubmed.ncbi.nlm.nih.gov/3518989/) — The foundational paper that changed understanding of lactate physiology.
- [Brooks (2018) — Lactate as a Myokine and Exerkine](https://pubmed.ncbi.nlm.nih.gov/29474440/) — Updated understanding of lactate's signalling roles beyond fuel.

### Why Lactate Rises With Intensity

As exercise intensity increases:
1. Fast-twitch fibre recruitment increases (they produce more lactate per unit of ATP than slow-twitch fibres)
2. Lactate production outpaces clearance capacity
3. Blood lactate accumulates exponentially above critical intensities

This accumulation curve is the foundation of lactate threshold testing.

---

## Key Threshold Concepts

There is significant terminological confusion in the field. These definitions reflect current consensus in exercise physiology:

### LT1 — First Lactate Threshold (Aerobic Threshold)
- The exercise intensity at which blood lactate first rises measurably above resting baseline.
- Corresponds to approximately **2.0 mmol/L** blood lactate (population average; individuals vary).
- Equivalent to: VT1 (first ventilatory threshold), "aerobic threshold," MAF heart rate.
- Physiological significance: The upper boundary of Zone 2. Training at LT1 maximises fat oxidation and mitochondrial adaptation without significant lactate accumulation.

### LT2 — Second Lactate Threshold (Anaerobic Threshold / MLSS)
- The highest exercise intensity at which blood lactate concentration remains stable over time.
- Also called: Maximal Lactate Steady State (MLSS), Onset of Blood Lactate Accumulation (OBLA, approximately 4.0 mmol/L), anaerobic threshold.
- Corresponds to approximately **4.0 mmol/L** (variable between individuals).
- Physiological significance: Lactate threshold pace/power. Corresponds to sustainable time trial intensity (~40–60 min maximal effort). This is FTP on the bike, threshold pace in running.

### VLamax (Maximal Glycolytic Rate)
- The maximum rate at which fast-twitch fibres can produce lactate via glycolysis.
- High VLamax = more anaerobic power but higher lactate production at any given aerobic intensity (raising LT1 threshold heart rate and reducing fat oxidation capacity).
- Measurable via INSCYD testing. Increasingly important metric in professional cycling.
- Athletes with high VO2 max + low VLamax have the best aerobic efficiency profile for endurance events.

---

## Testing Protocols

### Incremental Step Test (Standard)

The most common lactate testing protocol in sports science.

**Protocol:**
1. Warm-up at easy effort for 10 minutes.
2. Increase intensity in discrete stages (typically 4–5 stages).
3. Each stage: 4–5 minutes duration to allow lactate stabilisation.
4. 30-second rest between stages to collect fingertip blood sample.
5. Plot blood lactate (y-axis) vs. intensity/pace/power (x-axis).
6. Identify LT1 and LT2 from the curve.

**Stage intensities (running example, 70kg runner targeting 4:00 marathon):**
- Stage 1: 6:00/km (easy)
- Stage 2: 5:30/km
- Stage 3: 5:00/km
- Stage 4: 4:30/km
- Stage 5: 4:00/km (threshold)
- Stage 6: 3:30/km (if tolerated)

**Stage intensities (cycling, 250W FTP athlete):**
- Stage 1: 100W
- Stage 2: 150W
- Stage 3: 175W
- Stage 4: 200W
- Stage 5: 225W
- Stage 6: 250W

### 3-Point Abbreviated Test
For athletes or coaches who want a quicker field estimate with fewer blood samples.

1. Resting lactate (1.0–1.5 mmol/L baseline)
2. Easy aerobic effort (~1.5–2.5 mmol/L target)
3. Threshold effort (~3.5–5.0 mmol/L target)

Sufficient to estimate LT1 and LT2 without the full incremental protocol. Useful for periodic retesting.

### Maximal Lactate Steady State (MLSS) Protocol
The gold-standard for confirming LT2, but time-intensive (requires 2–3 separate test sessions).

- Athlete sustains a constant pace/power for 30 minutes.
- Blood lactate measured at 10 and 30 minutes.
- If lactate rises <1.0 mmol/L between 10 and 30 minutes, that intensity is at or below MLSS.
- Repeat at higher intensities until the criterion is exceeded.
- [Billat et al. (2003) — The Concept of Maximal Lactate Steady State](https://pubmed.ncbi.nlm.nih.gov/12688392/) — Definitive MLSS review.

### Ramp Test (Cycling — Power-Based)
- Power increases by 10–25W every minute until failure.
- Test takes 10–20 minutes.
- Peak power × 0.75 used as FTP estimate.
- FTP then converts to approximate LT2 via watt-to-lactate correlation (imprecise but widely used).
- Can be combined with blood draws at each stage for a hybrid protocol.

---

## Lactate Analysers — Equipment Guide

### Laboratory-Grade (Research Standard)
- **YSI 2300 STAT Plus** — Enzymatic electrode method. Gold standard for precision. ~$8,000–15,000. Used in most peer-reviewed research.
- **Biosen C-Line (EKF Diagnostics)** — High throughput, calibrated. ~$5,000–8,000. Common in sports science labs.

### Field-Portable (Coach/Athlete Use)
| Analyser | Price (USD) | Sample Volume | Accuracy | Notes |
|----------|-------------|---------------|----------|-------|
| Lactate Pro 2 (Arkray) | ~$400 | 0.3 µL | ±0.2 mmol/L | Most validated in field research. Preferred by coaches. |
| Lactate Plus (Nova Biomedical) | ~$300 | 0.7 µL | ±0.3 mmol/L | Widely available. Reasonable accuracy. |
| Lactate Scout 4 (SensLab) | ~$350 | 0.5 µL | ±0.3 mmol/L | Good reputation in European coaching circles. |
| Edge Lactate Analyser | ~$200 | 1.5 µL | ±0.4 mmol/L | Budget option. Higher variance. |
| Nova Max Plus | ~$25 | 0.6 µL | ±0.5 mmol/L | Low cost. Validated in some field studies but less consistent. |

**Strips cost:** $1.50–4.50 USD per strip. This is the ongoing cost driver for frequent testing.

- [Tanner et al. (2010) — Physiological Tests for Elite Athletes](https://www.humankinetics.com/) — Chapter-length analysis of lactate analyser validity comparison (Human Kinetics, Australian Institute of Sport).
- [Baldari et al. (2009) — Accuracy, Reliability, Linearity of Accutrend and Lactate Pro Versus EBIO Plus Analyser](https://pubmed.ncbi.nlm.nih.gov/19052927/) — Comparative validation study.

### Blood Collection
- **Fingertip lancets** — Most common site for field testing. 28-gauge safety lancets.
- **Earlobe** — Preferred in some European protocols. Requires different strip contact approach.
- **First drop discarded** — Standard practice: wipe first drop with dry gauze, sample the second drop for greater accuracy.

---

## Analysis Methods & Zone Derivation

Several mathematical methods exist for identifying threshold points from a lactate curve. Different coaches prefer different approaches.

### Visual Inspection
The simplest approach: plot the lactate curve and identify the inflection points visually. Subjective but widely used in practice.

### Dmax Method
- Identify the point on the lactate curve that is maximally distant from the line connecting the first and last data points.
- Provides a mathematical LT2 estimate without relying on a fixed mmol/L value.
- [Cheng et al. (1992)](https://pubmed.ncbi.nlm.nih.gov/1534872/) — Original Dmax paper.

### Fixed Blood Lactate Concentrations
- **LT1:** 2.0 mmol/L (approximation; true LT1 varies)
- **LT2 / OBLA:** 4.0 mmol/L (population average; trained athletes often have LT2 at higher concentrations)
- Limitation: Fixed thresholds are population averages, not individual predictors.

### Log-Log Method
- Transform both axes to logarithmic scale.
- LT1 identified at the first break point, LT2 at the second.
- More mathematically robust than visual inspection for athletes with less pronounced inflection points.

### Individual Anaerobic Threshold (IAT)
- Stegmann & Kindermann (1982) method.
- Accounts for lactate clearance rate individually.
- Less commonly used outside German-speaking sports science tradition.

---

## INSCYD & Power-Based Testing

INSCYD (INtegrated Sports physiology and performance testing) estimates metabolic parameters from power-based field tests without blood draws.

**What INSCYD measures:**
- VO2 max
- VLamax (maximal glycolytic rate)
- Lactate combustion at any exercise intensity
- Fat max (intensity of maximum fat oxidation)
- Training zone derivation (LT1, LT2)

**How it works:**
- Athlete performs 4–6 maximal efforts at varying durations (3s, 20s, 3min, 8min, 20min).
- Mathematical model solves for the underlying metabolic parameters.
- Output matches laboratory lactate test results within acceptable error margins in validation studies.

- [INSCYD White Paper — Validation Against Laboratory Methods](https://inscyd.com/validation/) — Validation data comparing INSCYD output to direct lactate measurements.
- [Sebastian Weber (INSCYD founder) on Scientific Triathlon Podcast](https://scientifictriathlon.com/) — Deep technical explanation of VLamax and its training implications.
- Used by: UAE Team Emirates (Pogačar), Ineos Grenadiers, numerous national federations.

---

## Software & Data Tools

- [Lactate Calculator (Research Tools)](https://www.scienceforsport.com/lactate-threshold/) — Online tool for inputting lactate test data and calculating thresholds using multiple methods.
- [Golden Cheetah — Lactate/CP Analysis](https://www.goldencheetah.org/) — Free open-source tool. Can model critical power, which correlates with LT2.
- [Intervals.icu — Threshold Detection](https://intervals.icu/) — Free. Automatically estimates threshold from power data. Not a substitute for actual lactate testing but useful for tracking trends.
- [Training Load Calculator — NorthLine](https://winsport.us/tools/performance/training-load-calculator) — ATL/CTL/TSB calculator for translating lactate-defined training zones into quantified weekly load and tracking fitness/fatigue balance over a training block.
- [Google Sheets Template — Lactate Curve Plotting](https://docs.google.com/spreadsheets/) — Multiple community-shared templates available; search "lactate curve google sheets."
- [R Package: lactater](https://github.com/fmmattioni/lactater) — R package for calculating lactate thresholds using multiple methods (LT1, LT2, Dmax, Log-Log) from CSV input.
- [Python: lactate-threshold](https://github.com/search?q=lactate+threshold+python) — Community implementations for lactate data analysis.

---

## Training Zone Models

Different coaches and systems derive training zones from lactate data differently. Understanding these models helps interpret conflicting zone guidance.

### 3-Zone Model (Norwegian / Seiler)
- **Zone 1:** Below LT1 (aerobic, comfortable)
- **Zone 2:** LT1 to LT2 (threshold — sustainable but demanding)
- **Zone 3:** Above LT2 (supra-threshold, anaerobic)

Used in Norwegian endurance sport tradition. Simple, robust. Underpins the "80/20" polarised model.

### 5-Zone Model (Coggan/TrainingPeaks)
- Z1: Active recovery (<55% FTP)
- Z2: Endurance (56–75% FTP)
- Z3: Tempo (76–90% FTP)
- Z4: Lactate Threshold (91–105% FTP)
- Z5: VO2max (106–120% FTP)
- Z6/7: Anaerobic capacity, neuromuscular power

Most widely used in cycling. Derives from power output relative to FTP (≈ LT2).

### 7-Zone Model (Friel)
Extends the 5-zone model. Commonly used in triathlon coaching.

---

## Landmark Research Papers

- [Brooks (1986) — The Lactate Shuttle](https://pubmed.ncbi.nlm.nih.gov/3518989/) — Overturned lactate-as-waste-product paradigm.
- [Billat et al. (2003) — The Concept of Maximal Lactate Steady State](https://pubmed.ncbi.nlm.nih.gov/12688392/) — Gold-standard MLSS protocol review.
- [San Millán & Brooks (2018) — Assessment of Metabolic Flexibility by Means of Measuring Blood Lactate](https://pubmed.ncbi.nlm.nih.gov/30110535/) — Modern framework for lactate-based training zone derivation.
- [Faude et al. (2009) — Lactate Threshold Concepts: How Valid Are They?](https://pubmed.ncbi.nlm.nih.gov/19453205/) — Critical review of threshold concept validity and terminology confusion. Required reading.
- [Cheng et al. (1992) — A New Approach for the Determination of Ventilatory and Lactate Thresholds](https://pubmed.ncbi.nlm.nih.gov/1534872/) — Original Dmax method paper.

---

## Practical Guides & Coaching Resources

- [Alan Couzens — DIY Lactate Testing for Age-Group Athletes](https://alancouzens.com/) — Most practical freely available guide to self-administered field lactate testing. Includes protocol, equipment list, and analysis approach.
- [Science for Sport — Lactate Threshold Testing Guide](https://www.scienceforsport.com/lactate-threshold/) — Clear practitioner-level explanation with calculator.
- [TrainingPeaks — Understanding Lactate Threshold](https://www.trainingpeaks.com/blog/lactate-threshold-training/) — FTP/LT2 framework explanation. Accessible.
- [Precision Nutrition — Lactate as a Fuel](https://www.precisionnutrition.com/) — Accessible explanation of lactate physiology for non-scientists.
- [Sebastian Weber — VLamax Explained (BORA-Hansgrohe Coaching)](https://inscyd.com/blog/) — Technical deep-dive on glycolytic rate and its implications for training.

---

## Podcasts & Lectures

- [San Millán on Peter Attia's The Drive — Zone 2 and Lactate (Ep. 200, 326)](https://peterattiamd.com/) — Clearest explanation of LT1 and metabolic efficiency available in audio form.
- [Sebastian Weber on TrainerRoad Podcast](https://www.trainerroad.com/podcast/) — VLamax and INSCYD deep dive.
- [Alan Couzens on Endurance Innovations](https://www.endurance-innovations.com/) — Practical coaching implementation of lactate testing.
- [Stephen Seiler — "Training Intensity Distribution" (Conference Lectures)](https://www.youtube.com/results?search_query=stephen+seiler) — How lactate testing underpins polarised training models.
- [George Brooks on IHMC STEM-Talk](https://www.ihmc.us/stemtalk/) — The lactate shuttle discoverer explains his research and its implications.

---

## Communities

- [r/AdvancedRunning — Testing Thread](https://reddit.com/r/AdvancedRunning) — Periodic discussion on lactate testing experiences and protocols.
- [Slowtwitch Forums — Physiology & Training](https://www.slowtwitch.com/forum/) — High-level triathlon coaching and physiology discussions including lactate testing.
- [TrainerRoad Forum — Science of Training](https://www.trainerroad.com/forum/) — Cycling community with active threshold testing discussions.
- [Alan Couzens Newsletter](https://alancouzens.com/) — Regular articles on lactate-based training for triathletes.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Resources should address lactate physiology, testing methodology, or threshold-based training. General "how to train" resources without lactate specificity belong in other lists.

---

## License

[CC0 1.0](LICENSE) — Public domain.

---

*Last updated: 2025-11-19. Open-source resource. Not affiliated with any testing service, equipment manufacturer, or coaching platform.*
