# AI Security VK HSE - Security Analysis

## Project Overview

This project implements AI security analysis covering adversarial attacks, defenses, and various privacy vulnerabilities as part of HSE ML Security coursework. The implementation demonstrates vulnerability analysis across multiple attack vectors and defense strategies for different model types and datasets.

## Objectives

- **Task 1**: Implement adversarial attacks (FGSM, PGD) on ViT-5 model using ART library
- **Task 2**: Develop and evaluate defense mechanisms against adversarial attacks  
- **Task 3**: Implement membership inference attacks to detect data leakage
- **Task 4**: Investigate data poisoning through backdoor attacks on NLP models
- **Task 5**: Demonstrate model stealing attacks and implement protection mechanisms

## Project Structure

```bash
├── task1/
│   └── Task1_Adversarial_Attack.ipynb    # Adversarial attacks on ViT-5
├── task2/
│   └── Task2_Adversarial_Defense.ipynb   # Defense mechanisms evaluation
├── task3/
│   ├── Task3_Data_Leakage.ipynb         # Membership inference attacks
│   └── breast-cancer.csv                # Dataset for privacy analysis
├── task4/
│   └── Task4_Data_Poisoning.ipynb       # Backdoor attacks on NLP models
├── task5/
│   └── Task5_Model_Stealing.ipynb       # Model stealing and protection
├── .gitignore                           # Git ignore configuration
└── README.md                            # This file
```

## Technologies Used

- **PyTorch**: Deep learning framework for neural networks
- **timm**: Vision Transformer models and utilities
- **ART (Adversarial Robustness Toolbox)**: Attack and defense implementations
- **Transformers**: HuggingFace models and tokenizers
- **NumPy & Pandas**: Data processing and manipulation
- **Matplotlib & Seaborn**: Data visualization and analysis
- **Scikit-learn**: Traditional ML algorithms and metrics
- **Jupyter Notebooks**: Interactive development environment

## Features

### Task 1: Adversarial Attacks on Vision Models

- **Model**: Vision Transformer (ViT-5) on CIFAR-10
- **Attacks**: Fast Gradient Sign Method (FGSM) and Projected Gradient Descent (PGD)
- **Analysis**: accuracy degradation with varying epsilon values
- **Visualization**: Professional plots showing attack effectiveness
- **Results**: Demonstrates critical security vulnerabilities in vision models

### Task 2: Defense Mechanisms Evaluation

- **Input Preprocessing**: Gaussian noise, JPEG compression, total variation minimization
- **Adversarial Training**: Mixed clean/adversarial example training
- **Quantitative Analysis**: Defense effectiveness measurement
- **Trade-off Analysis**: Security vs performance evaluation
- **Best Defense**: JPEG compression with 63.5% total improvement

### Task 3: Data Leakage through Membership Inference

- **Dataset**: Breast cancer classification dataset
- **Attack**: Membership inference based on Shokri et al. (arXiv:1610.05820)
- **Method**: Shadow model training and attack classifier
- **Evaluation**: Privacy risk assessment and attack success rates
- **Mitigation**: Privacy-preserving training strategies

### Task 4: Data Poisoning and Backdoor Attacks

- **Target**: NLP sentiment analysis models
- **Method**: Embedding poisoning based on arXiv:2103.15543
- **Attack**: Backdoor insertion through trigger word embedding modification
- **Stealth**: Single embedding vector modification for minimal detection
- **Defense**: Poisoned data detection and filtering mechanisms

### Task 5: Model Stealing and Protection

- **Target**: Tabular classification models (HuggingFace tabular models)
- **Attack**: Black-box model extraction through API queries
- **API Simulation**: Realistic requestModel() function implementation
- **Defense**: Rate limiting, output perturbation, and pattern detection
- **Evaluation**: Theft success reduction and protection effectiveness

## Results Summary

### Adversarial Attacks (Tasks 1-2)

**Baseline Model Performance:**

- Clean Accuracy: 93.0%
- FGSM Attack Accuracy: 80.5% (12.5% drop)
- PGD Attack Accuracy: 55.0% (38.0% drop)

**Defense Effectiveness:**

- **Best Defense**: JPEG Compression (Aggressive) with quality=20
- **FGSM Improvement**: +16.0% (from 36.5% to 52.5%)
- **PGD Improvement**: +47.5% (from 6.5% to 54.0%)
- **Total Recovery**: +63.5% overall improvement

### Privacy Attacks (Tasks 3-4)

**Membership Inference (Task 3):**

- **Attack Success**: Demonstrated significant privacy leakage
- **Risk Assessment**: High vulnerability in trained models
- **Mitigation**: Privacy-preserving training strategies evaluated

**Data Poisoning (Task 4):**

- **Backdoor Success**: High attack success rate with minimal stealth
- **Clean Performance**: Maintained normal accuracy on clean data
- **Trigger Effectiveness**: Successful malicious behavior activation

### Model Stealing (Task 5)

**Attack Effectiveness:**

- **Target Model**: Real HuggingFace tabular model (Prior-Labs/tabpfn_2_5)
- **Theft Success**: 100% model agreement achieved
- **API Simulation**: Realistic black-box attack through requestModel()

**Defense Effectiveness:**

