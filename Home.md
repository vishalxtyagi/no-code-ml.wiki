# NoCode ML Project Wiki

## Introduction

The NoCode ML project is a web-based application that allows users to perform machine learning tasks without writing any code. It provides a user-friendly interface for uploading datasets, preprocessing data, training machine learning models, and evaluating their performance. This wiki serves as a comprehensive guide to understanding and using the NoCode ML project.

## Table of Contents

1. [Getting Started](#getting-started)
    - [Upload a Dataset](#upload-a-dataset)
    - [Preprocessing Data](#preprocessing-data)
2. [Model Training](#model-training)
    - [Selecting Columns](#selecting-columns)
    - [Choosing a Target Column](#choosing-a-target-column)
    - [Selecting a Machine Learning Model](#selecting-a-machine-learning-model)
3. [Model Evaluation](#model-evaluation)
    - [Mean Absolute Error (MAE)](#mean-absolute-error-mae)
    - [Mean Squared Error (MSE)](#mean-squared-error-mse)
    - [Root Mean Squared Error (RMSE)](#root-mean-squared-error-rmse)
4. [Project Management](#project-management)
    - [Using Tabler Dashboard](#using-tabler-dashboard)
5. [Challenges and Considerations](#challenges-and-considerations)
6. [Conclusion](#conclusion)

## Getting Started

### Upload a Dataset

To get started with the NoCode ML project, you need to upload a dataset. Navigate to the application and click on the "Upload file" option. This will open a page where you can drag and drop your dataset file or use the file uploader to select a file from your computer. The supported file formats are CSV, Excel, and Excelx.

### Preprocessing Data

Once the dataset is uploaded, you will be presented with options to preprocess the data. This step is important for preparing the dataset for machine learning tasks. The preprocessing options include selecting columns, specifying a target column for prediction, and selecting a machine learning model. These options help configure the ML pipeline for your dataset.

## Model Training

### Selecting Columns

The "Select Columns" option allows you to choose the columns from your dataset that will be used as input features for the machine learning model. By default, all columns are selected. You can uncheck columns that are not relevant to your analysis or prediction task. This helps in reducing noise and improving the efficiency of the model.

The corresponding code for the column selection feature can be found in the `index.html` file within the `<div id="df-column">` section. It dynamically generates checkboxes for each column in the dataset, allowing the user to select or deselect columns.

### Choosing a Target Column

The "Choose Target Column" option is used to specify the column from your dataset that represents the target variable you want to predict. This column should contain the values you want the machine learning model to learn and make predictions on. It is essential for supervised learning tasks. Selecting an appropriate target column is crucial for accurate predictions.

The code for the target column selection feature can also be found in the `index.html` file within the `<select id="select-col">` element. It populates the dropdown list with the available column names, allowing the user to choose the target column.

### Selecting a Machine Learning Model

The "Select Machine Learning Model" option enables you to choose a specific machine learning algorithm for training the model. The available options will be listed, and you can select the one that best suits your task. Each model has its own strengths and weaknesses, so it's important to understand the characteristics of different models and choose the one that aligns with your problem statement.

The code for the model selection feature can be found in the `index.html` file within the `<select id="select-model">` element. It populates the dropdown list with the available machine learning model options, allowing the user to choose the model.

## Model Evaluation

After training the machine learning model, the application will evaluate its performance using various metrics. The following evaluation metrics are provided:

### Mean Absolute Error (MAE)

MAE measures the average absolute difference between the predicted values and the actual values. It provides an understanding of how far off the predictions are from the true values. A lower MAE indicates better model performance.

The code for calculating and displaying the MAE can be found in the `process.html` file within the `<div id="result">` section. The MAE value is retrieved from the model evaluation results and displayed using the `<span id="mae">` element.

### Mean Squared Error (MSE)

MSE calculates the average of the squared differences between the predicted values and the actual values. It amplifies the impact of large errors and is commonly used in regression tasks. A lower MSE indicates better model performance.

The code for calculating and displaying the MSE can be found in the `process.html` file within the `<div id="result">` section. The MSE value is retrieved from the model evaluation results and displayed using the `<span id="mse">` element.

### Root Mean Squared Error (RMSE)

RMSE is the square root of the MSE and provides a more interpretable measure of the model's performance. It represents the standard deviation of the prediction errors and is often used to assess the accuracy of regression models. A lower RMSE indicates better model performance.

The code for calculating and displaying the RMSE can be found in the `process.html` file within the `<div id="result">` section. The RMSE value is retrieved from the model evaluation results and displayed using the `<span id="rmse">` element.

## Project Management

The NoCode ML project utilizes the Tabler Dashboard framework to provide a user-friendly interface for managing the project. The dashboard offers various features such as organizing files, tracking progress, and monitoring performance.

### Using Tabler Dashboard

The Tabler Dashboard provides a comprehensive overview of the project's status and progress. It includes features like creating milestones, labeling tasks, and managing collaborators. It also allows for easy navigation between different sections of the project.

The code for integrating the Tabler Dashboard into the project can be found in the `dashboard.html` file. It includes the necessary CSS and JavaScript files from the Tabler Dashboard framework to render the dashboard interface.

## Challenges and Considerations

While the NoCode ML project simplifies the process of performing machine learning tasks, there are some challenges and considerations to keep in mind:

- **Limited Model Options**: The available machine learning models in the application may not cover the entire spectrum of algorithms. Users might face limitations in terms of choosing a specific model that is not available in the pre-defined options.

- **Feature Engineering**: The project currently focuses on training models on raw datasets without extensive feature engineering. Users may need to preprocess and transform their data externally before uploading it to the application.

- **Performance Trade-offs**: The application aims to strike a balance between simplicity and flexibility. While it provides an easy-to-use interface, more advanced users might require additional customization options and fine-tuning capabilities.

- **Scalability**: The scalability of the application depends on various factors such as dataset size, computational resources, and model complexity. Large datasets or complex models may require additional resources or optimization techniques to ensure efficient processing.

## Conclusion

The NoCode ML project empowers usersto perform machine learning tasks without writing code, making it accessible to a wider audience. By leveraging the user-friendly interface and the power of machine learning algorithms, users can analyze datasets, train models, and evaluate their performance effortlessly. This wiki serves as a guide to help users navigate and utilize the features of the NoCode ML project effectively while considering the associated challenges and considerations.

