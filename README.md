# AI Security VK HSE - Adversarial Attacks and Defenses

## Project Overview

This project implements comprehensive adversarial attack and defense mechanisms for AI security as part of HSE ML Security coursework. The implementation demonstrates vulnerability analysis of Vision Transformer (ViT) models and various defense strategies.

## Objectives

- Task 1: Implement adversarial attacks (FGSM, PGD) on ViT-5 model using ART library
- Task 2: Develop and evaluate defense mechanisms against adversarial attacks
- Dataset: CIFAR-10 image classification
- Model: Vision Transformer (ViT-5) pretrained and fine-tuned

## Project Structure

```bash
├── part1_model_security/
│   └── task1/
│       ├── Task1_Adversarial_Attack.ipynb    # Adversarial attacks implementation
│       ├── data/                             # CIFAR-10 dataset
│       └── results/                          # Generated plots and analysis
    |__task2/ 
    |    └── Task2_Adversarial_Defense.ipynb   # Defense mechanisms                             
├── .gitlab-ci.yml                             # CI/CD pipeline configuration
└── README.md                                  # This file
```

## Technologies Used

- **PyTorch**: Deep learning framework
- **timm**: Vision Transformer models
- **ART (Adversarial Robustness Toolbox)**: Attack and defense implementations
- **NumPy & Matplotlib**: Data processing and visualization
- **Jupyter Notebooks**: Interactive development environment

## Features

### Task 1: Adversarial Attacks

- ViT-5 model loading and CIFAR-10 preprocessing
- Fast Gradient Sign Method (FGSM) attacks with multiple epsilon values
- Projected Gradient Descent (PGD) attacks
- Comprehensive accuracy analysis and visualization
- Professional plots showing accuracy vs perturbation strength

### Task 2: Defense Mechanisms

- Adversarial training with mixed clean/adversarial examples
- Input preprocessing defenses:
  - Gaussian Noise augmentation
  - JPEG compression
  - Total variation minimization
  - Bit squeezing
  - Spatial smoothing
- Quantitative defense effectiveness analysis
- Visual comparison of defended vs undefended models

## Results Summary

**Baseline Model Performance:**

- Clean Accuracy: 93.0%
- FGSM Attack Accuracy: 80.5% (12.5% drop)
- PGD Attack Accuracy: 55.0% (38.0% drop)

**Defense Effectiveness:**

- Adversarial Training: Maintained clean accuracy while improving robustness
- Gaussian Noise: Minimal impact on clean accuracy
- JPEG Compression: Reduced attack effectiveness at cost of clean accuracy
- Total Variation Minimization: Mixed results with trade-offs

## Security Analysis

The project demonstrates:

- Vulnerability Assessment: Quantifies model susceptibility to adversarial perturbations
- Defense Evaluation: Systematic testing of multiple defense strategies
- Practical Insights: Real-world trade-offs between security and performance
- **Comprehensive Metrics**: Accuracy drops, success rates, and robustness scores

## Installation

### Prerequisites

```bash
pip install torch torchvision timm art numpy matplotlib scipy
```

### Setup

1. Clone the repository
2. Install dependencies
3. Download CIFAR-10 dataset (automatic on first run)
4. Run Jupyter notebooks in order: Task1 → Task2

## Usage

### Running Adversarial Attacks (Task 1)

```bash
jupyter notebook Task1_Adversarial_Attack.ipynb
```

### Running Defense Evaluation (Task 2)

```bash
jupyter notebook Task2_Adversarial_Defense.ipynb
```

### Expected Outputs

- Accuracy vs epsilon plots
- Adversarial example visualizations
- Defense effectiveness comparison charts
- Comprehensive analysis reports

## CI/CD Pipeline

The `.gitlab-ci.yml` file configures:

- **Static Application Security Testing (SAST)**: Automated code security analysis
- **Security Scanning**: Vulnerability detection in dependencies
- **Automated Testing**: Pipeline execution on each commit

## Key Insights

1. **Adversarial Vulnerability**: Even robust ViT models are susceptible to carefully crafted perturbations
2. **Defense Trade-offs**: Security improvements often come with accuracy costs
3. **Multi-Defense Strategy**: Combining defenses provides better protection than single approaches
4. **Practical Considerations**: Real-world deployment requires balancing security and performance

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Implement your changes with proper documentation
4. Submit a merge request

## Authors

- **Нийоншути Мартин** - Project implementation and analysis
- **HSE ML Security Course** - Assignment requirements and guidance

## License

This project is developed for educational purposes as part of HSE coursework.

## Project Status

 **Complete** - Both Task 1 and Task 2 fully implemented with comprehensive analysis and documentation.

---
