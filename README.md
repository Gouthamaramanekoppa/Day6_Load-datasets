# Day6_Load-datasets
Loaded and preprocessed the MNIST dataset. Normalized data to improve model performance.

The focus was on loading and preparing the dataset for model training. The MNIST dataset was used, which contains grayscale images of handwritten digits along with their corresponding labels. Proper data preparation is essential because the performance of a neural network heavily depends on the quality and format of input data.

The dataset was loaded using TensorFlow’s built-in dataset utilities. It was divided into training data and testing data. The training dataset is used to teach the model, while the testing dataset is used to evaluate how well the model generalizes to unseen data.

Data preprocessing was performed by normalizing the pixel values. Since image pixel values range from 0 to 255, they were scaled to a range between 0 and 1 by dividing by 255. This normalization helps the model train faster and improves numerical stability.

The shape of the dataset was also examined to understand its dimensions and structure. This step ensured compatibility between input data and the neural network architecture.

By the end of Day 6, the dataset was successfully loaded, cleaned, normalized, and prepared for training. This step established the foundation for effective model learning in the next phase of the project.
