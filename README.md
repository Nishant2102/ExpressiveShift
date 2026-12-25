# ExpressiveShift

What happens if you take the average encoding of smiling faces and subtract the average encoding of faces without a smile?

In [this notebook](Model_on_Celeba.ipynb) I used a variational autoencoder trained on CelebA to try that out. The encoder turns each 128 × 128 image into a vector with 200 values. Adding a fraction of the difference vector before decoding lets me vary the smile. I tried the same idea with eyeglasses.

Compare the edited face with the plain reconstruction first. Some detail is already lost when the model encodes and decodes the original image. The examples also show why it's hard to change one attribute in isolation.

## Running the notebook

```bash
git clone https://github.com/Nishant2102/ExpressiveShift.git
cd ExpressiveShift
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab Model_on_Celeba.ipynb
```

Use Python 3.11. You'll need your own copy of CelebA under the data root passed to `get_dataloaders_celeba`. Check the dataset terms and update the paths in the notebook for your machine. The repo includes [a checkpoint](vae_celeba_02.pt). Training from scratch is much faster with a GPU.
