### Composer's Guide: `rr_circula` – The Cyclic Sequence Engine for Generative Harmonies and Melodies

** Introduction **

The `rr_circula` object is a **core tool** of the Pdida library, designed for composers exploring algorithmic and generative music with Pure Data. Its main purpose is to **generate cyclic and predictable numerical sequences**. It can be envisioned as a "pattern engine" or a "cyclic clock," essential for structuring cycles of harmonic progressions, repetitive melodic sequences, or for modulating musical parameters with a defined cyclic logic. Its strength lies in its ability to provide a basis for "emergent predictability," which is fundamental for large-scale composition.

** Syntax and Creation Arguments **

The basic syntax for creating an `rr_circula` object (based on `rr_circle` functionality) is as follows:
`rr_circula [div] [int] [oct_disp]`.

These arguments are **initialization values** that define the object's initial behavior.

*   **`[div]` (Input Divider)**:
    *   **Function**: Determines **how many incoming `bang` messages are needed for `rr_circula` to output a new value**. It acts as an internal counter that, upon reaching the specified value, resets and triggers the emission of the next number in the sequence.
    *   **Musical Impact**: Controls the "speed" at which the sequence advances. A low value (e.g., `1`, `2`) will make the sequence fast, ideal for quick rhythmic patterns. Higher values (like `16`, `32`) will slow down the progression, suitable for pacing slower harmonic cycles or macro-structures.

*   **`[int]` (Interval/Increment)**:
    *   **Function**: Specifies the **numerical increment between successive values in the generated sequence**. It defines the "step" by which numbers increase (or decrease, if the value is negative).
    *   **Harmonic/Melodic Impact**: This is the key argument for navigating musical contexts:
        *   For the **Circle of Fifths**: an `[int]` of `7` (corresponding to 7 semitones, a perfect fifth in Western harmony) will allow movement through ascending fifth cycles.
        *   For the **Circle of Fourths**: an `[int]` of `5` (corresponding to 5 semitones, a perfect fourth) will allow movement through ascending fourth cycles.
        *   For **third progressions**: values of `3` (minor third) or `4` (major third) semitones will enable the exploration of sequences based on third intervals.

*   **`[oct_disp]` (Octave Displacement)**:
    *   **Function**: Indicates "how many octaves it can shift." This argument defines the total range of output that the sequence can cover vertically.
    *   **Musical Impact**: Allows the sequence to operate over a wider range of pitches. For example, an `[oct_disp]` of `2` could enable the sequence to span two octaves, offering greater melodic variety without confining it to a single octave.

** Inlet and Outlet (Real-Time Control) **

*   **Inlet (data input):**
    *   The leftmost inlet (the "hot" inlet) of `rr_circula` receives **`bangs`**, which serve as impulses to advance the object's internal counter.
    *   The object includes an internal `r sync` object that allows sending a `sync 0` message to reset or restart the sequence at any time, providing "hot" control over the cycle.

*   **Outlet (data output):**
    *   `rr_circula` has a single outlet, which emits **integer numbers**. This outlet **does not end with a tilde (`~`)**, clearly indicating that it carries **control data** (numbers) and not audio signals. Visually, the wires carrying this data are thinner than those carrying audio signals.
    *   **Output Type**: The emitted numbers represent successive values in the cyclic sequence, incremented and limited by the creation arguments. For melodic/harmonic applications, it is common to use a **modulo 12** operation (e.g., with the `% 12` object) on `rr_circula`'s output to confine values within an octave (0-11 for semitones) or to obtain pitch classes, which is essential for defining progressions within a tempered system.
    *   **Connection to other objects**: The output of `rr_circula` can be connected to any inlet of other Pure Data or Pdida library objects that accept numerical values, allowing direct influence over a wide range of musical parameters. The `mtof` object (MIDI to frequency) is a common example for converting numerical pitches into audible frequencies.

** Practical Tips for Composite Use **

*   **Creating Cyclic Harmonic and Melodic Sequences**: `rr_circula` is exceptional for defining structured pitch cycles.
    *   **Ascending Circle of Fifths**: For example, `rr_circula 1 7 2` (where `1` is the divisor, `7` the fifth interval, `2` the two-octave range) will generate a sequence that progresses by fifths (C, G, D, A, E, B, F#, C#, G#, D#, A#, F, C). Applying a `% 12` (modulo 12) operation to the output yields the musical pitch classes (0, 7, 2, 9, 4, 11, 6, 1, 8, 3, 10, 5) representing the notes within a single octave, allowing the cycle to "wrap around." The `[oct_disp]` argument can be used to extend this progression over multiple octaves.
    *   **Ascending/Descending Circle of Thirds**: Similarly, an `[int]` of `3` or `4` will allow progressions by minor or major thirds, providing a basis for non-diatonic harmonic explorations or chord sequences.
    *   **Structured Melodic Patterns**: By combining `rr_circula` with other Pure Data objects (like `mtof` for frequency conversion) and the Pdida library, melodic lines can be generated that, while maintaining a cyclic nature, offer complexity and variability. Combination with `rr_mappa+` or `rr_allscales` can then embed these progressions into specific scales and modes.

*   **Modulating Parameters for Controlled Randomness**: The output of `rr_circula` can be used to modulate the `seed` of random generators like `random` or `rr_seeds` (if present). This creates **"controlled randomness,"** where individual random sequences are different (each `seed` generates a unique sequence), but their general behavior follows a predictable cycle defined by `rr_circula`, allowing for cycles of greater or lesser density or specific random "colorations."

*   **"Hot" Interaction**: Pure Data's real-time nature allows dynamic modification of input `bangs` (for example, from a `metro` or `rr_pulsa+`) to change the "tempo" of the `rr_circula` cycle, offering performative control over the composition's progression. The `sync 0` message allows for immediate resynchronization.