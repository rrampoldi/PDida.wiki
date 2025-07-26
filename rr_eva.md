### Composer's Guide: rr_eva – The Cosmic Metronome for Evolving Rhythms and Numbers

**Introduction**

Imagine `rr_eva` as the **cosmic metronome** of your algorithmic composition, or if you prefer, the **rhythmic "nervous system"** that animates your musical ideas. This powerful object from the Pdida library is a parallel rhythmic event generator. It is unique because each of its "voices" or "layers" not only emits a **dynamic pulse**, but also a **unique numerical identifier**. This is a key component for creating complex rhythmic textures that evolve over time and cascades of values that can control every aspect of your sound. The Pdida library, which `rr_eva` is part of, is a selected collection of Pure Data abstractions designed to provide specific and targeted tools for algorithmic and generative music composition, freeing the composer from the more complex aspects of low-level programming.

**Syntax and Creation Arguments**

`rr_eva` is a Pure Data abstraction that is instantiated using Pure Data's `clone` object, allowing you to create an **"ensemble" of rhythmic generators** that operate in parallel. Its syntax is essential for shaping its initial behavior:

`[clone rr_eva [number_of_instances] [base_interval_ms] [increment_ms]]`

Here's how to interpret and use these arguments for your compositions:

*   **`[number_of_instances]`**: This value defines **how many simultaneous rhythmic "voices"** will be generated. Think of this as the number of musicians in your clock ensemble. Each musician (clone) will have its own **unique numerical ID**: the first clone will output `1`, the second `2`, and so on, up to a practical limit of 20 instances. This ID is fundamental for giving an identity to each generated event.

*   **`[base_interval_ms]`**: This is the **initial heartbeat** of your first musician (the first clone). It is the time in milliseconds between one "bang" and the next for the first instance. Imagine the first musician beating a steady tempo, the foundation on which everything else will move. The `metro` object in Pure Data is commonly used for time management and generating `bang` messages at regular intervals.

*   **`[increment_ms]`**: This parameter is the key to **rhythmic evolution**. It has a dual, crucial effect:
    1.  **Initial offset for subsequent clones**: Each musician (clone) beyond the first will start with a tempo slightly "offset" from the `base_interval_ms`. This creates **spatial polyrhythm** from the outset. For the *n*-th clone, its `metro` will start from `[base_interval_ms] + (n-1) * [increment_ms]`.
    2.  **Dynamic modulation of the pulse**: For instances **beyond the first**, this value **modifies the `metro` frequency *with every single "bang"* produced by that specific instance**. If `increment_ms` is positive, that clone's pulse will progressively slow down (as the interval increases); if it's negative, it will accelerate. This introduces a **controlled instability**, giving rise to rhythmic textures that independently thicken or thin out.

**Compositional Example: `[clone rr_eva 3 1000 200]`**

Imagine creating three interacting rhythmic lines:

*   **Line 1 (Output: 1)**: Beats a **fixed tempo of 1000 ms** (one beat per second). It is your rhythmic foundation, the regular pulse. Every second, it outputs `1`.
*   **Line 2 (Output: 2)**: Starts at 1200 ms, but **each time it outputs a `2`, its tempo lengthens by 200 ms** (e.g., 1200 ms, then 1400 ms, then 1600 ms...). This line will progressively slow down, creating a sense of relaxation or rarefaction.
*   **Line 3 (Output: 3)**: Starts at 1400 ms, and it too **will slow down by 200 ms with each of its bangs** (e.g., 1400 ms, then 1600 ms, then 1800 ms...). This line will move even slower than the previous one, amplifying the slowing effect.

**Inlets and Outlets (Control Flow)**

The `rr_eva` object is a Pdida abstraction, designed for efficiency and clarity.

*   **Outlet**: `rr_eva` has a **single "data/message" type outlet** (not audio, so no `~`). The output is an **integer**, the unique ID of the clone instance (1, 2, 3, etc.). This number is the "name" of the rhythmic line that just sent a "bang," ready to be used for musical controls. In Pure Data, connections between objects carry either data (thin lines) or audio signals (thick lines), with audio objects typically having a tilde (`~`) in their name.
*   **Inlet**: The parameters of `rr_eva` are set at creation time via arguments. There are no `inlet`s provided to modify them in real-time during execution. This means that its rhythmic "personality" is defined at the moment of its invocation. The true magic happens when its output is channeled and manipulated by other Pure Data or Pdida objects. Pure Data patches are made by connecting various types of graphical objects, where objects receive inputs via `inlet`s and send outputs via `outlet`s.

