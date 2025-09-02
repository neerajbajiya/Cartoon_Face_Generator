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
```
## Usage

Launch Jupyter Notebook:

jupyter notebook


Open either:

cartoon_face_dcgan.ipynb

06b-anime-dcgan.ipynb

Run through the cells following this workflow:

Load & preprocess dataset

Define DCGAN generator and discriminator

Train the model (observe training loss & generated samples)

Save or evaluate results (e.g., image grids at checkpoints)

## Dataset

The notebooks require a dataset of cartoon/anime faces. Suggested datasets:

CartoonSet (cartoon-style faces)

Danbooru2020 or Anime Faces Dataset (anime-style faces)

Expected Folder Structure:
data/
├── cartoon_faces/
│   └── *.jpg
└── anime_faces/
    └── *.jpg

🧠 Model & Training

The DCGAN model consists of:

Generator
Uses transposed convolutions to generate images from noise vectors.

Discriminator
Uses convolutional layers to classify images as real or fake.

Training Details:

Optimizer: Adam

Loss Function: Binary Cross-Entropy (BCE Loss)

Hyperparameters: learning rate, batch size, number of epochs

Adjustments may be made for cartoon/anime datasets to improve clarity and diversity

## Results & Outputs

Generated Images: Grids of cartoon/anime faces at training checkpoints

Training Behavior: Loss curves for generator & discriminator

Observations:

Improved clarity with more epochs

Increasing stylization & diversity in generated outputs

(Consider adding sample generated images in a results/ or examples/ folder.)
