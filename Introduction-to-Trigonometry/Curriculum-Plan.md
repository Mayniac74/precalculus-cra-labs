# Pre-Calculus Long-Range CRA Curriculum Plan

**Unified Unit: Introduction to Trigonometry & Trigonometric Functions**\
**Author:** Robert Mayne\
**GitHub Folder:** `Introduction-to-Trigonometry/`\
**Alignment:** Textbook Sequence, Unit Quiz 1 (Lesson 5), & Summative Unit Test (Lesson 12)

---

## Pedagogical Framework

Every lesson replaces static slide presentations with a **Concrete → Representational → Abstract (CRA)** learning loop:

1. **Concrete & Representational Lab:** Students manipulate geometric, physical, or wave models first in an interactive HTML/JavaScript simulation (and hands-on templates where appropriate) to build visual and spatial intuition.
2. **Abstract Formalization:** Simulations enforce formal mathematical vocabulary, exact symbolic values (radicals and $\pi$-fractions), and immediate student verification checks.
3. **Paired Student Mission Log:** Every simulation pairs with a print-ready black-and-white worksheet (and Google Docs-compatible log) with structured workspaces for sketching, derivation, and practice.

---

## Module A: Right Triangles, Radians & The Unit Circle (Lessons 1–5)

### **Lesson 1: Coordinate Trigonometry & Radar Contact Fixes** *(Completed)*

* **Narrative Hook:** *Operation Navigation: USS Virginia (SSN-774)* stationed at $(0,0)$ in Block Island / Long Island Sound.
* **CRA Progression:**
  * **Concrete/Representational:** Plotting coastal radar contacts in Quadrants I–IV, dropping reference right triangles to the East–West ($x$) axis, and shrinking slant range $r \rightarrow 1$.
  * **Abstract:** Pythagorean Theorem ($x^2 + y^2 = r^2$), inverse trig for reference angles ($\theta_{\text{ref}}$), special right triangles ($30^\circ\text{-}60^\circ\text{-}90^\circ$, $45^\circ\text{-}45^\circ\text{-}90^\circ$), and Unit Circle definitions $\cos\theta = x$, $\sin\theta = y$.
* **Legacy Materials Integrated:** `Unit 4 Intro to Trigonometry.pptx` (Slides 1–10), `Intro to Trig Stations` (Stations 1–5).

### **Lesson 2: Radians, Arc Length & Rotational Motion** *(Completed)*

* **Narrative Hook:** Wrapping physical radius-length Wikki Stix around sonar range rings ($r = 4, 5, 6, 7\text{ cm}$).
* **CRA Progression:**
  * **Concrete:** Constructing $1\text{ radian}$ physically ($s = r$), discovering $\pi\text{ rad} = 180^\circ$ and $2\pi\text{ rad} = 360^\circ$ across circles of different sizes.
  * **Representational:** Digital Radius Wrapper and fraction-sense partitions ($\frac{\pi}{6}, \frac{\pi}{4}, \frac{\pi}{3}, \frac{\pi}{2}$).
  * **Abstract:** Arc length ($s = r\theta$), tangential velocity ($v = r\omega$), and exact degree–radian conversions.
* **Legacy Materials Integrated:** `Intro to Trig Stations` (Station 6).

### **Lesson 3: All 6 Trigonometric Functions, Coterminal & Negative Angles** *(Next Up)*

* **Narrative Hook:** Multi-bearing sonar tracking with clockwise (negative) and multi-revolution (coterminal) sweeps.
* **CRA Progression:**
  * **Concrete/Representational:** Interactive Unit Circle & Reference Triangle Explorer where students trace positive/negative rotations (e.g., $-\frac{\pi}{6}, \frac{11\pi}{4}, -495^\circ$), identify quadrants/quadrantal axes, and see all 6 geometric ratios update live.
  * **Abstract:** Reciprocal definitions ($\csc\theta = \frac{1}{y}$, $\sec\theta = \frac{1}{x}$, $\cot\theta = \frac{x}{y}$), quotient identities ($\tan\theta = \frac{y}{x} = \frac{\sin\theta}{\cos\theta}$), undefined quadrantal values, and coterminal angle families ($\theta \pm 2\pi k$).
* **Legacy Materials Integrated:** `Intro to Trig Stations` (Station 7), `Unit Circle Practice Drawings.docx.pdf`, `Unit 4 Intro to Trigonometry.pptx` (Slides 11–18).

### **Lesson 4: Exact Trigonometric Fluency & Identity Connections**

* **CRA Progression:**
  * **Representational:** Interactive "Unit Circle Speed & Exact Value Trainer" (no-calculator radical/fraction builder with quadrant sign diagnostics and reference-triangle visualizer).
  * **Abstract:** Evaluating multi-term exact expressions (e.g., $\tan(225^\circ) + 6\cos(240^\circ)$, $\sec^2(\frac{11\pi}{6})$), Pythagorean identity verification ($\sin^2\theta + \cos^2\theta = 1$), and SAT/ACT-style right-triangle/cofunction warmups ($\sin 50^\circ = \cos 40^\circ$).
