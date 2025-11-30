# Random Forest Classification — Social Network Ads Dataset

This project demonstrates how a **Random Forest Classifier** can be used to predict whether a user will purchase a product based on their **Age** and **Estimated Salary**.  
The dataset used is **Social_Network_Ads.csv**, a popular dataset for binary classification tasks.

The notebook walks through the entire machine learning pipeline — from preprocessing and visualization to model training and evaluation.

## Project Highlights
- Loaded and explored the Social Network Ads dataset  
- Performed data preprocessing and feature scaling  
- Trained a Random Forest Classifier  
- Evaluated the model using classification metrics  
- Visualized decision boundaries and predictions  

## Algorithm Used: Random Forest Classifier
**Why Random Forest?**
- Handles non-linear data effectively  
- Reduces overfitting through ensemble learning  
- Produces stable and accurate predictions  
- Works well with smaller datasets  

## Dataset Description
**File:** Social_Network_Ads.csv

| Feature          | Description                       |
|------------------|-----------------------------------|
| User ID          | Unique identifier                 |
| Gender           | Male/Female                       |
| Age              | Age of user                       |
| EstimatedSalary  | Salary estimation                 |
| Purchased        | 0 = Not Purchased, 1 = Purchased  |

## Evaluation Metrics
The notebook includes:
- Accuracy Score  
- Confusion Matrix  
- Precision, Recall, F1-score  
- Decision Boundary Visualization  

## Project Structure
- random_forest_classification.ipynb  
- Social_Network_Ads.csv  
- README.md  

## How to Run
1. Install required libraries:  
   `pip install numpy pandas scikit-learn matplotlib seaborn`
2. Launch Jupyter Notebook:  
   `jupyter notebook`
3. Open:  
   `random_forest_classification.ipynb`

## Key Insights
- Age and Salary strongly influence purchase decisions  
- Random Forest gives robust classification performance  
- The model effectively predicts user behavior using numerical features  

## Author
**Henna Ashraf**  
B.Tech — Computer Engineering  
Machine Learning & Data Analytics Enthusiast  
