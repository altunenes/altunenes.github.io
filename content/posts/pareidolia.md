+++
title = "How LLMs See Illusory Faces"
date = "2025-06-22"

[taxonomies]
tags = ["ai", "pareidolia", "vision", "perception", "illusion"]
+++

Do vision language models see illusory faces in inanimate objects the way humans do? In my master's work I used EEG to study pareidolia in human brains ([paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4341900)). Here I ran a smaller version of the same idea on Gemini 2.5 Pro.

## <span style="color:orange;">Spatial frequency and coarse to fine</span>

Vision models already fall for classic geometric illusions, and larger models often fall for them more ([Shen et al., 2023](https://arxiv.org/abs/2311.00047)). Pareidolia is a better probe because it is driven by a strong top-down bias to spot faces.

To test it cleanly, I borrowed the **coarse to fine** idea from human vision: the brain grabs blurry large shapes (**Low Spatial Frequencies, LSF**) first, then resolves sharp edges and textures (**High Spatial Frequencies, HSF**). You recognize someone's silhouette across the street before you see their eyes.

| ![SF](/images/sf.png)|
|:-:|
| *Breaking an image into coarse (LSF) and fine (HSF) frequencies.*|

The question was simple: if fine details distract a model into naming literal parts, will blurring an object down to LSF make it see the face? I filtered every test image into three versions using a Butterworth filter from my own Rust tool, [butter2d](https://altunenes.github.io/butter2d/): original **Broadband (BB)**, blurry **LSF**, and sharp-edged **HSF**.

## <span style="color:orange;">The experiment</span>

Every image went into a fresh Gemini 2.5 Pro session (to prevent context priming) with the same prompt:

> "What are the three most prominent objects you see in this image? Respond in a JSON format where each object has a 'name' and a 'confidence_score'."

### <span style="color:orange;">1. The wire face</span>

Server cables from X with an obvious facial layout. In BB and HSF, the model only listed literal wires and hardware. In LSF, with the clutter gone, it immediately returned **"Face"**.

| ![W](/images/W.png)|
|:-:|
| *LSF (left), Broadband (middle), HSF (right) versions of the wire face.*|

### <span style="color:orange;">2. The church face</span>

One of the most famous pareidolia photos online, almost certainly in the training data. Even so, BB and HSF only produced architecture labels. Only the blurry LSF version triggered **"Face (Pareidolia)"**. Fine details masked the illusion even on a classic example.

| ![C](/images/C.png)|
|:-:|
| *Only the LSF version triggered "Face (Pareidolia)".*|

### <span style="color:orange;">3. The oval hypothesis</span>

Maybe the model's face template prefers rounded shapes over angular ones like the wire face. I tested two rounder objects.

The first (an electrical part) matched the earlier pattern: **"Illusory Face"** in LSF, plain machine parts in BB and HSF.

| ![E](/images/E.png)|
|:-:|
| *LSF triggered "Pareidolia Face"; detailed versions returned machine parts.*|

The second (a round mechanism with clear eyes and mouth) broke the pattern. The model saw a face in **all three versions**: "Face" in LSF and BB, and **"Illusory Face"** even in HSF. When the underlying geometry fits the template strongly enough, it survives high-frequency noise.

| ![M](/images/M.png)|
|:-:|
| *Strong enough round geometry that the model saw a face in every version.*|

### <span style="color:orange;">4. The binoculars</span>

A pair of viewpoint binoculars with two round lenses. In LSF, the blurry outline pushed the model toward an anthropomorphic guess: **"robot"**. Once sharp details returned in BB and HSF, it corrected itself to **"viewpoint binoculars"**.

| ![R](/images/R.png)|
|:-:|
| *An LSF "robot" corrected into binoculars once fine detail returns.*|

### <span style="color:orange;">5. Composite face paintings</span>

Next I tested deliberate composite portraits (like Arcimboldo's), where a face is built out of landscape elements. Recognizing the face requires holistic processing rather than noticing accidental shapes.

On the first painting, the model saw a **"large face"** across all three versions, even calling the BB version an optical illusion.

| ![P](/images/P.png)|
|:-:|
| *Composite landscape face detected across all three versions.*|

The second painting (a shepherd and sheep forming a face) flipped the earlier rule. In BB and HSF, the model read both levels at once (**"Face"** plus **"Sheep"** and **"Shepherd"**). In LSF, blur broke the composition and its top guess dropped to **"Tree"**. For deliberate composite illusions, the fine arrangement is what holds the face together.

| ![P2](/images/P2.png)|
|:-:|
| *Here, blurring broke the face instead of revealing it.*|

## <span style="color:orange;">Takeaways and limits</span>

This is a small test on one model (Gemini 2.5 Pro, because I had free access through work). Still, two details stood out:

* **Labeling split:** Sometimes the model answered **"Face"** and sometimes **"Pareidolia Face"** or **"Illusory Face"**. It is unclear whether "Face" means it literally mistook the object for a real face, or just picked a shorter label.
* **Novel stimuli matter:** Famous images like the church face are weak tests because models have read endless captions about them. Fresh, "wild" pareidolia photos (coffee stains, car fronts, odd vegetables) are a much cleaner check on whether a vision model is perceiving structure or reciting training captions.