+++
title = "About the Reverse Phi Motion Effect"
date = "2023-09-12"

[taxonomies]
tags = ["vision", "illusion", "brain", "rust"]
+++

After coding a reverse phi illusion in Rust (based on [Flynn & Shapiro, 2018](https://journals.sagepub.com/doi/full/10.1177/2041669518815708)), I got stuck on a question the graphics math does not answer: where does the reversal actually happen in the visual system?

<div style="text-align: center;">
  <video width="320" height="240" controls>
    <source src="https://user-images.githubusercontent.com/54986652/248949171-4d361b74-e377-4409-9286-525614ff92bf.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

## <span style="color:orange;">ON and OFF pathways</span>

A useful answer came from a comparative paper on flies and mice, [Common Circuit Design in Fly and Mammalian Motion Vision](https://www.nature.com/articles/nn.4050). Both flies and mammals split photoreceptor output early into separate **ON** (brightness increase) and **OFF** (brightness decrease) pathways. You can see the basic split in this [ShaderToy demo](https://www.shadertoy.com/view/XtdyWj) (not my code).

Motion detection relies on correlating luminance changes across space and time. Psychophysics work shows we correlate opposite-contrast dots about as efficiently as same-contrast dots in reverse phi stimuli ([study](https://pubmed.ncbi.nlm.nih.gov/18848956)), and [biophysical simulations](https://dblp.org/rec/journals/neco/MoK03) along with [ON/OFF interaction studies](https://pubmed.ncbi.nlm.nih.gov/29261684) show that flipping contrast mid-step flips the sign of that correlation, reversing perceived direction.

## <span style="color:orange;">Why split the signal at all?</span>

The paper points to a simple biophysical constraint. As a bright edge moves across your vision, a motion neuron has to detect both rising and falling luminance, yet there is no known synaptic mechanism that excites a postsynaptic neuron equally when two inputs both increase and when both decrease their membrane potential.

Splitting luminance increments (ON) and decrements (OFF) into parallel channels solves that cleanly: motion neurons only ever have to correlate two positive signals. Reverse phi is just a side effect of that wiring.