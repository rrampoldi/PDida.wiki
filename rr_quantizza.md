<h2>Composer’s Guide: <code>rr_quantizza</code> – Transforming Values into Discrete Musical Intervals</h2>
<h3>Introduction and Compositional Context</h3>
<p>The <strong><code>rr_quantizza</code></strong> object is a fundamental control abstraction within the Pdida library, primarily conceived for the <strong>quantization</strong> of input values. Its function is to impose a discrete, defined structure onto streams of numbers or variables.</p>
<p>This tool is essential in the <strong>Mapping Section</strong> (Section 3) of the algorithmic composition process. Here, abstract numbers (often generated through random processes) are translated into precise, meaningful musical information, such as MIDI pitches or distinct harmonic steps. By employing <code>rr_quantizza</code>, the composer gains deliberate control over the <strong>resolution and the tonal position</strong> of generated sequences.</p>
<h3>Syntax and Creation Arguments</h3>
<p>As a control object (lacking the <code>~</code> tilde suffix), <code>rr_quantizza</code> processes numerical messages and requires two arguments upon creation to define its initial quantizing grid.</p>
<p>The basic syntax is: <code>rr_quantizza [step_length] [offset]</code></p>

<table style="width:100%; border-collapse: collapse; border: 1px solid #ccc;">
    <thead>
        <tr style="background-color: #f2f2f2;">
            <th style="border: 1px solid #ccc; padding: 8px; text-align: left;">Argomento</th>
            <th style="border: 1px solid #ccc; padding: 8px; text-align: left;">Funzione Compositiva</th>
            <th style="border: 1px solid #ccc; padding: 8px; text-align: left;">Suggerimenti di Valore e Impatto Musicale</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="border: 1px solid #ccc; padding: 8px; font-weight: bold;">1. Lunghezza del Passo (Step Length)</td>
            <td style="border: 1px solid #ccc; padding: 8px;">Definisce la <strong>dimensione dell'intervallo minimo</strong> o la risoluzione della griglia. Ogni valore in ingresso verrà arrotondato al multiplo più vicino di questo passo [conversational history].</td>
            <td style="border: 1px solid #ccc; padding: 8px;"><strong>Valori interi (es. 1, 2, 3)</strong>: Utili per quantizzare su intervalli interi (come semitoni). <strong>Valori decimali (es. 1.5, 0.5)</strong>: Creano intervalli non standard o microtonali. Il valore può anche essere <strong>negativo</strong> [3].</td>
        </tr>
        <tr>
            <td style="border: 1px solid #ccc; padding: 8px; font-weight: bold;">2. Offset</td>
            <td style="border: 1px solid #ccc; padding: 8px;">Determina la <strong>trasposizione</strong> o lo scostamento costante applicato a tutti i valori quantizzati [3].</td>
            <td style="border: 1px solid #ccc; padding: 8px;">Essenziale per <strong>impostare il registro di base</strong> o la tonica. Ad esempio, un Offset di <strong>50</strong> (come nell'esempio `help_quantizza.pd`) sposta la sequenza in un registro MIDI specifico [3].</td>
        </tr>
    </tbody>
</table>


<h3>Real-Time Control</h3>
<p><code>rr_quantizza</code> is designed for dynamic interaction, allowing the performer to adjust compositional parameters while the algorithm is running.</p>
<ul>
<li><strong>Inlet 1 (Main Input)</strong>: Receives the numerical values that are to be quantized (for instance, the output from a random generator like <code>random 10</code> or a rhythmic trigger from <code>rr_pulsa+</code>).</li>
<li><strong>Inlet 2 (Resolution Modification)</strong>: This input allows the <strong>Step Length</strong> (the first argument) to be <strong>modified dynamically in real time</strong>.</li>
</ul>
<p>The ability to change the step length on the fly is a powerful feature for real-time scale modulation and harmonic shifting.</p>
<h3>Creative Usage Examples</h3>
<p>The object acts as a creative filter, channeling indeterminate numerical inputs into structured musical outputs:</p>
<ol>
<li>
<p><strong>Melodic and Interval Control</strong>: The output is typically used to control the pitch (MIDI value or frequency) of synthesis objects (like <code>rr_tone~</code>).</p>
<ul>
<li><strong>Wide, Sparse Intervals</strong>: Use a <strong>high Step Length</strong> (e.g., 4 or greater). This forces the sequence to skip across large intervals, yielding a sparse, angular melodic contour.</li>
<li><strong>Dense, Micro-Tonal Textures</strong>: Use a <strong>small decimal Step Length</strong> (e.g., 0.1). This generates results that are extremely granular, suitable for sound design, microtonality, or creating delicate <em>clusters</em> that change subtly over time.</li>
</ul>
</li>
<li>
<p><strong>Dynamic Scale Modulation</strong>: Sending new values to <strong>Inlet 2</strong> enables true <strong>scale modulation</strong>. The performer can switch the underlying harmonic resolution of the sequence, transitioning seamlessly between different modal or scalar systems without interrupting the rhythmic flow.</p>
</li>
<li>
<p><strong>Discretizing Timbric Controls</strong>: <code>rr_quantizza</code> is not limited to pitch. It can quantize any parameter requiring discrete states.</p>
<ul>
<li>For example, applying <code>rr_quantizza</code> to the modulation index of an FM synthesis object ensures that the <strong>harmonic complexity (timbre) jumps between precise, defined spectral states</strong>, rather than drifting continuously. This imposes a structural order on complex timbral processes.</li>
</ul>
</li>
</ol>
<h3>Conclusion</h3>
<p><strong><code>rr_quantizza</code></strong> is a vital tool for the performer engaged in generative music, establishing the connection between algorithmic abstraction and concrete musical outcome.</p>
<p>By providing dynamic control over <strong>Step Length</strong> (resolution) and <strong>Offset</strong> (transposition), the object enables the real-time sculpting of the musical grid. The composer can direct algorithmic sequences toward specific harmonic or rhythmic destinations, transforming raw data into structured, interactive, and unique sonic expressions.</p>