**For the Composer: Practical Tips and Sonic Visions**

`rr_eva` is a tool for exploring the inner life of rhythm and its relationship with other musical parameters. Think of it as a **"clock laboratory"** where you can study and deviate time.

*   **Creating Living Rhythmic Textures**:
    *   **Organic Polyrhythms**: Use multiple `rr_eva` instances to create rhythmic layers. Each line that accelerates or decelerates will create a rhythmic "drift" relative to the others, generating non-static, continuously transforming polyrhythms. Imagine a "roll" that thickens into a sonic nebula, or a beat that thins out until it dissolves into silence.
    *   **Density Dynamics**: By varying `increment_ms` (positive or negative), you can program **crescendos or diminuendos of rhythmic density**. A negative `increment_ms` (e.g., `-50`) will cause subsequent clones to start with a faster metro, and each of their bangs will further accelerate their pulse, leading to a **cascade of increasingly dense and fast events**, like an engine revving up. A positive value, conversely, will create a **gradual thinning** of events.
    *   **"Swing" and Perceptual "Shifts"**: Small `increment_ms` values can induce slight accelerations or decelerations that generate unexpected "swing" or a sense of "shifting" of the beat, useful for unconventional percussive textures.

*   **Giving Voice and Timbre to Rhythms**:
    *   **Layered Melodies**: Send the numerical ID from `rr_eva` to a mapping object like `rr_mappa+` or Pure Data's `mtof` object. The `mtof` object converts MIDI notes to frequencies. Each rhythmic line (clone) will now trigger a specific note or frequency. For example, clone 1 will always play a C, clone 2 an E, clone 3 a G, but each with its own dynamic pulse. This can create **melodic phrases that emerge and recede**, or **harmonic clusters that vibrate with staggered internal rhythms**.
    *   **Dynamic Timbral Sculptures**: Connect the clone's ID, or even its real-time `metro` value, to synthesis or effect parameters.
        *   The ID can select a **specific timbre** (e.g., `rr_fm~`, `rr_tone~`, or `rr_wha~` from Pdida) for each rhythmic line. Imagine a synth bass (ID 1) beating a fixed rhythm, while an arpeggio of chimes (ID 5) accelerates and dissolves.
        *   The `metro` speed of each clone could modulate the cutoff frequency of a filter (`vcf~`), the modulation index of an FM synthesis (`rr_fm~`), or the dry/wet of a reverb (`rr_echo~`). This leads to **timbral changes consistent with the rhythmic behavior**, for example, a sound that becomes brighter as it accelerates.
    *   **Spatial Panning**: Use the clone ID or pulse rate to influence panning (`dac~`) or spatialization, creating **sonic movement in space** tied to its rhythmic identity. The `dac~` object converts digital signals to analog for audio output.

*   **Interaction and Chained Control**:
    *   **Triggering Complex Events**: Every "bang" from `rr_eva` is a powerful trigger. It can initiate audio sample playback (`tabread4~`), envelope generation (`line~`), or the activation of other algorithmic sections of your Pdida patch. For instance, `rr_adsr` is an ADSR envelope generator that relies on `line~`. Imagine using an `rr_eva` to trigger an `rr_K+~` (plucked string simulator) with a stretching pulse, creating a rhythmic "tail" effect. The `rr_K+~` object is based on the Karplus-Strong algorithm.
    *   **Progressive Construction**: Start with a few clones and simple parameters. Listen to how their pulses interact and transform. Then, gradually, add more clones, experiment with more extreme `increment_ms` values, and connect the output to increasingly complex chains of `rr_` objects to create rich and emergent sounds. The key is **careful listening** to understand the relationships that form between the parameters.

In summary, `rr_eva` is not just a rhythm generator; it is a true **engine of combinatorial possibilities**. It allows you to define an ecosystem of living clocks, each with its own identity and rhythmic destiny, to shape generative music that breathes and transforms, aligning with Pure Data's philosophy as a real-time graphical programming environment and free software.