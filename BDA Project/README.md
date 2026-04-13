About dataset: A brain tumor is an abnormal growth of cells within the brain. Due to the rigid structure of the skull, any abnormal growth can increase intracranial pressure and potentially lead to severe neurological damage. Early detection and accurate classification of brain tumors are critical for selecting appropriate treatment strategies and improving patient outcomes.

This dataset is designed to support research in medical image analysis and deep learning–based brain tumor classification using MRI scans.

Dataset Description
The dataset contains 7,200 human brain MRI images categorized into four classes:

Glioma
Meningioma
Pituitary tumor
No tumor
The dataset is structured into training and testing sets with balanced class distributions.

Dataset Structure
Training/
    glioma/        (1400 images)
    meningioma/    (1400 images)
    pituitary/     (1400 images)
    notumor/       (1400 images)

Testing/
    glioma/        (400 images)
    meningioma/    (400 images)
    pituitary/     (400 images)
    notumor/       (400 images)
Data Sources
This dataset is a curated combination of the following publicly available datasets:

figshare brain MRI dataset
SARTAJ dataset
Br35H dataset
Images in the no tumor class were sourced from the Br35H dataset.

During dataset preparation, inconsistencies were observed in the glioma class of the SARTAJ dataset. To improve label reliability, those images were removed and replaced with verified glioma images from the figshare dataset.

Version 2 Updates
Removed duplicate images
Balanced classes (1400 training / 400 testing per class)
Eliminated overlap between training and testing sets to prevent data leakage
Note
Image sizes vary across the dataset.
Preprocessing steps such as resizing, normalization, and margin removal (sample code) are recommended before training models.
Proper preprocessing can significantly improve model performance.

1. Analyze and Describe the dataset (Using .info, .desc, .head(), .... functions of pandas library)
2. Process and Clean the dataset
3. Build a classification model (CNN prefereable) (Clearly show loss function, learning parameter, etc.)
4. Train-Test split 80-20
5. Evaluate performance using (Confusion Matrix, Accuracy, Precision, Recall, f1-score)
6. Test different learning rates through model performance metric
7. plot roc curve.


1. Dataset Analysis and Description
Since this is an image dataset, typical pandas functions like `.info()` or `.head()` are not directly applicable to the image files themselves. Instead, we will explore the directory structure, count the number of images in each category, and display some sample image paths to understand the dataset's organization and content.

2. Process and Clean the Dataset
For image datasets, processing and cleaning involve standardizing image dimensions and normalizing pixel values. We will use TensorFlow's image_dataset_from_directory to efficiently load and preprocess the images directly from their directories. This utility will automatically handle resizing the images to a consistent size and scaling pixel values.

3. Build a Classification Model (CNN)
We will now build a Convolutional Neural Network (CNN) for image classification. The model will consist of several convolutional layers with ReLU activation, followed by max-pooling layers for downsampling. Flatten layers will convert the 2D feature maps into 1D feature vectors, which will then be fed into dense layers for classification with a softmax activation function for multi-class output.

4. Train the Model
Now, we will train the CNN model using the preprocessed training and testing datasets. The model will be trained for a specified number of epochs, and its performance will be evaluated on the test set after each epoch.

5. Evaluate Performance
Now, we will evaluate the trained model's performance using several key metrics: Accuracy, Precision, Recall, F1-score, and a Confusion Matrix. We will also plot the Receiver Operating Characteristic (ROC) curve.


