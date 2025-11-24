# Tomato Mask R-CNN Pipeline

This repository contains a Mask R-CNN training and inference pipeline for tomato/plant images (Detectron2-based). The main notebook is `Mask_R_CNN.ipynb` and is written to run on Google Colab (with Google Drive) or on a local machine with a GPU.

**Contents**
- `Mask_R_CNN.ipynb` — main training / evaluation / visualization notebook

**Quick start (Colab)**
1. Open `Mask_R_CNN.ipynb` in Google Colab.
2. Mount your Google Drive and set `DATA_PATH = '/content/drive/MyDrive/archive'` (the notebook uses this by default).
3. Make sure your dataset follows COCO structure under `DATA_PATH`:
   - `annotations/train.json` and `annotations/test.json`
   - `train/images/` and `val/images/`
4. Run the notebook cells sequentially. The notebook installs required packages at the top (Detectron2 via the repo install line).

**Quick start (Local Linux/Windows with Python)**
1. Create and activate a virtual environment.
2. Install dependencies: `pip install -r requirements.txt` (Detectron2 may require a manual install matching your CUDA/PyTorch versions).
3. Set `DATA_PATH` in the notebook or modify the top cells to point to your dataset path.
4. Run the notebook with Jupyter or convert key steps into a script.

**Notes**
- The notebook expects a GPU for training. For small tests you can set `DEBUG = True` to run with fewer iterations.
- Large model checkpoints (e.g. `model_final.pth`) should be tracked with Git LFS if you plan to store them in the repo — consider tracking `*.pth` or `weights/*`.
- The notebook installs Detectron2 via `git+https://github.com/facebookresearch/detectron2.git` which may be slow on Colab; for local installs follow Detectron2's official instructions matching your CUDA.

**License**
This repository is licensed under the MIT License — see `LICENSE`.

**Author**
Repository maintained by `moussaidhicham`.
