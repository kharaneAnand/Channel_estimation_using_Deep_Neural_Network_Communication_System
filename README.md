
# Deep Learning-Based Channel Estimation for OTFS Systems

### A Model-Driven Deep Learning Framework Combining Orthogonal Matching Pursuit and Deep Neural Networks for Wireless Channel Estimation

**Institution:** Indian Institute of Technology Jodhpur  
**Department:** Electrical Engineering  
**Research Mentor:** Dr. Suraj Srivastava  
**Duration:** January 2026 – April 2026

---

## Overview

Orthogonal Time Frequency Space (OTFS) modulation is designed to improve wireless communication reliability in high-mobility environments where conventional OFDM systems face challenges due to Doppler shifts and rapidly varying channel conditions.

This project explores a model-driven deep learning approach for OTFS channel estimation by combining:

- **Orthogonal Matching Pursuit (OMP):** Recovers the sparse channel representation in the delay-Doppler domain.
- **Deep Neural Network (DNN):** Refines the preliminary OMP channel estimate by learning its residual estimation errors.

The work reproduces and extends an existing DNN-based OTFS channel estimation approach, introducing a residual scaling strategy to further improve estimation performance without additional network training.

## Research Objectives

- Investigate sparse channel estimation in the OTFS delay-Doppler domain.
- Develop a hybrid model-driven OMP-DNN channel estimation framework.
- Improve channel estimation accuracy through neural network-based residual refinement.
- Evaluate robustness under different channel conditions and mobility scenarios.
- Study the effect of residual scaling on Normalized Mean Square Error (NMSE).

## Proposed Methodology

The proposed framework consists of two primary estimation stages followed by residual scaling.

### 1. Sparse Channel Estimation using OMP

Orthogonal Matching Pursuit is employed to recover dominant channel paths from the received pilot observations.

- Exploits the sparse structure of the delay-Doppler channel.
- Identifies significant channel components.
- Produces an initial channel estimate.

### 2. Deep Neural Network Refinement

A five-layer fully connected Deep Neural Network refines the initial OMP estimate.

**Network Architecture:**

| Layer | Neurons | Activation |
|---|---:|---|
| Input | 512 | — |
| Hidden 1 | 1500 | Tanh |
| Hidden 2 | 1000 | Tanh |
| Hidden 3 | 750 | Tanh |
| Output | 512 | — |

The DNN learns to predict residual estimation errors between the preliminary OMP estimate and the actual channel response.

### 3. Residual Scaling Strategy

An additional residual scaling factor is introduced to control the DNN correction applied to the OMP estimate.

The final channel estimate is expressed as:

\[
\hat{H}_{final} = \hat{H}_{OMP} + \alpha \hat{\epsilon}_{DNN}
\]

Where:

- `H_OMP`: Initial OMP channel estimate.
- `ε_DNN`: DNN-predicted residual correction.
- `α`: Residual scaling factor.

Different scaling values are evaluated to determine the optimal correction strength.

**Best-performing value: α = 0.7**

This strategy improves estimation performance without requiring additional DNN training.

## Experimental Configuration

| Parameter | Configuration |
|---|---|
| Delay-Doppler grid | 4 × 64 |
| Channel sparsity | 6 paths |
| Carrier frequency | 2.1 GHz |
| User velocity | 100 m/s |
| Subcarrier spacing | 15 kHz |
| Training realizations | 20,000 |
| Training epochs | 120 |
| Batch size | 128 |
| Learning rate | 3 × 10⁻⁴ |
| Optimizer | RMSprop |
| DNN activation | Tanh |

**Implementation:** Python, NumPy and PyTorch.

## Results and Performance Analysis

The proposed OMP-DNN framework demonstrates improved channel estimation accuracy compared with standalone OMP.

### Key Findings

- Approximately **5 dB NMSE improvement** over OMP at an NMSE of 0.0012.
- Optimal residual scaling achieved at **α = 0.7**.
- Approximately 1 dB performance degradation under the evaluated urban-to-suburban channel mismatch.
- Consistent performance across Internet of Vehicles (IoV), high-speed railway and UAV scenarios.
- Improved NMSE performance across the evaluated SNR range.

### Residual Scaling Comparison

| Scaling Factor | Observed Behaviour |
|---|---|
| α = 0.3 | Under-correction |
| α = 0.5 | Moderate improvement |
| **α = 0.7** | **Best performance** |
| α = 1.0 | Slight over-correction at low SNR |

The results demonstrate the importance of balancing model-driven sparse estimation with learned residual refinement.

## Research Materials

| Resource | Description |
|---|---|
| [Research Paper](A_novel_Channel_Estimation_Method_based_on_Deep_Neural_Network_for_OTFS_system.pdf) | Detailed research methodology and experimental results |
| [Implementation Notebook](MLC_Project_B23EE1035.ipynb) | Python-based implementation |
| [Research Presentation](A%20NOVEL%20CHANNEL%20ESTIMATION%20METHOD%20BASED%20ON%20DEEP%20NEURAL%20NETWORK%20FOR%20OTFS%20SYSTEMS%20%282%29.pptx) | Project presentation |
| [Project Report](B23EE1035.pdf) | Additional project documentation |

## Technologies and Tools

- **Programming:** Python
- **Deep Learning:** PyTorch
- **Numerical Computing:** NumPy
- **Core Algorithms:** Orthogonal Matching Pursuit, Deep Neural Networks
- **Research Domain:** OTFS, Wireless Communications, Channel Estimation, Signal Processing

## Contributors

| Contributor | Contribution |
|---|---|
| **Anand Kharane** | Model implementation, result reproduction, residual scaling extension and research documentation |
| Goutham A S | Presentation design and result analysis |
| Hemant Kumar Mina | Research project |
| Katta Srijith Rathan | Research project |
| Keshamoni Adwith | Research project |

**Research Mentor:** Dr. Suraj Srivastava  
**Institution:** Indian Institute of Technology Jodhpur

## Future Scope

Potential directions for further investigation include:

- Adaptive or learnable residual scaling.
- Extension to MIMO-OTFS communication systems.
- Real-time implementation and hardware evaluation.
- Further investigation of generalisation under diverse channel conditions.

## References

1. Q. Li, Y. Gong, F. Meng, L. Han, and Z. Xu, "A Novel Channel Estimation Method Based on Deep Neural Network for OTFS System," Proceedings of the 15th International Congress on Image and Signal Processing, BioMedical Engineering and Informatics (CISP-BMEI), 2022.

2. P. Raviteja, K. T. Phan, and Y. Hong, "Embedded Pilot-Aided Channel Estimation for OTFS in Delay-Doppler Channels," IEEE Transactions on Vehicular Technology, 2019.

3. Relevant 3GPP channel modelling references.

---

**Research Project | IIT Jodhpur | 2026**
