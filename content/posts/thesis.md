+++
title = "My thesis in TLDR"
date = "2023-01-01"

[taxonomies]
tags = ["vision", "thesis", "face", "brain", "eeg"]
+++

Most face perception studies agree that we process faces from our own race or species differently than unfamiliar ones. The question I wanted to answer in my thesis was simpler: **when** does that split actually start? Right away in early visual processing, or later once higher level recognition kicks in?

You can read the published paper [here](https://www.tandfonline.com/doi/full/10.1080/13506285.2024.2415721#abstract). Below is the short version.

## <span style="color:orange;">A note on the word "race"</span>

I do not treat race as a biological category. The term comes from the "other-race effect" literature, and in my experiments it only meant visual familiarity. Because I collected data in Antalya, I used East Asian faces as the unfamiliar category simply because participants rarely saw them day to day.

## <span style="color:orange;">Setup: basic level and spatial frequencies</span>

Most EEG face studies ask subordinate questions like gender, identity, or familiarity. I wanted to stay as low level as possible, so I kept the task at the **basic level**: participants only pressed one key if they saw a face, and another if they did not.

To separate early coarse structure from fine detail, I filtered the stimuli by spatial frequency based on the **coarse to fine** theory of vision: the brain grabs the blurry global gist (low spatial frequencies, LSF) first, then fills in sharp details (high spatial frequencies, HSF).

| ![SF](/images/sf.png)|
|:-:|
| *How the brain processes coarse (LSF) and fine (HSF) visual information.*|

We recorded EEG from 30 participants in two weeks (with a lot of help from my lab friends Nurullah, Furkan, and Semih). I focused on occipital and parieto occipital electrodes (**O1, O2, PO3, PO4, PO7, PO8**) across three erps:

* **P100:** early visual processing
* **N170:** face-sensitive structural encoding
* **N250:** familiarity and identity processing

## <span style="color:orange;">What I found</span>

* **No early other-race effect:** Asian and Caucasian faces showed no significant difference at P100 or N170. Differences only showed up later at N250 (especially over PO electrodes), which points away from early visual differences.
* **Species differences depend on fine detail:** Other-species faces did not differ from human faces in low spatial frequencies. The split appeared in high spatial frequencies and broadband images as early as P100, and grew stronger at N170 and N250.

> **Note:** Because of journal length limits, the N250 results were left out of the published paper and only appear in the full thesis.

## <span style="color:orange;">Tools and stack</span>

### <span style="color:orange;">Open-source tools I built for this</span>

* **[EasyLab](https://github.com/altunenes/easylab):** A Python GUI I wrote for my lab to batch resize, rename images for E-Prime 3.0, and apply Fourier and Butterworth spatial frequency filters.
* **[Scramblery](https://github.com/altunenes/scramblery):** Image scrambling tool for control stimuli, with an [online JS demo](https://altunenes.github.io/scramblery/scramblerydemo.html).
* **[butter2d](https://github.com/altunenes/butter2d):** A Rust implementation of the Butterworth filter.

### <span style="color:orange;">Lab stack</span>

* **BrainVision** for EEG recording and initial filtering.
* **E-Prime 3.0** for experiment design. Buggy enough to make me think about building an open-source Rust replacement someday.
* **R** for all data analysis ([workflow gist](https://gist.github.com/altunenes/7081d34140335dd7764a92a7bfd12f1d)).

### <span style="color:orange;">Fuel</span>

Large amounts of whatever coffee was around, Candlemass on repeat, and Nurullah, Furkan, and Semih keeping the lab sessions alive.