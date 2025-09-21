### **Composer's Guide: `rr_icv` – Sculpting Melodic and Harmonic DNA**

### **Introduction**

At the heart of algorithmic composition lies the ability to define not just the notes, but the rules that govern their relationships. The `rr_icv` object is a powerful tool within the Pdida library designed for precisely this purpose: it acts as a **stochastic interval generator**, allowing the composer to define the probabilistic "DNA" that will shape melodic contours and harmonic textures.

Instead of specifying fixed sequences, the performer/composer uses `rr_icv` to weigh the probability of choosing each interval class, sculpting the musical behavior of the algorithm. This embodies the Pdida philosophy of providing focused tools that free the artist from low-level programming to concentrate on the creative act.


### **Practical Tips for Compositional Use**

The "DNA" sent to `rr_icv` is a list of 6 numbers that functions as an **Interval-Class Vector (ICV)**. Each position determines the probability that an interval will be chosen to construct the sequence. A value of `0` cancels the probability of an interval being chosen.

#### **Decoding the DNA**

*   **Position 1**: Weight for the **1-semitone interval** (IC1: e.g., minor second).
*   **Position 2**: Weight for the **2-semitone interval** (IC2: e.g., major second).
*   **Position 3**: Weight for the **3-semitone interval** (IC3: e.g., minor third).
*   **Position 4**: Weight for the **4-semitone interval** (IC4: e.g., major third).
*   **Position 5**: Weight for the **5-semitone interval** (IC5: e.g., perfect fourth).
*   **Position 6**: Weight for the **6-semitone interval** (IC6: tritone).

#### **Examples of DNA and Sonic Results**

1.  **DNA: `0 0 2 0 1 0`**
    *   **Analysis**: This DNA strongly favors **minor thirds (IC3)** and, to a lesser extent, **perfect fourths (IC5)**. It completely excludes semitones, whole tones, major thirds, and tritones.
    *   **Sonic Result**: It produces **consonant and singable** melodic and harmonic material with a modal or tonal flavor. The absence of chromatic or dissonant intervals makes it ideal for creating stable and harmonic musical sections.

2.  **DNA: `0 1 0 0 1 2`**
    *   **Analysis**: The greatest weight is on the **tritone (IC6)**, the most dissonant interval. Whole tones (IC2) and perfect fourths (IC5) have medium probability, while semitones and thirds are absent.
    *   **Sonic Result**: The musical character is **tense, angular, and unstable**. The prevalence of tritones and the absence of thirds make the harmony ambiguous and atonal, suitable for musical sections that require high tension or a fragmented sound character.

#### **Compositional Formulas (DNA Recipes)**

*   **Atonal Dissonance**: Give high weight to **IC1 (semitones) and IC6 (tritone)**.
    *   *Example*: `3 0 0 0 0 2` (generates a chromatic and tense soundscape).

*   **Diatonic Modality**: Give weight to **IC2 (whole tones) and IC5 (perfect fourths/fifths)**. Add weight to IC3 and/or IC4 to define the major/minor character.
    *   *Example*: `0 2 1 1 2 0` (produces stable, diatonic melodic material).

*   **Quartal Harmony**: Maximize the weight on **IC5 (perfect fourths)** and reduce or zero out the weight on IC3 and IC4 (thirds).
    *   *Example*: `0 2 0 0 4 0` (creates open, modern sonorities not based on traditional harmony by thirds).

*   **Whole Tone Scale**: Put all the weight on **IC2 (whole tones)**.
    *   *Example*: `0 5 0 0 0 0` (forces the algorithm to move only by whole tones, generating the typical "suspended" sound).

### **Integration into the Pdida and Pure Data Philosophy**

The `rr_icv` object is an emblematic example of the Pdida philosophy: to provide the composer/performer with powerful and focused tools that encapsulate complex logic within an intuitive interface. Instead of building a complex stochastic selection system from scratch, the user can focus directly on choosing the desired musical character.

This approach aligns with the nature of **Pure Data** as a real-time graphical programming environment. Control via messages and the ability to modify the DNA "on the fly" leverage Pd's interactivity, transforming composition into a true performance. As an abstraction, `rr_icv` integrates perfectly into Pd's modular workflow, where the output of one object becomes the input of another, allowing for the creation of complex and personalized algorithmic chains.