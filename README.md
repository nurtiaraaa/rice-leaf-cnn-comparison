# Rice Leaf Disease Classification: From-Scratch vs. Pre-trained CNNs

Code accompanying the paper *"Rice Leaf Disease Classification with Convolutional Neural Networks: A Comparison of From-Scratch and Pre-trained Models"* (Nurfauziah, Fadhila, Anwar, Pravitasari; Universitas Padjadjaran).

## Contents
| File | Description |
|---|---|
| `rice_leaf_cnn_comparison.ipynb` | Google Colab notebook with all outputs: data split, EDA, six models, evaluation, Wilson CIs, confusion matrices, Grad-CAM |
| `requirements.txt` | Software versions used (Keras 3.15.1, TensorFlow 2.21.0) |

## Data
Rice Leaf Disease Image Samples (Sethy, 2020), Mendeley Data, V1: https://doi.org/10.17632/fwcj7stb8r.1
The dataset is not redistributed here. Download it and place the four class folders (Bacterialblight, Blast, Brownspot, Tungro) as described in the notebook.

## Models
1. Mini Xception CNN (from scratch, Keras tutorial)
2. EfficientNetB0 (from scratch)
3. EfficientNetB0, transfer learning (ImageNet)
4. EfficientNetB0, fine-tuning
5. ResNet50, transfer learning
6. MobileNetV2, transfer learning

## Reproducing
Open the notebook in Google Colab with a GPU runtime and run all cells. The split is 70/15/15 with `seed=42`. GPU operations are not fully deterministic, so retraining can give slightly different figures.

## Citation
See `CITATION.cff`.

## License
Code: MIT License. Dataset: see the license on Mendeley Data.
