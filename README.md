# Fresh and Rotten Fruit & Vegetable Classification

This project uses deep learning to classify images of fruits and vegetables into fresh and rotten categories.

## Project Goal

The goal of this project was to build and compare different deep learning models for image classification and understand how their performance changes with different architectures.

I was also interested in the problem of food waste. Fruits and vegetables can sometimes be thrown away too early because it is difficult to quickly judge their condition, especially when many items need to be checked. A system that can recognize visual signs of freshness or spoilage from images could potentially help people, stores, or food suppliers inspect produce more quickly and consistently.

This project is an early exploration of that idea. It is not a complete real-world food inspection system, but it helped me understand how computer vision could be used as part of a larger solution for identifying spoiled produce and reducing unnecessary food waste.

## Models

I experimented with five models:

- DNN
- CNN3
- CNN5
- ResNet50
- MobileNetV2

## Dataset

The dataset contains images of fresh and rotten fruits and vegetables divided into 20 classes.

I reorganized and balanced the dataset and divided it into training, validation, and testing sets.

Dataset source: Kaggle (https://www.kaggle.com/)

The dataset used in this project is available here:
[Download the dataset from Google Drive](https://drive.google.com/drive/folders/1cTQRgLIovOXYMPNHmK1HzPgKeORzEVlW?usp=drive_link)

## Results

| Model | Test Accuracy |
|---|---:|
| MobileNetV2 | 95.70% |
| ResNet50 | 95.09% |
| CNN5 | 93.21% |
| CNN3 | 79.29% |
| DNN | 51.04% |

## Tools

I developed the project in Google Colab using Python, TensorFlow, Keras, NumPy, Pandas, Matplotlib, Seaborn, and scikit-learn.

## Project File

The full project code and results are available in:
`LOOR_HAMED_MIT_Project_with_explanations.ipynb`

## How to Run the Project

1. Open LOOR_HAMED_MIT_Project_with_explanations.ipynb in Google Colab.
2. Download the dataset using the Google Drive link above.
3. Extract the dataset and upload it to your own Google Drive.
4. Mount Google Drive in Google Colab.
5. Update the dataset and model paths to match your own Google Drive folders.
6. Run the notebook cells in order to prepare the dataset, train the models, and evaluate their performance.

I recommend using a GPU runtime for model training.

The notebook also includes saved outputs, allowing readers to review the results without retraining the models.
Some paths in the project point to my Google Drive, so they need to be changed if the code is run in a different environment.

## AI Assistance

I used ChatGPT as a learning and technical support tool to better understand deep learning concepts and troubleshoot errors.
## Sources

- Dataset: Kaggle — https://www.kaggle.com/
- TensorFlow — https://www.tensorflow.org/
- Keras — https://keras.io/
- scikit-learn — https://scikit-learn.org/
- Google Colab — https://colab.research.google.com/