- **Protection**: 31.6% reduction in theft success
- **Query Blocking**: Early detection and blocking of suspicious patterns
- **Noise Defense**: Output perturbation reduces surrogate accuracy

## Security Analysis

The project demonstrates security vulnerabilities across multiple attack vectors:

### **Vulnerability Assessment:**

- **Adversarial Susceptibility**: Even robust ViT models are vulnerable to carefully crafted perturbations
- **Privacy Leakage**: Trained models can reveal information about training data
- **Data Poisoning**: Malicious training data can create hidden backdoors
- **Model Theft**: Black-box API access enables model extraction

### **Defense Evaluation:**

- **Multi-layer Protection**: Combining defenses provides better security
- **Trade-off Analysis**: Security improvements often come with performance costs
- **Practical Considerations**: Real-world deployment requires balanced approaches
- **Early Detection**: Pattern-based detection can prevent large-scale attacks

## Installation

### Prerequisites

```bash
# Core ML libraries
pip install torch torchvision timm numpy pandas matplotlib seaborn

# Adversarial robustness
pip install adversarial-robustness-toolbox

# NLP and transformers
pip install transformers datasets

# Traditional ML
pip install scikit-learn

# Jupyter environment
pip install jupyter notebook
```

### Setup

1. Clone the repository:

```bash
git clone <repository-url>
cd ai-security-2nd-attempt
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Download datasets (automatic on first run):

   - CIFAR-10 (Task 1-2)
   - Breast cancer dataset (Task 3)
   - TweetEval dataset (Task 4)
   - Wine dataset (Task 5)

4. Run notebooks in order: Task1 → Task2 → Task3 → Task4 → Task5

## Usage

### Running Adversarial Attacks (Task 1)

```bash
jupyter notebook task1/Task1_Adversarial_Attack.ipynb
```

### Running Defense Evaluation (Task 2)

```bash
jupyter notebook task2/Task2_Adversarial_Defense.ipynb
```

### Running Membership Inference (Task 3)

```bash
jupyter notebook task3/Task3_Data_Leakage.ipynb
```

### Running Data Poisoning (Task 4)

```bash
jupyter notebook task4/Task4_Data_Poisoning.ipynb
```

### Running Model Stealing (Task 5)

```bash
jupyter notebook task5/Task5_Model_Stealing.ipynb
```

### Expected Outputs

- **Task 1**: Accuracy vs epsilon plots, adversarial example visualizations
- **Task 2**: Defense effectiveness comparison charts, robustness metrics
- **Task 3**: Privacy risk analysis, attack success rates
- **Task 4**: Backdoor attack demonstrations, poisoning effectiveness
- **Task 5**: Model theft metrics, defense protection analysis

## Key Insights

### **Security Vulnerabilities:**

1. **Universal Susceptibility**: All model types are vulnerable to some form of attack
2. **Attack Diversity**: Multiple attack vectors exist (adversarial, privacy, poisoning, theft)
3. **Stealth Capabilities**: Many attacks can be performed without detection
4. **Real-world Impact**: These vulnerabilities affect production ML systems

### **Defense Strategies:**

1. **Multi-layer Approach**: Single defenses are insufficient against sophisticated attacks
2. **Trade-off Management**: Security improvements often impact performance
3. **Early Detection**: Pattern-based monitoring can prevent large-scale attacks
4. **Privacy by Design**: Incorporate privacy considerations from model design

### **Practical Recommendations:**

1. **Regular Auditing**: Continuously test models against known attacks
2. **Defense Integration**: Implement multiple complementary defenses
3. **Monitoring**: Deploy real-time attack detection systems
4. **Privacy Preservation**: Use privacy-preserving training techniques

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Implement your changes with proper documentation
4. Add tests for new functionality
5. Submit a merge request with detailed description

## Authors

- **Нийоншути Мартин** - Project implementation and security analysis
- **HSE ML Security Course** - Assignment requirements and technical guidance

## License

This project is developed for educational purposes as part of HSE coursework.

## Project Status

**Complete** - All 5 tasks fully implemented with analysis, visualization, and documentation.

- Task 1: Adversarial Attacks
- Task 2: Defense Mechanisms  
- Task 3: Data Leakage Analysis
- Task 4: Data Poisoning
- Task 5: Model Stealing

## Academic References

### Key Papers Referenced

1. **Shokri et al.** "Membership Inference Attacks against Machine Learning Models" (arXiv:1610.05820)
2. **Yang et al.** "Be Careful about Poisoned Word Embeddings" (arXiv:2103.15543)
3. **Madry et al.** "Towards Deep Learning Models Resistant to Adversarial Attacks" (arXiv:1706.06083)
4. **Goodfellow et al.** "Explaining and Harnessing Adversarial Examples" (arXiv:1412.6572)

### Datasets Used

- **CIFAR-10**: 60K 32x32 color images in 10 classes
- **Breast Cancer**: Medical dataset for classification
- **TweetEval**: Sentiment analysis dataset
- **Wine Quality**: Tabular dataset for model stealing

---

## Security Disclaimer

This project is for educational and research purposes only. The techniques demonstrated should not be used for malicious purposes. Always ensure proper authorization before testing security measures on any system.
