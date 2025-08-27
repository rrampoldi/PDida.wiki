### Composer's Guide: rr_contorna – Sculpting Melodic Contours and Musical Structures

#### Introduction

`rr_contorna` is a **fundamental object within the Pdida library**, specifically designed for composers and performers interested in **algorithmic and generative music**. Its primary musical purpose is to provide a **basis for creating dynamic melodic and rhythmic contours**, acting as the "melodic DNA" from which complex and constantly evolving musical phrases can emerge. This object allows users to break free from low-level Pure Data programming, focusing directly on the creative and compositional act.

#### Syntax and Creation Arguments

The basic syntax for creating the object is `rr_contorna [arg1]`.

*   **`arg1` (initial contour type)**: This creation argument accepts **numerical values in the range from 1 to 12**.
    *   **Function**: It defines the **"character" or initial trajectory** of the melodic contour.
    *   **Musical Impact**: Lower values (e.g., 1-4) tend to generate more linear or simple trajectories, while higher values (e.g., 9-12) introduce greater complexity and unpredictability into the contour.
    *   **Nature**: As indicated by the "a" termination for many Pdida objects, this is an **initialization value**. However, the behavior can be further shaped dynamically.

#### Inlets and Outlets (Real-time Control)

`rr_contorna` is designed for interactive and real-time control, offering three distinct inlets and three outlets:

*   **Inlet 1 (Bang)**: Receives a "bang" to **advance the contour step by step**. This allows for granular exploration of the generated melodic movement.
*   **Inlet 2 (Predefined Contour Selection)**: Accepts **numerical values in the range from 0 to 10**.
    *   **Function**: Allows recalling **10 predefined melodic contour types** (e.g., `risoluzione`, `passeggiata`, `ascesa-rapida`, etc.). These values can be changed "on the fly" during execution to dynamically alter the melodic shape.
*   **Inlet 3 (Dynamic Modulation)**: Accepts **numerical values in the range from 1 to 12**.
    *   **Function**: Acts as a "variation knob" that can **"bend" the curvature of the contour in real-time**.
    *   **Musical Impact**: Allows adding expressive nuances, unpredictability, or a touch of controlled chaos to the melodic shape.
*   **Outlet 1 (Melodic Contour)**: Outputs the **numerical sequence representing the contour's trajectory**. This is the raw "melodic DNA," a stream of data or messages.
*   **Outlet 2 (Generated Bass Line)**: **Outputs an appropriate and coherent bass line for each selected melodic contour**. This is a data or message output.
*   **Outlet 3 (Contour Name)**: Outputs a **text string that identifies the currently active melodic contour type** (e.g., `risoluzione`, `passeggiata`). This is a data or message output.

#### Practical Tips for Composite Use

1.  **Instant Initiation and Listening**: To familiarize yourself with `rr_contorna`, send a **"bang" to Inlet 1** to advance the contour step by step. Explore the different initial "characters" provided by the **creation argument (1-12)**, noting how lower values tend to lead to more linear or simple trajectories, while higher values introduce greater complexity and unpredictability. Subsequently, experiment with **Inlet 2 (0-10)** to recall the **10 predefined melodic contour types** (e.g., `risoluzione`, `passeggiata`, `ascesa-rapida`, etc.). Do not hesitate to change these values "on the fly" during execution: this is how `rr_contorna` reveals its dynamic nature. Keep Inlet 3 (dynamic modulation) at a medium value (e.g., 7) initially to appreciate the pure form of each contour.

