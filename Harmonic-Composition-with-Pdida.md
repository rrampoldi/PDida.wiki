# **A Composer's Guide to Harmonic Composition with Pdida: A Five-Phase Creative Path**

Harmony, in algorithmic music, transcends the simple succession of chords to become a dynamic field of evolving tensions, resolutions, and colors. The **Pdida** library is designed for the composer-performer who wishes to explore this territory, providing tools that free them from the abstraction of programming to focus on the **creative and compositional act**.

This article outlines a five-phase path for **building a harmonic patch** using a selection of `rr_` objects. This model is not a rule but a logical workflow that embodies the philosophy of Pdida: an invitation to sculpt sound and undertake an act of musical discovery.

---

## **Phase 1: Time and the Harmonic Pulse**

Before defining *what* chords to play, it is essential to establish *when* they will evolve. This phase creates the rhythmic engine that will drive the harmonic dynamics of the entire patch.

*   **`rr_pulsa+`**: This object is the **beating heart of your harmonic system**. It generates the *trigger* signals (like "bangs" in Pure Data) that mark the moment a new chord should be generated or a progression should advance. Crucially, it not only dictates the *when* with a trigger but also provides the **duration of each beat**, which is vital information for managing envelopes and other timed events [conversation history].
*   **`rr_atempo`**: While `rr_pulsa+` provides the beat, `rr_atempo` allows for the construction of **more elaborate temporal structures**. With arguments for BPM, time signature, and probability, you can create non-linear rhythmic patterns that trigger harmonic changes in less predictable ways. Like `rr_pulsa+`, it provides not only triggers but also the associated **duration values** for each event, enabling finer temporal control [conversation history, 52].

## **Phase 2: Generating Raw Harmonic Material**

With the "when" defined, this phase focuses on the "what": generating the chord sequences and progressions that form the basic harmonic material.

*   **`rr_armonia`**: As its name suggests, this is a **generator of harmonic progressions**. It is a powerful tool for creating chord sequences based on internal logic, freeing the composer from having to manually specify every single chord.
*   **`rr_triadi`**: Representing the foundation of tonal harmony, this object specializes in **generating triads** (major, minor, etc.), the fundamental building blocks for creating recognizable harmonic contexts.
*   **`rr_morf`**: This object embodies the dynamic nature of generative music. Instead of abruptly switching from one chord to another, `rr_morf` allows for the **transformation ("morphing") of one harmonic block into another** over a defined number of steps. It is perfect for creating fluid transitions and evolving soundscapes where harmony dissolves and recomposes into new forms.

## **Phase 3: Mapping and Harmonic Contextualization**

The numerical sequences generated in the previous phase are still abstract. This phase translates them into concrete musical pitches by placing them within a specific scale or tonal system.

*   **`rr_mappa+`**: This acts as an **intelligent musical translator**. It takes raw input values and "maps" them onto a musical scale defined by its arguments. It is the key object for ensuring that the generated progressions are always tonally coherent.
*   **`rr_quantizza`**: This object functions as a corrector, "quantizing" any incoming pitch value to the nearest note of a predefined scale. It is essential for **disciplining more chaotic data streams** or ensuring that even the freest variations remain musically relevant. The `rr_quanta` object in the library performs a similar function.
*   **`rr_allchords`**: This can be considered a **vast harmonic dictionary**. Instead of mapping to single notes, this object can take a numerical value and map it to an entire chord, offering a quick way to generate complex, structured harmonies from a simple input.

## **Phase 4: Timbre and Harmonic Voicing**

Once the notes are defined, this section gives them a voice and sonic character. Timbre is crucial for defining the emotional impact of the harmony.

*   **`rr_pad~`**: The `~` suffix indicates that the output is an audio signal. This object is a synthesizer specialized in creating **"pad" sounds: sustained, enveloping, and often slowly evolving harmonic textures**. It is the perfect tool for creating the harmonic bed upon which other musical elements will rest.
*   **`rr_fm~`**: A powerful synthesizer based on **Frequency Modulation (FM)**. FM synthesis is known for its ability to generate complex, overtone-rich timbres. Using `rr_fm~` to voice chords adds a distinct character and unique spectral richness.
*   **`rr_wtab4+~`**: A versatile oscillator that allows you to **select from four different waveforms** (sine, square, sawtooth, triangle) as the sound source, enabling the composer to precisely choose the basic timbral color [conversation history]. The "4" in the name refers to its **timbric versatility**, offering a palette of fundamental sounds ready for use [conversation history].

## **Phase 5: Output and Spatial Processing**

This is the final stage of the path: the audio signal is finalized and sent to the outside world. Here, final touches related to movement and space are applied.

*   **`rr_tremo~`**: This effect modulates the sound's amplitude, creating a **tremolo effect**. Applied to a sustained chord from `rr_pad~`, it can add an internal rhythmic pulse, animating the harmony and creating a sense of movement and vitality.
*   **`rr_OUTdac~`**: This is the final gateway of your algorithm. This object manages the main audio output, sending the final signal to the DSP and then to the speakers, analogous to Pure Data's native `dac~` object.

---

## **Extras Section: Tools for Harmonic Inspiration**

While not fitting into a single phase, these objects are powerful tools for exploring and enriching harmonic material.

*   **`rr_circula`**: A generator of cyclical patterns. It is perfect for transforming a static chord into an **arpeggio or a harmonic ostinato**. Its circular nature allows for the creation of evolving, repeating sequences, adding a melodic and rhythmic element within the harmonic structure.
*   **`rr_lolo~`**: A versatile and powerful **Low-Frequency Oscillator (LFO)**. LFOs are essential for adding life and movement to any patch. It can be used to slowly modulate almost any parameter: the cutoff frequency of a filter on a pad, the panning of a chord to make it move in stereo space, or even the parameters of an object like `rr_morf` to create unpredictable and organic harmonic transitions.

---

This path shows how, by combining a few targeted Pdida objects, it is possible to build a complex and musically expressive system for harmonic generation. Each phase builds on the previous one, but the modular nature of Pure Data invites experimentation: nothing prevents using the output of a later phase to influence an earlier one, thus creating fascinating compositional feedback systems.
