# Blood-Group-Prediction
# Blood Group Prediction Using Fingerprint Images

A Django web application that uses Gabor filter image processing and a Convolutional Neural Network (CNN) to predict a blood group label from an uploaded fingerprint image.

> This is an academic demonstration. A prediction from this project is not a medical test and must not be used for diagnosis or treatment.

## Features

- Upload a fingerprint image for prediction.
- Apply Gabor filtering and resize the image before prediction.
- Display the predicted label with the uploaded image.
- View the CNN’s saved training metrics and training history graph.

## Project Structure

```text
.
├── Blood/                  # Django project settings and URL configuration
├── BloodApp/               # Application views, templates, and static files
├── model/
│   ├── X.npy               # Prepared image data
│   ├── Y.npy               # Prepared labels
│   ├── cnn_weights.hdf5    # Saved CNN model weights
│   └── cnn_history.pckl    # Saved training history
├── manage.py
├── requirements.txt
└── run.bat                 # Windows setup and run commands