* **Legacy Materials Integrated:** `Unit 5 Review Answer Key.pdf` (#1a–r), `Unit 4 Intro to Trigonometry.pptx` (Slides 19–22).

### **Lesson 5: Mid-Unit Checkpoint — Unit Circle & Exact Evaluation Quiz**

* **Assessment:** Paired review station + formal assessment aligned to `Precalc H Trig Quiz 1.docx.pdf` (labeling $r=1$ special right triangles, sketching reference triangles with signed legs in proper quadrants, and evaluating all 6 trig functions without a calculator).

---

## Module B: Graphing Trigonometric Functions (Lessons 6–9)

* **CRA Progression:**
  * **Concrete/Representational:** Interactive "Unit Circle Unwrapper" simulation that rolls the vertical height ($y = \sin\theta$) and horizontal projection ($x = \cos\theta$) from the Unit Circle onto the Cartesian coordinate plane in real time.
  * **Abstract:** Key parent properties—domain $(-\infty, \infty)$, range $[-1, 1]$, period $2\pi$, midline $y = 0$, amplitude $1$, and the 5-point quarter-period anchor pattern.
* **Legacy Materials Integrated:** `Unit 4 Intro to Trigonometry.pptx` (Slide 23).

### **Lesson 7: Amplitude, Midline, Period & Phase Shift Transformations**

* **CRA Progression:**
  * **Representational:** Interactive Sinusoidal Wave Synthesizer for $f(x) = a\sin[b(x - c)] + d$ and $f(x) = a\cos[b(x - c)] + d$ with live quarter-period tick markers, midline dashed guide, and factored-form toggle ($bx - c \rightarrow b(x - \frac{c}{b})$).
  * **Abstract:** Calculating amplitude $|a|$, $x$-axis reflections ($a < 0$), period $P = \frac{2\pi}{|b|}$, horizontal phase shift $c$, midline $y = d$, range $[d - |a|, d + |a|]$, and graphing two full periods accurately.
* **Legacy Materials Integrated:** `Graphing Trig 2.docx.pdf` (#1–4), `Unit 5 Review Answer Key.pdf` (#2–5).

### **Lesson 8: Reverse Engineering — Writing Equations from Graphs & Descriptions**

* **CRA Progression:**
  * **Representational:** Interactive "Wave Matching Lab" where students inspect a target sinusoidal graph (or key extrema/midline crossings), determine midline $d$, amplitude $|a|$, half-period/period $\rightarrow b$, and choose between sine/cosine models with or without phase shifts.
  * **Abstract:** Writing equivalent sine and cosine equations from graphs and verbal feature descriptions (e.g., max at $(0,5)$ and min at $(2\pi, -5)$, or midline crossing at $(0, -2)$).
* **Legacy Materials Integrated:** `Graphing Trig 2.docx.pdf` (#5a–h), `Unit 5 Review Answer Key.pdf` (#6a–h).


* **CRA Progression:**
  * **Representational:** Interactive "Asymptote & Reciprocal Explorer" overlaying $y = \csc(x)$ on $y = \sin(x)$ and $y = \sec(x)$ on $y = \cos(x)$, plus visualizing the tangent line $\tan\theta = \frac{\sin\theta}{\cos\theta}$ on the Unit Circle to reveal why vertical asymptotes occur whenever the denominator equals $0$.
  * **Abstract:** Domain restrictions, vertical asymptote equations, period ($\pi$ for $\tan/\cot$, $2\pi$ for $\sec/\csc$), and key anchor points.
* **Legacy Materials Integrated:** `Unit 4 Intro to Trigonometry.pptx` (Slide 29 Summary: Graphing $\csc, \sec, \tan, \cot$).

---

## Module C: Periodic Modeling & Summative Unit Assessment (Lessons 10–12)

### **Lesson 10: Real-World Periodic Modeling (Tides, Ferris Wheels & Oscillations)**

* **CRA Progression:**
  * **Concrete/Representational:** Interactive "Periodic Phenomena Simulator" featuring visual models for Narragansett Bay / Myrtle Beach tides, Ferris wheels (1893 Chicago Expo & Ain Dubai), bicycle pedals, and clock hands—linking physical max/min/timing directly to sinusoidal parameters.
  * **Abstract:** Building $h(t)$ or $d(t)$ from context, evaluating height/depth at a given time $t$, and solving for the first three times a target height is reached using inverse trig and wave symmetry.
* **Legacy Materials Integrated:** `Graphing Trig 2.docx.pdf` (#6–7), `Unit 5 Review Answer Key.pdf` (#7–11), `Unit 4 Intro to Trigonometry.pptx` (Slides 25–28).

### **Lesson 11: Comprehensive Unit Review Lab (Aligned to Summative Unit Test)**

* **Format:** Multi-part interactive review & print-ready packet mirroring every section of `Precalc H Unit 5 Review Answer Key.pdf`:
  1. Exact trig evaluation & coterminal angles (no calculator)
  2. Graphing two full periods with key features, domain, and range
  3. Writing sinusoidal equations from graphs and verbal descriptions
  4. Multi-question real-world periodic modeling applications

### **Lesson 12: Summative Unit Assessment**

* **Assessment:** Comprehensive unit test covering right-triangle & unit-circle trigonometry, radian measure, exact evaluation, sinusoidal/reciprocal graphing, equation writing, and real-world modeling.