
# Object Detection with TensorFlow [Classification + Localization]

This project demonstrates how to perform object detection on the MNIST dataset using TensorFlow and Keras. The model is trained to both classify digits and localize their bounding boxes in images.

## Features

- Uses TensorFlow and Keras for model building and training
- Performs both digit classification and bounding box regression
- Visualizes predictions and bounding boxes on sample images
- Includes utilities for data loading, preprocessing, and visualization

## Project Structure

- `main.ipynb`: Main Jupyter notebook containing all code for data loading, model definition, training, evaluation, and visualization.
- `requirements.txt`: List of required Python packages.

## Setup

1. **Clone the repository** and navigate to the project directory.
2. **Create a virtual environment** (optional but recommended):

   ```sh
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```
3. **Install dependencies**:

   ```sh
   pip install -r requirements.txt
   ```
4. **Start Jupyter Notebook**:

   ```sh
   jupyter notebook
   ```
5. **Open `main.ipynb`** and run the cells.

## Usage

- The notebook will:
  - Download and preprocess the MNIST dataset
  - Define a CNN model for classification and bounding box regression
  - Train the model using the training set
  - Evaluate and visualize the results on the validation set

## Key Functions

- `read_image_tfds`: Preprocesses MNIST images and generates bounding box labels.
- `feature_extractor`, `dense_layers`, `classifier`, `bounding_box_regression`: Define the model architecture.
- `intersection_over_union`: Calculates IoU between predicted and true bounding boxes.
- `display_digits_with_boxes`: Visualizes digits with predicted and true bounding boxes.

## Example Output

The notebook visualizes predictions with bounding boxes and displays metrics such as accuracy and loss during training.

## Requirements

See [requirements.txt](requirements.txt) for the full list. Key packages include:

- tensorflow
- tensorflow-datasets
- numpy
- matplotlib
- pillow

## License

This project is for educational purposes.
