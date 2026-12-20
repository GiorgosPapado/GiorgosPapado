# Hi, I'm Georgios Papadopoulos

Senior AI Engineer based in Thessaloniki, Greece.

I take AI systems from first idea to production. My current work is AI for agriculture:

- RAG chatbots in Greek and English, with reranking, grounding checks and a tool-calling agent
- crop maps of the whole of Greece from satellite time series
- computer vision for the field and the warehouse, including on edge devices

Before that I worked on vision-language models and VR gesture recognition, with two first-author papers:
[SADAMB](https://doi.org/10.3390/computers14100413) (2025) and
[VRGestures](https://doi.org/10.1007/978-3-031-50075-6_26) (2023).

I hold an MSc in Digital Media & Computational Intelligence from Aristotle University of Thessaloniki
(thesis: *Vision Transformer for Gesture Recognition from EMG Signals*, September 2024).

## Public projects

- **[gpapadopoulos.dev](https://gpapadopoulos.dev)** - My personal site: selected work, experience, projects, publications and CV.
- **[spatial-vqa](https://github.com/GiorgosPapado/spatial-vqa-public)** - Visual question answering about spatial relations (BLIP), an independent extension of the SADAMB paper's pipeline, trained on rule-generated labels. Test macro exact match 0.545 against 0.301 from the question text alone; left/right is at chance.
- **[edge-llm-greek](https://github.com/GiorgosPapado/edge-llm-greek)** - How far an offline Greek assistant (small LLM plus retrieval) can go on a phone. Early work: most results are from a desktop; the phone has had only short test runs.
- **[vr-gesture-recognition](https://github.com/GiorgosPapado/vr-gesture-recognition)** - Hand-gesture recognition for VR: dataset tooling, baselines and an ONNX export. 92% test accuracy on 24 gestures (one run, split by recording date, 2 test dates). Includes older Unity and WebXR controller clients.
- **[efficient-inference](https://github.com/GiorgosPapado/efficient-inference)** - Latency-aware subnet search for sEMG gesture recognition with a Once-for-All style transformer supernet. A small predictor estimates CPU latency with 3.9% mean error (5-fold CV, one laptop). Five sub-networks score 0.83-0.84 accuracy on 5 held-out subjects; single seed.
- **[vit-thesis](https://github.com/GiorgosPapado/vit-thesis)** - Code for my MSc thesis: Vision Transformers vs. PCA+SVM for EMG gesture recognition. The repo does not reproduce the thesis numbers.
- **[Tower-Defence](https://github.com/GiorgosPapado/Tower-Defence)** - A Unity 3D tower defence game with 8 waves, 3 turret types and a new low-poly look, plus a small builder AI trained with evolution strategies. On an earlier version it tied with a tuned hand-written strategy; the current version is not evaluated yet.

## Tower Defence

[![Gameplay: turrets firing on robot enemies](https://raw.githubusercontent.com/GiorgosPapado/Tower-Defence/main/docs/media/gameplay.gif)](https://github.com/GiorgosPapado/Tower-Defence)

| Title screen | Turrets up close |
|---|---|
| ![Title screen](https://raw.githubusercontent.com/GiorgosPapado/Tower-Defence/main/docs/media/gallery/current/title.jpg) | ![Turrets up close, staged capture](https://raw.githubusercontent.com/GiorgosPapado/Tower-Defence/main/docs/media/gallery/current/03-turrets.jpg) |

## Contact

[Website](https://gpapadopoulos.dev) · [LinkedIn](https://www.linkedin.com/in/george-papadopoulos-a3419123a/)
