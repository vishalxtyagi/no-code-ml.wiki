# Explanation - `main.py`

It is a Flask application that serves as a web interface for processing and analyzing data using machine learning models. It allows users to upload datasets, select target variables and machine learning models, and obtain predictions and evaluation metrics. Below is a section-by-section explanation of the code's functionality and execution.

## Importing Required Modules and Libraries

The code begins by importing necessary modules and libraries. The `os` and `shutil` modules are used for handling file operations and directory creation. The `Flask` class is imported from the Flask framework for building the web application. Other imports include functions and classes from the `nocode` module, which contains data processing and machine learning functionalities.

## Setting Up Flask Application

An instance of the Flask application is created, and a secret key is generated to secure the session. Two variables, `is_random` and `file_type`, are initialized. The `is_random` variable determines whether the data will be split randomly during training, and the `file_type` variable stores the type of the saved model file.

A directory structure is created to store model files and plot images. Existing directories are removed to ensure a clean environment, and new directories are created.

A global variable `nocode` is declared to store the instance of the `Nocode` class, which represents the uploaded dataset and provides data processing methods.

## Home Page ("/")

The "/" route handles both GET and POST requests. If a POST request is made, the uploaded dataset is processed, and the processed data is passed to the "process.html" template for further processing. If a GET request is made, the "index.html" template is rendered, allowing users to upload a dataset.

## Data Processing and Model Prediction ("/process")

The "/process" route handles a POST request, which is made when the user submits the form in the "process.html" template. The received data includes the index, columns to drop, target variable, and selected model name. 

First, the code checks if any columns need to be dropped from the dataset and performs the operation if necessary. Then, it cleans the data by handling missing values and performs pre-processing tasks.

Based on the selected model name, the code creates an instance of the corresponding machine learning model. If the model is an LSTM (Long Short-Term Memory) model, the code sets `is_random` to False and `file_type` to 'h5'. The data is split into training and testing sets using the selected target variable and the `is_random` flag.

The model is trained on the training set, and predictions are made on the testing set. The Mean Absolute Error (MAE), Mean Squared Error (MSE), and Root Mean Squared Error (RMSE) metrics are calculated using the predicted values and the actual values. Additionally, a plot of the actual vs. predicted values is generated and saved as an image.

The trained model and evaluation metrics are returned as JSON response.

## Retrieving Available Models ("/get-models")

The "/get-models" route returns a JSON response containing the names of available machine learning models. This endpoint is used by the front-end to populate the model selection dropdown.

## Flask App Execution

The code checks if the script is being executed directly (not imported as a module) and starts the Flask application in debug mode.

# Conclusion

The provided code is a Flask application that allows users to upload datasets, select target variables, and apply machine learning models for predictions. It demonstrates data processing steps, model training, and evaluation using various machine learning algorithms. Users can interact with the application through a web interface and obtain predictions and evaluation metrics.
