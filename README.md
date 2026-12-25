# ExpressiveShift: Face Attribute Manipulation with a Variational Autoencoder

[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)](https://www.python.org/downloads/release/python-3120/)
[![PyTorch 2.3.0](https://img.shields.io/badge/PyTorch-2.3.0-red?style=for-the-badge&logo=pytorch)](https://pytorch.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

## 📝 Project Description

**ExpressiveShift** is a deep learning project that leverages a **Variational Autoencoder (VAE)** to manipulate facial attributes on the CelebA dataset. The project demonstrates how a VAE can learn a meaningful latent space representation of images, allowing for precise and controllable alterations of features like "smiling" or "wearing eyeglasses".

The core idea is to identify the **difference vector** in the latent space between images that possess a specific attribute and those that do not. This vector, when added to the latent representation of a new image, effectively "shifts" the image towards that desired attribute.

This project is a great example of applying a VAE to generative tasks and understanding its capabilities in handling high-dimensional image data.

---

## 🚀 How It Works

The VAE architecture consists of two main components:

- **Encoder**: Compresses a 128x128 face image into a 200-dimensional latent vector.
- **Decoder**: Reconstructs the image from the 200-dimensional latent vector.

The key to the **ExpressiveShift** method is the manipulation of the latent space:

1.  **Calculate the Average Latent Vectors**: The VAE encodes all images with and without a specific attribute (e.g., `Smiling`) to generate their respective average latent vectors.
2.  **Determine the Difference Vector**: The difference between the two average latent vectors is calculated. This vector represents the "essence" of the attribute.
3.  **Apply the Shift**: The difference vector is added to a new image's latent vector.
4.  **Generate the New Image**: The modified latent vector is passed through the decoder to produce an image with the new attribute.



---

## 🎨 Results

The project notebook includes several visualizations showcasing the effectiveness of the model. Below are a few examples of the manipulations performed on an unseen face image.

### **Adding a Smile**
The difference vector for "smiling" is calculated and applied to a neutral image, resulting in a subtle yet noticeable change in expression.


### **Adding Eyeglasses**
Similarly, a difference vector for "eyeglasses" is used to add glasses to a face that did not originally have them.


---

## Run the notebook

Use Python 3.11 and a compatible PyTorch installation. GPU acceleration is useful for training.

```bash
git clone https://github.com/Nishant2102/ExpressiveShift.git
cd ExpressiveShift
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab Model_on_Celeba.ipynb
```

Prepare the CelebA dataset under the root passed to `get_dataloaders_celeba` in the notebook. Follow the dataset's usage terms. Check local data and checkpoint paths before running cells in order. The helper modules implement data loading, training, evaluation and plotting. The repository includes a model checkpoint, not the training dataset.

## Interpreting the examples

Compare the input and its unmodified reconstruction before inspecting an attribute shift. Reconstruction blur and correlated changes to other facial features can affect the result. The notebook provides qualitative examples, not a quantitative accuracy benchmark.
