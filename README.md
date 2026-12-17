# Human Activity Recognition Using CNN and RNN

## About the Project

This project is a beginner-level deep learning mini use case for recognizing human activities from smartphone sensor data.

The sensor data contains X, Y, and Z readings collected over different time steps. Three deep learning models are implemented and compared:

- CNN
- RNN
- CNN + RNN

The activities considered in this project are Walking, Running, Sitting, and Jumping.

## Dataset

A synthetic dataset is generated using NumPy.

- Total samples: 400
- Samples per activity: 100
- Time steps per sample: 30
- Features per time step: 3 (X, Y, Z)
- Number of activities: 4

The input data shape is:

`(400, 30, 3)`

### Activity Labels

| Activity | Label |
|---|---:|
| Walking | 0 |
| Running | 1 |
| Sitting | 2 |
| Jumping | 3 |

## Models Used

### 1. CNN

The CNN uses a Conv1D layer to identify local patterns in the sensor readings.

Main layers:

- Conv1D
- ReLU
- MaxPooling1D
- Flatten
- Dense
- Softmax

### 2. RNN

The RNN is used to learn sequential patterns from the sensor readings.

Main layers:

- SimpleRNN
- Dense
- Softmax

### 3. CNN + RNN

The combined model uses CNN for feature extraction and RNN for learning sequential information.

Main layers:

- Conv1D
- ReLU
- MaxPooling1D
- SimpleRNN
- Dense
- Softmax

## Project Workflow

1. Generate the synthetic sensor dataset.
2. Prepare the activity labels.
3. Split the data into training and testing sets.
4. Build and train the CNN model.
5. Build and train the RNN model.
6. Build and train the CNN + RNN model.
7. Compare model performance.
8. Test the models using new sensor readings.
9. Display the predicted activity.
10. Compare accuracy and loss results.

## Results

The notebook contains:

- Training results
- Accuracy graphs
- Loss graphs
- Prediction results
- CNN, RNN, and CNN + RNN comparison

## Technologies Used

- Python
- NumPy
- Matplotlib
- TensorFlow
- Keras
- Jupyter Notebook

## File

`CNN+RNN.ipynb` contains the complete implementation, model training, visualizations, predictions, comparison, and conceptual questions.

## Conclusion

This project demonstrates how CNN and RNN can be used separately and together for sequential sensor-data classification. CNN helps extract useful patterns from sensor readings, while RNN learns information from their sequence. The combined CNN + RNN model demonstrates how both approaches can work together for activity recognition.
