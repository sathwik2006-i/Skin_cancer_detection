# Skin Cancer Detection 

A binary image-classification project that predicts whether a dermoscopic skin-lesion image belongs to the **Benign** or **Malignant** class.

This repository is organized from the Google Colab training code supplied for the project. It includes the notebook and setup instructions; **the image dataset is not included**.

> **Important:** This is an academic deep-learning project, not a medical diagnostic device. Its predictions must not be used as a substitute for assessment by a qualified medical professional.

## Model and training configuration

The notebook implements the supplied custom CNN using:

- Input image size: `128 × 128 × 3`
- Classes: `Benign` and `Malignant`
- Data split: 80% training and 20% validation
- Preprocessing: pixel rescaling by `1/255`
- Augmentation: rotation (`10°`), zoom (`0.1`), and horizontal flipping
- Batch size: `16`
- Optimizer: Adam, learning rate `2e-4`
- Loss: categorical cross-entropy
- Training: `50` epochs
- Evaluation: accuracy, classification report, and confusion matrix

The architecture follows the code provided for this repository: convolution and max-pooling layers, two transposed-convolution layers, flattening, a dense layer, dropout, and a two-class softmax output.

## Dataset

The project report describes the data as a Kaggle **Skin Data** collection derived from the ISIC 2018 skin-lesion data. It reports approximately 3,533 images: 1,760 benign and 1,773 malignant. The exact Kaggle listing URL was not included in the supplied project materials, so this repository does not claim a verified link to that particular archive.

- [ISIC Challenge data portal](https://challenge.isic-archive.com/data/) — official ISIC data resource.
- [Kaggle datasets](https://www.kaggle.com/datasets) — search for the specific *Skin Data* benign/malignant collection used in your experiment.

Download the dataset separately and prepare a ZIP file with this structure:

```text
Skin_Data/
├── Benign/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
└── Malignant/
    ├── image1.jpg
    ├── image2.jpg
    └── ...
```

The notebook asks you to upload the ZIP file in Google Colab. Make sure the ZIP contains the `Skin_Data` folder at its top level.

## Run in Google Colab

1. Open `notebooks/skin_cancer_detection.ipynb` in GitHub.
2. Select **Open in Colab** (or upload the notebook to [Google Colab](https://colab.research.google.com/)).
3. In Colab, select **Runtime → Change runtime type → T4 GPU** when GPU access is available. CPU execution is also possible but may be slower.
4. Run the notebook cells from top to bottom.
5. When prompted, upload the dataset ZIP containing `Skin_Data/Benign` and `Skin_Data/Malignant`.
6. Review the training curves, validation accuracy, classification report, and confusion matrix produced by the notebook.

## Install dependencies locally

The notebook is designed for Google Colab because it uses `google.colab.files.upload`. The dependencies are listed in `requirements.txt`. To run the workflow outside Colab, replace the upload cell with a local ZIP path and ensure the extracted `Skin_Data` directory is available.

```bash
python -m pip install -r requirements.txt
```

## Repository structure

```text
skin-cancer-detection/
│
├── notebooks/
│   └── skin_cancer_detection.ipynb
│
├── results/
│   ├── report_figures/
│   ├── reported_metrics.csv
│   └── README.md
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Notes about reported results

The notebook calculates metrics from the dataset and model run at execution time. Do not copy a validation-accuracy figure from an earlier run into this README unless you can verify it from the corresponding saved training output. Results can vary with the dataset archive, class balance, random initialization, and runtime environment.

## License and dataset terms

The source code in this repository is provided for educational use. Check the dataset provider's license and usage terms before redistributing any images. Do not commit the dataset ZIP or extracted images to this GitHub repository.
