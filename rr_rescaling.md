## Composer’s Guide: `rr_rescaling` – Mapping Numerical Logic to Musical Control

### Introduction and Compositional Context

The **`rr_rescaling`** object is a fundamental **mapping (scaling)** utility within the Pdida library. Its function is critical in the **Mapping Section** (Section 3) of the algorithmic process, where it acts as a translator, converting raw numerical values into a precise and usable *range* for specific sound parameters [conversational history].

This tool empowers the composer to precisely define how the variation of one element (e.g., the output of a sequence generator) should influence another (e.g., the frequency of an oscillator or the amplitude of an envelope).

### Syntax and Creation Arguments

The `rr_rescaling` control object (which handles data messages, not continuous audio signals) requires **four initialization arguments** to define the transformation of values :

The syntax is: `rr_rescaling [min_input_range] [max_input_range] [min_output_range] [max_output_range]`

The following table presents the four arguments, converted to HTML format for optimal compatibility:

<table style="width:100%; border-collapse: collapse; border: 1px solid #ccc;">
    <thead>
        <tr style="background-color: #f2f2f2;">
            <th style="border: 1px solid #ccc; padding: 8px; text-align: left;">Argument</th>
            <th style="border: 1px solid #ccc; padding: 8px; text-align: left;">Compositional Function</th>
            <th style="border: 1px solid #ccc; padding: 8px; text-align: left;">Role and Control Range</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="border: 1px solid #ccc; padding: 8px; font-weight: bold;">1. Min Input Range</td>
            <td style="border: 1px solid #ccc; padding: 8px;">The minimum value expected from the control source.</td>
            <td style="border: 1px solid #ccc; padding: 8px;">Must correspond to the lower limit of the feeding sequence (e.g., 0).</td>
        </tr>
        <tr>
            <td style="border: 1px solid #ccc; padding: 8px; font-weight: bold;">2. Max Input Range</td>
            <td style="border: 1px solid #ccc; padding: 8px;">The maximum value expected from the control source.</td>
            <td style="border: 1px solid #ccc; padding: 8px;">Must correspond to the upper limit of the feeding sequence (e.g., 12) .</td>
        </tr>
        <tr>
            <td style="border: 1px solid #ccc; padding: 8px; font-weight: bold;">3. Min Output Range</td>
            <td style="border: 1px solid #ccc; padding: 8px;">The minimum value desired for the output.</td>
            <td style="border: 1px solid #ccc; padding: 8px;">Defines the lower boundary of the controlled musical parameter (e.g., 50 for low MIDI pitch) .</td>
        </tr>
        <tr>
            <td style="border: 1px solid #ccc; padding: 8px; font-weight: bold;">4. Max Output Range</td>
            <td style="border: 1px solid #ccc; padding: 8px;">The maximum value desired for the output.</td>
            <td style="border: 1px solid #ccc; padding: 8px;">Defines the upper boundary of the controlled musical parameter (e.g., 90 for high MIDI pitch) .</td>
        </tr>
    </tbody>
</table>

### Inlet and Outlet: Precision and Domain Choice

`rr_rescaling` offers two distinct outlets, giving the composer the choice between continuous precision (float) and signal discretization (integer) :

*   **Inlet 1 (Main Input)**: Receives the numerical values to be rescaled.
*   **Outlet 1 (Exact Result)**: Outputs the rescaled value as a **precise floating-point number**. This output is ideal for controlling parameters requiring smooth variation, such as oscillator frequencies or filter cutoff points [conversational history].
*   **Outlet 2 (Rounded Result)**: Outputs the rescaled value as a **rounded integer**. This output is preferred for mapping to discrete parameters, such as integer MIDI values, sequence steps, or index selection .

### Creative Usage Examples

The utility of `rr_rescaling` lies in its ability to impose precise mapping rules on algorithmic data.

#### 1. Control Inversion (Descending Effects)

The object allows for the inversion of control flow by setting the output range boundaries in descending order.

*   **Example Syntax**: **`rr_rescaling 0 10 2000 500`**.
*   **Compositional Context**: If an input sequence generates ascending numbers (0 to 10), the output will produce descending values (2000 to 500). This is valuable for achieving **inverse envelope effects**, such as controlling a filter's cutoff frequency that darkens the timbre as the input value increases, or simulating a filter that moves toward the low-pass region while the input parameter grows.

#### 2. Tonal and Frequency Mapping

This object is essential for translating abstract indices into specific musical registers.

*   **Example Syntax**: **`rr_rescaling 0 12 50 90`**.
*   **Context**: If the input originates from a sequence of 13 values (0–12), this mapping ensures the sequence spans a specific MIDI register (50 to 90), contextualizing the abstract numbers within a desired sonic range. The rounded output (Outlet 2) is particularly useful here for maintaining integer MIDI values.

#### 3. Fine-Grained Spectral Control

`rr_rescaling` is used to limit the modulation range of sensitive timbral parameters (Section 4: Synthesis).

*   **Subtle Detuning**: An input ranging from 0 to 1 can be precisely mapped to a very narrow output range (e.g., 0.99 to 1.01) to control the frequency multiplier of an oscillator. This creates a subtle *chorus* or *beating* effect without drastic changes in pitch.
*   **Confined Resonance Bands**: The object can restrict a wider algorithmic input to a crucial, narrow band of filter frequencies (e.g., mapping an input of 0–10 to 50 Hz–150 Hz) to confine resonant effects to specific spectral regions.

### Conclusion

**`rr_rescaling`** is an indispensable control transformer that connects algorithmic logic to the sonic domain. By precisely defining the input and output ranges (the 4 arguments) and offering both continuous (float) and discrete (rounded) outputs, the object ensures that the composer can translate the complexity of the algorithm into intentional, performative, and musically precise results.