# Appendix F.9 / F.x  
## Boundary Stability Index (BSI)

This appendix provides the formal mathematical, conceptual, and operational specification of the **Boundary Stability Index (BSI)** — a composite indicator designed to measure the dynamic stability of societal, institutional, and cross-border boundaries under stress.

BSI functions as the primary evaluative instrument of the **Boundary OS** framework, enabling both diagnostic assessment and policy simulation without delegating agency or judgment to AI systems.

---

## 1. Purpose and Scope

The Boundary Stability Index (BSI) is designed to:

- Quantify *boundary stress* across material, physiological, affective, narrative, and institutional layers
- Detect early-stage instability (“tremors”) prior to visible crisis
- Enable **policy simulation** (if–then analysis) without prescriptive automation
- Support ethical, non-dominant AI mediation in governance contexts

BSI is explicitly **not** a risk score, threat index, or predictive enforcement tool.

---

## 2. Conceptual Foundation

BSI operationalizes three core principles of Boundary OS:

1. **Multi-layer Boundary Reality**  
   Boundaries are not static lines but dynamic membranes across five interacting layers.

2. **Responsive Security**  
   Stability emerges from tuning and repair, not exclusion or hard containment.

3. **Human-Centered Agency**  
   AI systems may detect, translate, and visualize — but never decide or enforce.

---

## 3. Mathematical Definition

The Boundary Stability Index is defined as a weighted aggregation of five normalized layer scores:

\[
\mathrm{BSI} = \sum_{i=1}^{5} w_i \cdot L_i
\]

Where:

- \( L_i \in [0,1] \) represents the stability score of Layer *i*
- \( w_i \) represents the policy-defined weight of Layer *i*
- \( \sum w_i = 1 \)

### Layer Definitions

| Layer | Symbol | Description |
|------|--------|-------------|
| Material | \(L_1\) | Infrastructure load, physical capacity, logistics |
| Physio-Sensory | \(L_2\) | Health stress, biometric strain, sensory overload |
| Affective | \(L_3\) | Anxiety, hostility, trust erosion |
| Narrative | \(L_4\) | Semantic coherence, misinformation density |
| Social/Institutional | \(L_5\) | Legal resilience, governance adaptability |

---

## 4. Layer Scoring Methodology

Each \(L_i\) score is computed through:

- Indicator normalization
- Threshold-based saturation control
- Temporal smoothing to prevent reactive oscillation

Detailed equations and indicator mappings are provided in `math.tex`.

---

## 5. Interpretation Guidelines

| BSI Range | Interpretation |
|----------|----------------|
| 0.80 – 1.00 | Stable, adaptive boundary |
| 0.60 – 0.79 | Latent stress detected |
| 0.40 – 0.59 | Active instability |
| < 0.40 | Boundary rupture risk |

BSI values must always be interpreted **contextually** and in conjunction with layer-level diagnostics.

---

## 6. Ethical Safeguards

To maintain non-dominant AI mediation:

- AI systems may **compute and visualize** BSI
- AI systems may **not recommend policy actions**
- All intervention decisions remain human-governed
- All automated outputs are auditable and reversible

---

## 7. Dataset Specification

This appendix includes a **Synthetic BSI Dataset v0.1**, designed for:

- Model validation
- Visualization testing
- Policy simulation prototyping

> This dataset does **not** represent real populations.

Dataset location:
