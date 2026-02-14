# RobustVisionLab

RobustVisionLab is a comprehensive deep learning repository focused on neural network robustness, adversarial security, and custom architecture implementation. The project is divided into two primary research areas:

## Project Components

### 1. Adversarial Attacks on ImageNet
This component explores the vulnerability of state-of-the-art classifiers (ResNet-34, DenseNet-121) to adversarial perturbations. It includes implementations of:
- Fast Gradient Sign Method (FGSM)
- Projected Gradient Descent (PGD)
- Patch-based adversarial attacks
- Transferability analysis between models

[Read more in the ImageNet README](./Jailbreaking%20Deep%20Models_%20Adversarial%20Attacks%20on%20ImageNet%20Classifiers/README.md)

### 2. CIFAR-10 Custom ResNet
A ground-up implementation of a Residual Network (ResNet) architecture for image classification on the CIFAR-10 dataset. Key focuses include:
- Custom implementation of residual blocks and skip connections
- Advanced data augmentation techniques
- Modular training and evaluation pipelines

[Read more in the CIFAR-10 README](./cifar/README.md)

---

## Tech Stack
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- TQDM
- Jupyter Notebooks
