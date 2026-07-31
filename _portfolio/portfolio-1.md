---
title: "Automatic Vectorization Of Raster Images Into SVG Format Using Vision Transformer and Attention Mechanisms"
excerpt: "My bachelor's degree thesis, Vision transformer backbone and attention mechanisms to go from raster to vector images<br/><img src='/images/photo_comparaison_pfe_mais.jpg'>"
collection: portfolio
---
Repository: https://github.com/Amir-Bitam/Vectorisation-Automatique-d-Images-Matricielles-par-Deep-Learning

Image vectorization — converting raster images into scalable vector graphics (SVG) — is a fundamental yet challenging problem in computer vision. Classical approaches such as contour tracing handle simple inputs adequately but fail on complex scenes, while optimization-based methods improve quality at the cost of inference speed and generalizability. This thesis proposes a deep learning-based vectorization pipeline using Vision Transformer (ViT) architectures, where the self-attention mechanism captures long-range spatial dependencies across image patches, guiding decomposition into semantically coherent regions subsequently translated into compact vector primitives. Differentiable rendering bridges the gap between vector representation and pixel-level supervision, enabling direct gradient-based optimization of SVG parameters. Qualitative and quantitative experiments demonstrate competitive reconstruction accuracy and inference speed compared to state-of-the-art approaches, alongside a user interface for interactive parameter control and result visualization.
