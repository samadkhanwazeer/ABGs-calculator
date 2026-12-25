# Arterial Blood Gas (ABG) Analysis & Clinical Decision Platform (Phase 2 Pro)

An advanced, medical-grade Arterial Blood Gas (ABG) analysis and clinical decision support system. It provides comprehensive multi-paradigm acid-base interpretation (Boston, Copenhagen, Stewart), mechanical ventilation optimization, electrolyte-pH dynamics, toxicology screening, serial trajectory tracking, and electronic health record (EHR) progress note export.

---

## 🌟 Clinical Capabilities

### 1. Traditional Boston & Henderson-Hasselbalch (6-Step Method)
- **Step 1: pH Status** — Acidemia ($< 7.35$), Alkalemia ($> 7.45$), or Normal ($7.35 - 7.45$).
- **Step 2: Primary Disorder** — Respiratory Acidosis/Alkalosis, Metabolic Acidosis/Alkalosis, or Mixed primary disturbances.
- **Step 3: Compensation Check**:
  - *Winter's Formula* (Metabolic Acidosis): $\text{Expected } PaCO_2 = (1.5 \times [HCO_3^-]) + 8 \pm 2\text{ mmHg}$.
  - *Metabolic Alkalosis*: $\text{Expected } PaCO_2 = 40 + 0.7 \times ([HCO_3^-] - 24) \pm 2\text{ mmHg}$.
  - *Acute vs. Chronic Respiratory Acidosis*: $\Delta [HCO_3^-] = +1.0$ (acute) or $+3.5$ (chronic) per $10\text{ mmHg} \uparrow PaCO_2$.
  - *Acute vs. Chronic Respiratory Alkalosis*: $\Delta [HCO_3^-] = -2.0$ (acute) or $-5.0$ (chronic) per $10\text{ mmHg} \downarrow PaCO_2$.
- **Step 4: Anion Gap & Albumin Correction**:
  - $AG_{\text{corr}} = [Na^+] - ([Cl^-] + [HCO_3^-]) + 2.5 \times (4.0 - \text{Albumin})$.
  - Identifies **GOLDMARK / MUDPILES** (HAGMA) and **USED CARP / HARDUP** (NAGMA).
- **Step 5: Delta Ratio ($\Delta/\Delta$) & Delta Gap**:
  - $\frac{\Delta AG}{\Delta HCO_3^-} = \frac{AG_{\text{corr}} - 12}{24 - [HCO_3^-]}$. Identifies hidden mixed metabolic alkalosis or concomitant normal anion gap metabolic acidosis.
- **Step 6: Alveolar Gas Mechanics & ARDS Staging**:
  - Alveolar Gas Equation: $P_A O_2 = (P_{\text{atm}} - 47) \times FiO_2 - \frac{PaCO_2}{0.8}$.
  - $A\text{-}a\text{ Gradient} = P_A O_2 - PaO_2$ (Age-adjusted normal: $\frac{\text{Age}}{4} + 4$).
  - Berlin ARDS classification based on $PaO_2/FiO_2$ (P/F ratio).

### 2. Copenhagen Approach: Standard Base Excess (SBE)
- Calculated via the Van Slyke equation:
  $$SBE = 0.9287 \times \left([HCO_3^-] - 24.4 + 14.83 \times (pH - 7.40)\right) \quad (\text{mEq/L})$$
- Evaluates the true non-respiratory, metabolic component independent of $PaCO_2$ fluctuations in extracellular fluid.

### 3. Stewart-Fencl Physicochemical Analysis
- **Apparent Strong Ion Difference ($SID_a$)**:
  $$SID_a = ([Na^+] + [K^+]) - ([Cl^-] + [\text{Lactate}^-])$$
  (Normal: $40 - 44\text{ mEq/L}$; $< 38$ reflects hyperchloremic acidosis from 0.9% normal saline resuscitation).
- **Effective Strong Ion Difference ($SID_e$)**:
  $$SID_e = [HCO_3^-] + [\text{Albumin charge}] + [\text{Phosphate charge}]$$
- **Strong Ion Gap ($SIG$)**:
  $$SIG = SID_a - SID_e \quad (\text{Normal: } 0 \pm 2\text{ mEq/L})$$
  - $SIG > +2.0\text{ mEq/L}$ confirms accumulation of unmeasured organic strong anions (ketoacids, sulfates, toxic metabolites).

