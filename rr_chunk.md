### Composer's Guide: rr_chunk – Controlled variability.

**Introduction**

**`rr_chunk.pd`** is a tool from the Pdida library specifically designed to inject **controlled and surprising variability** into your algorithmic compositions. Imagine a **25-note keyboard, from -12 to +12**, representing your potential sonic universe – the pitch of a note, its position in a scale, a timbral parameter. **`rr_chunk` is your pianist's hand on this keyboard, but a hand that has its own vocabulary of movements and a dual nature: it can reiterate an idea or explore a new, unpredictable one**.

What `rr_chunk` generates is not a simple number, but the **result of a discrete "micro-movement"**, like the consecutive gesture of **two fingers on the keyboard**. Each movement is a two-unit variation (e.g., a +2 or -2 note shift), which defines the "shape" of this melodic step. The internal logic of `rr_chunk` is pre-loaded with a vocabulary of **16 such "micro-gestures"**. The "hand's position" on the keyboard (the current numerical value) is always maintained within the significant musical range of **-12 to +12**, as if the hand could never leave the instrument's boundaries, always "slipping" back in to maintain coherence.

**Syntax and Structure**

To instantiate this object, the syntax is simply **`rr_chunk`**. It does not require any initial arguments; it's ready to play as soon as you call it. Its essence lies in its current value, which evolves in an organic flow. Each time a new "micro-gesture" is randomly selected from the vocabulary, the corresponding interval is applied to the current value, tracing a new position on the keyboard.

**Inlets and Outlets (Real-time Control)**

The inlets and outlets of `rr_chunk.pd` are your direct interface with the object's performative soul, leveraging the fluidity and immediacy of Pure Data.

*   **Inlet 1 (left, "hot")**: Accepts a **`bang`**. This is the **"repetition" inlet**. When it receives a `bang`, the object will **re-iterate the current numerical value** of the "hand's position" on the keyboard. It's as if the pianist's hand is re-playing the same note, or repeating the last figure. This is crucial for *emphasizing, prolonging, or synchronizing an existing pattern*, bringing stability to your improvisation. In Pure Data, the leftmost inlet is "hot" because it produces an immediate output.

*   **Inlet 2 (right, "cold")**: Accepts a **`bang`**. This is the **"variation" inlet**, for compositional decision-making. A `bang` here instructs the "hand" to select a **new random "micro-gesture"** from its vocabulary of 16 movements, applying it to the current position and generating a **new numerical value** that is immediately output. This is the moment for controlled improvisation, unexpected flashes of genius, balancing the predictable with the unpredictable. In Pure Data, inlets other than the first are "cold" and store data until the hot inlet is activated.

*   **Outlet (left)**: Emits **numerical values**. These numbers are the result of the evolving "hand position" of the pianist. Since the object's name does not end with a tilde (`~`), it indicates that it processes data or control messages, not direct audio signals. This numerical output is the melody, the interval, the variation of a parameter, ready to be shaped or used to influence other aspects of your composition.

**Practical Tips for Compositional Use**

`rr_chunk.pd` is a versatile building block for **algorithmic composition and generative music**, designed to amplify your creativity.

*   **Melodic and Harmonic Generation with Unexpected Nuances**: The output values (from -12 to +12) are ideal for infusing **dynamic melodic movements or harmonic progressions**. Interpret these numbers as intervals, pitch shifts, or modifications of other parameters. To translate them into audible notes or frequencies, connect them to objects like **`mtof`** (which converts MIDI numbers to frequencies) or to **`rr_mappa+`** (from the Pdida library), which contextualizes values within predefined musical scales or ranges. Think about how these "micro-gestures" can create "nuances" between different tonal regions, or introduce subtle variations in an accompaniment, like wind caressing a field of wheat.

*   **The Creative Duel: Repetition vs. Variation in Performance**: The ability to interact with the two inlets offers you unique **real-time performative control**. The composer can "explore" new value evolutions by sending `bang` messages to inlet 2, generating new numeric sequences reminiscent of a jazz performer's impromptu variations. Alternatively, they can "fix" the current pattern by sending `bang` messages to inlet 1, allowing for repetition and development of a musical idea, like a recurring refrain, before venturing onto a new melodic path. This creates a dynamic and reactive dialogue between your intention and the algorithm.

*   **Integration into the Pdida Workflow**: The output of `rr_chunk.pd` naturally fits into **Section 2 (Pitch/Sequence)** of the Pdida compositional model, providing numerical data that can then be transformed into musical information by **Sections 3 (Mapping)** or **4 (Timbre/Sound Design)**. The help patches for `rr_` objects always include essential controls for **activating/deactivating audio processing** (`dsp 1`/`dsp 0` via `toggle`), **visualizing the waveform** (if the object produces audio signals), **adjusting volume** and **recording audio output** with objects like `rr_OUTdac~` (or `dac~`) and `rr_record~`, facilitating exploration and capture of your musical performances.