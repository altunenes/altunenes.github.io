+++
title = "Coarse to fine in language models"
date = "2026-11-07"

[taxonomies]
tags = ["coarse-to-fine", "pareidolia", "ai", "vision", "perception"]
+++

Human vision has an old theory called coarse to fine: grab the blurry gist of a scene first from low spatial frequencies, then use it to guide slower processing of fine details (I covered it in an [earlier post](/posts/pareidolia/)).

This week I read [Next-Concept Modeling](https://arxiv.org/abs/2610.14162) (Kumbong et al., 2026), which brings the same idea to text. Instead of writing one word after another, the model compresses text into a few levels of codes. The first level is short and holds the rough global structure, and each next level adds detail. A transformer generates one level at a time, and all codes inside a level in parallel. They report 10 to 31 times faster generation than the best diffusion language models at similar quality, plus better results on Sudoku.

Image models already went this way. [VAR](https://arxiv.org/abs/2404.02905) does "next scale prediction", starting from a tiny image and stepping up in resolution. Sander Dieleman showed that diffusion models act like [spectral autoregression](https://sander.ai/2024/09/02/spectral-autoregression.html): they build low spatial frequencies first and high ones later. Now text is following for the same reason the theory gives for the brain: efficiency.

What I find funny is that in my own work, coarse to fine did not always hold. In my [earlier post](/posts/pareidolia/), Gemini saw illusory faces mostly in the blurry, coarse versions of images. In my [EEG study](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4341900) (now under review), the human brain did not show a face response to illusory faces from the coarse version at all, only a weak one from fine details. Blur a wall socket and you get two dark blobs and a line, almost the textbook definition of a face, and the brain still did not buy it. The model followed the textbook; humans did not.

There is another way to read that Gemini result. Plenty of internet text says "this looks like a face" next to sockets, cars, and clouds, and blurred images look closer to those generic templates. The model may be returning the answer it knows humans give, rather than seeing a face. In EEG terms, it could be all behavioural report and no N170. Asking the model how it decided does not help, because its explanation is also just generated text.

My human participants also said "face" almost every time. The interesting signal was only in the EEG: when the face response arrived, and from which frequencies. Coarse to fine models have explicit levels, so for once we could ask a machine the same question: at which level does it decide there is a face?