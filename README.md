# Biomedical Data Machine Learning

Sangmyung University(BioHealth) — Biomedical Data Machine Learning Lab coursework (생체데이터기계학습실습).

## Projects

| Project | Description |
| --- | --- |
| [Mushroom classification](mushroom-classification/) | Classifies edible vs. poisonous mushrooms from 22 categorical features using SVM, decision trees, and a neural network. |
| [Chest X-ray pneumonia classification](chest-xray-pneumonia/) | Compares plain and residual CNNs with and without data augmentation; evaluates on the official held-out test set and visualizes predictions with Grad-CAM. |
| [Breast ultrasound lesion segmentation](breast-ultrasound-segmentation/Final_BUSI_UNet.ipynb) | Segments malignant lesions in BUSI with a TensorFlow/Keras U-Net. Reports a mean Dice score of 0.5742 on 41 held-out images. |

## Setup

Clone this repository:

```bash
git clone https://github.com/maxx0214/biomedical-data-ml.git
cd biomedical-data-ml
```

Create a virtual environment with Python 3.12 for mushroom classification or Python 3.11 for the medical imaging notebooks.

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS/Linux, use `source .venv/bin/activate`.

### Mushroom classification

```bash
cd mushroom-classification
python -m pip install -r requirements.txt
python -m jupyter lab mushroom_classification.ipynb
```

Place `mushrooms.csv` alongside the notebook, select the environment's Python kernel, and run every cell in order.

### Chest X-ray pneumonia classification

```bash
cd chest-xray-pneumonia
python -m pip install -r requirements.txt
python -m jupyter lab chest_xray_pneumonia.ipynb
```

Download [Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) separately. Place the extracted `chest_xray/` folder or `chest-xray-pneumonia.zip` alongside the notebook, or configure `LOCAL_DATA` / `XRAY_DATA` to point to the dataset. Then run the cells in order. CUDA is used automatically if available. A compatible PyTorch build is needed for GPU training.

The notebook writes evaluation artifacts to `xray_results/` by default.

### Breast ultrasound lesion segmentation

```bash
cd breast-ultrasound-segmentation
python -m pip install jupyterlab tensorflow numpy pillow scipy scikit-learn matplotlib
python -m jupyter lab Final_BUSI_UNet.ipynb
```

Download the [Breast Ultrasound Images Dataset (BUSI)](https://www.kaggle.com/datasets/aryashah2k/breast-ultrasound-images-dataset). Place the extracted `Dataset_BUSI_with_GT/` folder alongside the notebook or set `DATA_DIR` to its location. In Kaggle, attach the dataset and run the cells in order. The notebook includes a side-by-side comparison of the original ultrasound, the ground-truth mask, and the predicted mask.

### Combined setup for the mushroom and chest X-ray projects (optional)

```bash
python -m pip install -r requirements.txt
```

Keep datasets, local environments, and standalone generated artifacts outside version control. The BUSI notebook includes its saved evaluation results.

**Educational use only:** these models are not intended for mushroom consumption decisions or medical diagnosis.
