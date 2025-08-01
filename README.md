# Cat vs Dog Image Classifier (CNN with Keras)

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to perform binary classification between images of cats and dogs. The model is trained on labeled images and tested on unseen data to evaluate performance.

Dataset
The dataset is organized into three subsets:

Training set: 2,000 images (1,000 cats and 1,000 dogs)

Validation set: 1,000 images (500 cats and 500 dogs)

Test set: 50 images

All images are resized to 150x150 pixels and normalized to values between 0 and 1.

Model Architecture
The model is built using the Keras Sequential API. It includes:

Convolutional layer with 16 filters, kernel size 3x3, ReLU activation

Max pooling layer

Convolutional layer with 32 filters, kernel size 3x3, ReLU activation

Max pooling layer

Convolutional layer with 64 filters, kernel size 3x3, ReLU activation

Max pooling layer

Flatten layer

Dense layer with 512 units and ReLU activation

Dropout layer (20%)

Output dense layer with 1 unit and sigmoid activation for binary classification

The model is compiled using the Adam optimizer, binary crossentropy loss function, and accuracy as the evaluation metric.

Training
Input shape: 150 x 150 x 3

Batch size: 32

Loss function: Binary Crossentropy

Optimizer: Adam

Evaluation metric: Accuracy

Images are loaded and rescaled using ImageDataGenerator with only the rescale argument. Data is read using the flow_from_directory() method for all three subsets. The test generator uses shuffle=False to maintain the order of images.

Results
The model successfully learns to distinguish between cats and dogs, showing high training and validation accuracy. Test predictions are generated on 50 unseen images and can be used for final evaluation.

Directory Structure
The dataset is expected to follow this structure:

bash
Copy
Edit
cats_and_dogs/
├── train/
│   ├── cats/
│   └── dogs/
├── validation/
│   ├── cats/
│   └── dogs/
└── test/
    └── unknown/
        ├── image1.jpg
        ├── image2.jpg
Note: The test set must contain at least one subfolder (e.g., unknown) to be compatible with flow_from_directory.

Requirements
Python 3.7 or above

TensorFlow 2.x

NumPy

Pandas

Matplotlib (optional for visualization)

Install dependencies using pip:

nginx
Copy
Edit
pip install tensorflow pandas numpy matplotlib
License
This project is open-source and available under the MIT License