### 4. Ventilator Advisory & Minute Ventilation Optimizer
- Determines target ventilator setting adjustments to normalize $PaCO_2$:
  $$\text{New } RR = \frac{\text{Current } RR \times \text{Current } PaCO_2}{\text{Target } PaCO_2}$$
  $$\text{New } V_T = \frac{\text{Current } V_T \times \text{Current } PaCO_2}{\text{Target } PaCO_2}$$
- ARDSNet PEEP / $FiO_2$ titration recommendations tied directly to the patient's real-time $P/F$ ratio.

### 5. Electrolyte-pH Dynamics & Toxicology Companion
- **Potassium Transcellular Shift**: $\Delta K^+ \approx -0.6 \times \frac{\Delta pH}{0.1}$ (predicts underlying normokalemic status).
- **Ionized Calcium Alert**: Detects tetany and arrhythmia risks during severe alkalemia ($pH > 7.55$).
- **Hyperglycemia-Corrected Sodium**: $Na_{\text{corr}} = Na + 0.016 \times (\text{Glucose} - 100)$.
- **Serum Osmolar Gap**:
  $$\text{Osm}_{\text{calc}} = 2 \times [Na^+] + \frac{\text{Glucose}}{18} + \frac{BUN}{2.8} + \frac{\text{Ethanol}}{4.6}$$
  $$\text{Osmolar Gap} = \text{Osm}_{\text{measured}} - \text{Osm}_{\text{calc}} \quad (\text{Normal } < 10\text{ mOsm/kg})$$
  - Elevated Osmolar Gap ($> 10\text{ mOsm/kg}$) provides early warning for toxic alcohol ingestions (Methanol, Ethylene Glycol).

### 6. Serial ABG Progression & Vector Trajectory Tracking
- Enables dual-specimen comparison (ABG #1 Baseline vs. ABG #2 Follow-up).
- Calculates delta parameters ($\Delta pH, \Delta PaCO_2, \Delta HCO_3^-, \Delta SBE, \Delta P/F$).
- Renders a directional vector arrow on the 2D Davenport nomogram canvas illustrating therapeutic trajectory.

---

## 📁 Repository Files

```
abg-calculator/
├── index.html               # Upgraded Phase 2 responsive web application
├── abg_engine.py            # Complete multi-paradigm calculation engine
├── abg_cli.py               # Phase 2 CLI runner with serial comparison mode
├── test_clinical_suite.py   # Automated unit test suite (13 clinical cases)
└── README.md                # Comprehensive clinical & operational documentation
```

---

## 🚀 Usage Instructions

### 1. Web Application
Simply open `index.html` in any browser:
```powershell
Start-Process "C:\Users\MICRO TECH\abg-calculator\index.html"
```
- Click **"Serial Compare"** in the top bar to compare two blood gas specimens side-by-side.
- Switch between tabs: **"6-Step Boston"**, **"Stewart & SBE"**, **"Ventilator Advisory"**, **"Differentials"**, and **"EHR Note"**.

### 2. Command-Line Interface (CLI)
#### Single ABG Analysis:
```powershell
& "C:\Users\MICRO TECH\miniconda3\python.exe" "C:\Users\MICRO TECH\abg-calculator\abg_cli.py" `
  --ph 7.22 --paco2 58 --hco3 23 --pao2 62 --fio2 0.50 `
  --na 138 --cl 98 --k 4.8 --lactate 4.2 --vent-rr 12 --vent-vt 450 --target-paco2 40
```

#### Interactive Mode (Includes Serial Comparison):
```powershell
& "C:\Users\MICRO TECH\miniconda3\python.exe" "C:\Users\MICRO TECH\abg-calculator\abg_cli.py" -i
```

### 3. Automated Test Suite
Run the 13 clinical validation unit tests:
```powershell
& "C:\Users\MICRO TECH\miniconda3\python.exe" "C:\Users\MICRO TECH\abg-calculator\test_clinical_suite.py"
```

---

## 📚 Medical References
1. *Stewart PA*. Independent and dependent variables of acid-base control. *Respir Physiol*. 1978.
2. *Siggaard-Andersen O*. The acid-base status of the blood. *Munksgaard*. 1974.
3. *ARDS Definition Task Force*. Acute Respiratory Distress Syndrome: The Berlin Definition. *JAMA*. 2012.
4. *Fencl V, et al*. Diagnosis of metabolic acid-base disorders in critically ill patients: an approach based on the Stewart equation. *Am J Respir Crit Care Med*. 2000.
