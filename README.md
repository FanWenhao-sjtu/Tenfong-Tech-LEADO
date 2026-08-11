# KnoShape-MoE

Code and dataset for the paper:

> **Knowledge-Constrained Shape Optimization with a Mixture-of-Experts Neural Operator for High-Confidence Design**
> Wenhao Fan, Yuanwei Bin, Jianghan Gu, Wenfa Luo, Jiao Xiang, Yuntian Chen, and Shiyi Chen.

**KnoShape-MoE** is a knowledge-constrained, high-confidence framework for vehicle aerodynamic shape optimization. It combines a knowledge-grounded design module based on retrieval-augmented generation (RAG) and vision-language models (VLMs) with a CFD-in-the-loop optimization module powered by a Mixture-of-Experts Neural Operator (MoE-NO).

The framework translates engineering knowledge and user intent into controllable geometric constraints, detects out-of-distribution design candidates through uncertainty estimation, and selectively invokes high-fidelity CFD simulations to improve optimization reliability.

## Dataset

The vehicle aerodynamic CFD dataset used in this work covers representative **MPV, SUV, and Sedan** geometries together with their drag coefficients (*C*<sub>d</sub>). The data were generated using the **TF-Lattice** lattice Boltzmann method (LBM) solver.

The dataset **will be made publicly available in this repository upon publication of the paper**.

Please check back after the paper is officially published. To receive notifications when the dataset is released, click **Watch** on this repository.

## Citation

A BibTeX entry will be provided here once the paper is published.

## Contact

For questions, please contact the corresponding author:

Yuanwei Bin
Email: [ybin@eitech.edu.cn](mailto:ybin@eitech.edu.cn)
