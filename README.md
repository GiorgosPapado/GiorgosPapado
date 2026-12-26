# Hi, I'm Giorgos Papadopoulos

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

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/GiorgosPapado/gym-buddy"><img src="assets/gym-buddy.gif" alt="The same 3D coach doing a dumbbell shoulder press, jumping jacks and a reverse lunge" width="100%"></a><br>
<b><a href="https://github.com/GiorgosPapado/gym-buddy">Gym Buddy</a></b>: a 3D coach for 72 exercises, in the browser and on Android. Works offline.
</td>
<td width="50%" valign="top">
<a href="https://github.com/GiorgosPapado/Tower-Defence"><img src="https://raw.githubusercontent.com/GiorgosPapado/Tower-Defence/main/docs/media/gameplay.gif" alt="Tower Defence gameplay: turrets firing on robot enemies" width="100%"></a><br>
<b><a href="https://github.com/GiorgosPapado/Tower-Defence">Tower Defence</a></b>: a Unity game with a small trained AI that plays it and helps test the balance.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/GiorgosPapado/vr-gesture-recognition"><img src="assets/vr-hand-gestures.gif" alt="Realistic 3D hands replaying real recordings: Grab and Infinity with the left and right hand, then Zoom and Teleportation with both hands" width="100%"></a><br>
<b><a href="https://github.com/GiorgosPapado/vr-gesture-recognition">VR gestures</a></b>: 0.92 test accuracy on 24 hand gestures: 11 for each hand and 2 for both hands. Recorded in Unity, hands-free: the voice commands "begin" and "stop" controlled each recording. The 3D hands are modelled in code and replay recordings from the <a href="https://doi.org/10.5281/zenodo.8027807">VRGestures dataset</a> (CC BY 4.0).
</td>
<td width="50%" valign="top">
<a href="https://github.com/GiorgosPapado/spatial-vqa-public"><img src="https://raw.githubusercontent.com/GiorgosPapado/spatial-vqa-public/main/docs/images/results.png" alt="Bar charts: the model beats the baselines for above, below, behind and in front, and is at chance for left and right" width="100%"></a><br>
<b><a href="https://github.com/GiorgosPapado/spatial-vqa-public">Spatial VQA</a></b>: answers questions about where objects are. 0.525 exact match against 0.318 without the image; left and right are still at chance.
</td>
</tr>
</table>

## Public projects

- **[gpapadopoulos.dev](https://gpapadopoulos.dev)** - My personal site: selected work, experience, projects, publications and CV.
- **[spatial-vqa](https://github.com/GiorgosPapado/spatial-vqa-public)** - Visual question answering about spatial relations (BLIP), an independent extension of the SADAMB paper's pipeline, trained on rule-generated labels. Test macro exact match 0.525 against 0.318 from the question text alone; left/right is at chance.
- **[edge-llm-greek](https://github.com/GiorgosPapado/edge-llm-greek)** - How far an offline Greek assistant (small LLM plus retrieval) can go on a phone. Early work: most results are from a desktop; the phone has had only short test runs.
- **[vr-gesture-recognition](https://github.com/GiorgosPapado/vr-gesture-recognition)** - Hand-gesture recognition for VR: dataset tooling, baselines and an ONNX export. 92% test accuracy on 24 gestures (one run, split by recording date, 2 test dates). Includes older Unity and WebXR controller clients.
- **[efficient-inference](https://github.com/GiorgosPapado/efficient-inference)** - Latency-aware subnet search for sEMG gesture recognition with a Once-for-All style transformer supernet. A small predictor estimates CPU latency with 3.9% mean error (5-fold CV, one laptop). Five sub-networks score 0.83-0.84 accuracy on 5 held-out subjects; single seed.
- **[vit-thesis](https://github.com/GiorgosPapado/vit-thesis)** - Code for my MSc thesis: Vision Transformers vs. PCA+SVM for EMG gesture recognition. The repo does not reproduce the thesis numbers.
- **[gym-buddy](https://github.com/GiorgosPapado/gym-buddy)** - A 3D exercise coach for the browser and Android: 72 animated exercises with voice cues in English and Greek (three more languages in beta). General fitness guidance, not medical advice.
- **[Tower-Defence](https://github.com/GiorgosPapado/Tower-Defence)** - A Unity 3D tower defence game with 8 waves, 3 turret types and a new low-poly look, plus a small builder AI trained with evolution strategies. On an earlier version it tied with a tuned hand-written strategy; the current version is not evaluated yet.

## Results at a glance

| Project | Result | Case study |
|---|---|---|
| VR gestures | Test accuracy 0.92 on 24 gestures. Validation macro-F1 rose from 0.43 to 0.90 after finding that the joint "positions" never changed and switching to joint rotations | [read](https://gpapadopoulos.dev/work/vr-gestures.html) |
| Spatial VQA | Exact match 0.525 vs 0.318 for question text alone; left/right at chance, so those questions go to a rule route | [read](https://gpapadopoulos.dev/work/spatial-vqa.html) |
| Offline Greek assistant | Unanswerable questions still answered fell from 67% to 27% with a better refusal score; Greeklish retrieval 1% → 96% by converting to Greek script first; 98 and 25 tokens/s on a phone | [read](https://gpapadopoulos.dev/work/edge-llm-greek.html) |
| Efficient inference | Latency predictor error 3.9% vs 17.1% from parameter count; 0.83-0.84 accuracy on unseen people, under 3 ms on a laptop CPU | [read](https://gpapadopoulos.dev/work/efficient-inference.html) |
| MSc thesis | ViT 0.83 vs PCA+SVM 0.62 on five gestures (thesis numbers, single run) | [read](https://gpapadopoulos.dev/work/vit-thesis.html) |
| Tower Defence | Builder AI tied a tuned one-turret strategy, which exposed a balance problem in the game | [read](https://gpapadopoulos.dev/work/tower-defence.html) |

## Contact

[Website](https://gpapadopoulos.dev) · [LinkedIn](https://www.linkedin.com/in/giorgos-papadopoulos-a3419123a/)
