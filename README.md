# Cartoon Face Generator (DCGAN)

A deep learning project that generates cartoon-style (including anime) faces using a Deep Convolutional Generative Adversarial Network (DCGAN) architecture implemented in Jupyter notebooks.

##  Repository Overview

- **`cartoon_face_dcgan.ipynb`**  
  Experimental notebook for training a DCGAN model to generate cartoon-style faces from scratch.

- **`06b-anime-dcgan.ipynb`**  
  A variant focused on training the DCGAN specifically on anime-style face datasets.

##  Table of Contents

1. [Project Description](#project-description)  
2. [Features](#features)  
3. [Tech Stack](#tech-stack)  
4. [Getting Started](#getting-started)  


##  Project Description

This project demonstrates how GANs—specifically DCGANs—can be used to generate new, synthetic images of cartoon or anime-style faces. Using Jupyter notebooks makes it easy to visualize the process and results step-by-step.

##  Features

- Fully documented Jupyter notebooks for hands-on experimentation
- DCGAN architecture adapted for cartoon/anime facial image generation
- Visualization of training progress, loss curves, and generated samples
- Modular code structure for data loading, model creation, training, and evaluation

##  Tech Stack

- **Python**  
- **Jupyter Notebook**  
- **PyTorch** (or **TensorFlow**) — confirm which deep learning framework is used in the notebooks  
- **NumPy**, **Pandas**, **Matplotlib** for data processing and visualization

*(Include the actual framework after verifying in the notebook.)*

##  Getting Started

### Prerequisites

- Python 3.7 or above  
- Jupyter Notebook or JupyterLab  
- Deep learning framework (e.g., `torch` or `tensorflow`)  
- Standard scientific libraries (`numpy`, `matplotlib`, etc.)

### Installation

```bash
# Clone the repository
git clone https://github.com/neerajbajiya/Cartoon_Face_Generator.git
cd Cartoon_Face_Generator

# (Optional) Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\\Scripts\\activate

# Install dependencies
pip install jupyter numpy matplotlib torch torchvision
# Or, if using TensorFlow:
# pip install tensorflow