2.  **Your Library of Melodic Contours – Ideas and Applications**: `rr_contorna` offers a gallery of ready-to-use melodic "shapes," each with a distinctive character. The numerical output (Outlet 1) is the melodic DNA that you can mold. **Inlet 3 (1-12)** acts as a "variation knob," allowing you to "bend" the curvature of the contour in real-time, adding expressive nuances, unpredictability, or a touch of controlled chaos.

    *   **`risoluzione` (resolution)**: Ideal for a **gentle cadential phrase** or a melodic "return" to a stable note, to close sections or prepare a resting harmony.
    *   **`finale` (finale)**: For a **broader, more structured concluding statement**, a melodic gesture that seals a part of the composition.
    *   **`passeggiata` (stroll)**: A **gracefully winding melody**, perfect for meditative passages, soft ostinatos, or arpeggiated accompaniments.
    *   **`danzante` (dancing)**: Generates a **rhythmically lively and undulating melodic figure**, with jumps and returns that suggest movement.
    *   **`risveglio` (awakening)**: A **gradual and revealing ascent**, useful for introductions or tension-building crescendos.
    *   **`cre-dec` (crescendo-decrescendo)**: Delineates a **classic melodic arc of tension and release**, ideal for central phrases that reach a climax.
    *   **`dec-cre` (decrescendo-crescendo)**: The mirror image of `cre-dec`, for a movement that descends then rises.
    *   **`arco-semplice` (simple arc)**: A **single flexible melodic gesture**, useful for connecting sections or creating fluidity.
    *   **`ascesa-rapida` (rapid ascent)**: A **melodic flare upwards**, for accents or rhythmic surges.
    *   **`passo-semplice` (simple step)**: Offers a **linear and direct progression**, ideal for ostinatos or repetitive rhythmic sequences.

3.  **Musical Mapping and Interaction with Other Tools**: `rr_contorna` is a versatile tool with **three distinct outputs**, each designed to offer granular control over your composition:

    *   **Outlet 1 (Melodic Contour)**:
        *   **Pitches and Harmonies**: Send these numbers to "Mapping" objects like **`rr_mappa+`** to scale them to specific scales and modes, or to **`rr_tonnetz`** to explore complex harmonic progressions.
        *   **Timbre and Dynamics**: Use Outlet 1 to modulate timbral parameters in "Synthesis and Sound Design" objects such as **`rr_tone~`** (frequency, amplitude), **`rr_fm~`** (modulation index), or **`rr_K+~`** (decay, brightness). The amplitude of an envelope (`line~` or `rr_adsr`) can be modulated to emphasize the contour's "curves."

    *   **Outlet 2 (Generated Bass Line)**: This output provides an **appropriate and coherent bass line** for the selected melodic contour.
        *   **Harmonic Foundations**: Send this bass line to low-frequency sound generators (e.g., another `rr_tone~`) or to objects that generate chords, such as **`rr_allchords`**, to build a solid harmonic base.
        *   **Contrapuntal Movement**: This output can be an excellent starting point for exploring counterpoint, interacting with Outlet 1 to create dialogues between melody and bass.

    *   **Outlet 3 (Contour Name)**: This text string identifies the **currently active melodic contour type**.
        *   **Structural Control and Visual Feedback**: Use this output for visual purposes (e.g., displaying the contour name in a text box) or to trigger structural or algorithmic changes in other parts of your Pdida patch (e.g., selecting a new scale with **`rr_allscales`** or a new rhythmic pattern with **`rr_sequi`**).

#### Integration into Pdida and Pure Data Philosophy

`rr_contorna` embodies Pdida's goal of providing **targeted tools for those approaching algorithmic composition or generative music**, allowing performers/composers to focus on creative expression. The object leverages Pure Data's **real-time and graphical nature**, enabling intuitive and performative control.

Pdida's naming conventions further enhance this immediacy: the `rr_` prefix indicates library membership, the "a" termination for `rr_contorna` signifies the need for **creation arguments for initialization**, and the visual distinction between **signal outputs (with `~`) and data/message outputs** (without `~`) clarifies the type of information flow.

Like all Pdida help patches, that of `rr_contorna` includes essential controls such as the **toggle to activate/deactivate the DSP engine**, **waveform visualization**, **volume sliders**, and the **`rr_record~` object for recording performances**. This standardized setup facilitates exploration and capture of creations, in line with Pure Data's philosophy of **building your own unique sounds**.