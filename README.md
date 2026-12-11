# DSCI 552 - Final Project

Transfer learning for seven scene classes using ResNet50, ResNet101,
EfficientNetB0, and VGG16.

- [Notebook](Oliver_Austin_Final_Project.ipynb)
- [Assignment](final_project.pdf)

The images are in `data/seg_train/` and `data/seg_test/`.

Use Python 3.11 and install the packages with `pip install -r requirements.txt`.
For an NVIDIA GPU on Windows, install this PyTorch build first:

```powershell
python -m pip install torch==2.7.1 --index-url https://download.pytorch.org/whl/cu128
```

Open the notebook in Jupyter or VS Code and run all cells from this folder with
a fresh kernel. The seed is 552. The notebook uses Keras with the PyTorch backend.
The first run needs internet access to download ImageNet weights to
`.keras_cache/`. Running on a GPU is faster than on a CPU.

ResNet101 is used for the assignment's "ResNet100". The notebook explains the
data cleanup, validation split, and results. The original images are unchanged.
