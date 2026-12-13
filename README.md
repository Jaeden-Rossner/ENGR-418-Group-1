# ENGR 418 Group 1 Course Project
Steel Property Prediction Based on Elemental Composition Using Machine Learning 
**Nicknamed:** *"Crags-List"*
## Background for Project

In the current day and age, development of novel steel alloys is an expensive and arduous process. Creating a machine learning model capable of predicting potential properties of a proposed steel alloy before its development could save significant time, resources, energy, and money when compared to typical experimental approaches.

As for the problem prediction, many of parameters are required to fully understand mechanical properties. For the scope of this project, two mechanical properties were selected to be optimized: the **Liquidus Temperature** and the **Ultimate Tensile Strength.** These parameters and the data associated from such were derived from a Kaggle dataset called [Alloy Chemical Composition - Physical Property Dataset](https://www.kaggle.com/datasets/sohamumbare/alloy-dataset). 

### Liquidus Temperature (LT)
The Liquidus Temperature (LT) of an alloy is the temperature at which the entire material, including all microconstituents, are molten. This is especially important as alloys typically feature temperatures ranges where both a liquid and solid phase are present in equilibrium. For complete melting, temperature exceeding liquidus is necessary.

In industry, the LT is an important parameter when considering casting and other forms of additive manufacturing, like 3D printing. Casting is a common manufacturing technique for both creating alloys from base elements and materials, and remelting such alloys to create complex geometries. 3D printing metals is a relatively new method of manufacturing, and often involved using direct metal laser sintering.

The LT is dependent solely on the chemical composition of the material, and not affected by processing parameters. The alloy composition determines the unique phases which form a material; those phases, how they interact, and their concentration determine the LT. Since the dataset used in this study contains the chemical composition of a material over 30 elements, the members of Group 1 are confident in the creation of an accurate machine learning model to predict the LT. 

### Ultimate Tensile Strength (UTS)
The Ultimate Tensile Strength (UTS) of a material is the tensile stress which inevitably causes the material to fracture and fail. Though it is a measure of failure and never used as a design constraint, the UTS is an important benchmark for comparing and understanding the tolerability of materials to loading. 

The UTS is dependant on many parameters: chemical composition and processing characteristics. The processing characteristics includes processes such as heat treatment, strain hardening, and so much more. Unfortunately, the dataset used in this study does not consider the processing characteristics for steel; it only considers the chemical composition. This is a massive oversight that will limit the accuracy of any machine learning model. However, the members of Group 1 are curious to see to what extent would a model be limited, and likely prove why processing parameters are required to predict UTS with any level of accuracy.

## Navigating this Repository
The root directory of this repository has four subdirectories, including **1-Datasets**, **2-Notebooks**, **3-Figures**, **4-Final_Models**. The four directories are summarized below:
- [<u>1-Datasets:</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/tree/main/1-Datasets) Includes two datasets for model training and validation.
- [<u>2-Notebooks:</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/tree/main/2-Notebooks) Includes all python code dedicated to training and validating models.
- [<u>3-Figures:</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/tree/main/3-Figures) Includes relevant figures produced from python code.
- [<u>4-Final_Models:</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/tree/main/4-Final_Models) Includes the final machine learning models to be evaluated.

### 1-Datasets
There are two datasets considered in the development of machine learning models including the primary Kaggle dataset used to train each machine learning model (denoted as Kaggle_Steels_Dataset.csv), and a supplementary dataset derived from in-house lab experiments used to validate the final models.

The Kaggle Dataset, [Alloy Chemical Composition - Physical Property Dataset,](https://www.kaggle.com/datasets/sohamumbare/alloy-dataset) includes 2610 unique steel samples, their standard names and identifiers, their Ultimate Tensile Strength in Mega Pascals, their Liquidus Temperature in Degrees Celsius, and their weight percent chemical compositions over the following 30 elements: Al, As, B, C, Ca, Ce, Co, Cr, Cu, Fe, La, Mg, Mn, Mo, N, Nb, Ni, O, P, Pb, S, Se, Si, Sn, Ta, Ti, V, W, Zn, and Zr.

The in-house lab dataset was created by Jaeden Rossner and Franklyn Nchekwube in Innovation Precinct One at UBC Okanagan. First, scrap steel samples were collected from UBCO's Machine Shop EME 0220, including one low-carbon alloy steel plate, and one stainless steel sheet. These samples were cut into six rectangles (three for each type of steel) and polished to 600 grit for analysis. 

The first experiment performed was Spark Optical Emission Spectroscopy (OES) using a Bruker Q4 Tasman Spark OES. For each steel, a sample was sparked four times to generate an average composition.

To explore the limitations of the dataset as described above, two of the three samples were heated to 850 degrees Celsius for 15 minutes. One samples was quenched in cold water, and the other was cooled in the furnace for a few hours. Following heat treatment, the hardness of the six samples was determined using a Vickers Hardness Tester. 

### 2-Notebooks

There are four Jupyter notebooks presented in this directory. These notebooks form the basis of experimental knowledge for this study, including data preprocessing and visualization to understand the Kaggle dataset to linear and non-linear model training and validation. Additional details about each notebook can be found within each. The contents of each is summarized as follows:

- [<u>data_preprocessing_and_visualization.ipynb:</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/blob/main/2-Notebooks/data_preprocessing_and_visualization.ipynb) Visualizes correlation between features and targets, and identifies information about the dataset.
- [<u>final_tests.ipynb:</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/blob/main/2-Notebooks/final_tests.ipynb) Final testing, evaluation, and scoring of the machine learning models and a discussion using the lab-collected data. Some models were not included due to similar or insignificant performance.
- [<u>linear_regression_and_related.ipynb:</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/blob/main/2-Notebooks/linear_regression_and_related.ipynb) Implementation and evaluation of linear regression models with feature selection and feature engineering.
- [<u>nonlinear_regression_and_related.ipynb:</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/blob/main/2-Notebooks/nonlinear_regression_and_related.ipynb) Implementation and evaluation of linear regression with non-linear feature engineering, multilayer perceptron, and random forest with additional feature selection and engineering applied.

### 3-Figures
Several figures generated from the code are presented here. The following figure names are discussed below:
- _Correlation Matrix Heatmap.png:_ Pearson correlation of each feature and target with one another.
- _PCA\_xxx.png:_ Validation mean squared error of a linear regression model over various PCA directions.
- _Poly\_PCA\_xxx.png:_ Validation mean squared error of a linear regression model over various PCA directions and polynomial feature engineering degrees.
- _RFR\_Importance\_xxx.png:_ Bar chart of feature importances to the random forest regression model.
- _SFS\_RFR\_xxx.png:_ Validation mean squared error of a random forest regression model over various amounts of selected features.

### 4-Final_Models
To evaluate the performance of the various models designed and trained in this study, select models that demonstrated potential in their category were saved and re-evaluated in [<u>final_tests.ipynb</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/blob/main/2-Notebooks/final_tests.ipynb) against the other selected models. Additionally, the Ultimate Tensile Strength models were evaluated against lab-collected data to demonstrate the real-world potential of the model.  

## Project Methodology
Literature suggests the optimal model used to predict mechanical properties of alloys is *Random Forest Regression (RFR).* As this project aligns with the content covered in ENGR 418, which covers RFR later in the semester, Group 1 approached this regression problem by attempting to create and apply each kind of regression model, feature selection, and feature engineering approach learned in lecture to predict both LT and UTS. This includes the following implementations of models:
- **Type 1:** Simple Linear Regression (Trained on all 30 elements)
- **Type 2:** Simple Linear Regression (Trained on the top 8 correlated elements)
- **Type 3:** Linear Regression with Sequential Feature Selection and brute-force iteration for hyperparameter optimization
- **Type 4:** Linear Regression with Primary Component Analysis (PCA), Cross-Validation, and brute-force iteration for hyperparameter optimization
- **Type 5:** Linear Regression with PCA, Polynomial Feature Engineering, Cross-Validation, and brute-force iteration for hyperparameter optimization
- **Type 6:** Multilayer Perceptron with Cross-Validation and brute-force iteration for hyperparameter optimization
- **Type 7:** Multilayer Perceptron with PCA, Cross-Validation, and brute-force iteration for hyperparameter optimization
- **Type 8:** Random Forest Regression with Standard Scaling, Randomized Search and Cross-Validation
- **Type 9:** Random Forest Regression with PCA, Randomized Search, and Cross-Validation
- **Type 10:** Random Forest Regression with Sequential Feature Selection and Cross-Validation

All of these models were trained on **80%** of the data, and validated on the remaining **20%.** In the cases where Cross-Validation was implemented, K-Fold Cross Validation was implemented using 5 folds on **80%** of the data for training and validation. The remaining **20%** was used to test the model after cross validating.

Please note that the use of a Standard Scaler was ignored for all models EXCEPT Type 8 due to a range of poor performances, including identical performance to explosive instability. Model Type 8 exhibited a noticeable performance increase after introducing standard scaling.

The specific model planning and tuning is discussed within the specific notebooks corresponding to the model types. Models typed 1 through 4 are included in [<u>linear_regression_and_related.ipynb</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/blob/main/2-Notebooks/linear_regression_and_related.ipynb) and models typed 5 through 10 are included in [<u>nonlinear_regression_and_related.ipynb</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/blob/main/2-Notebooks/nonlinear_regression_and_related.ipynb).

## Results and Key Findings

After iterating and training over a minimum of 1500 different combinations of hyperparameters across the ten different types of models as described above, the performance of the best models are compiled and assessed in the [<u>final_tests.ipynb</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/blob/main/2-Notebooks/final_tests.ipynb) notebook. 

Reviewing the results, the highest performing predictor was Model Type 8: a Random Forest Regression model with a Standard Scaler trained and optimized with a Random Search with Cross-Validation. The hyperparameters for this model used 145 estimators, a minimum samples per split of 2, and a minimum samples per lead of 1. 

These combination of the model and optimal hyperparameters yielded a validation MSE on unseen data of 13880 for the UTS predictor and 29.79 for the LT predictor. Considering a more _real-world_ metric, the Mean Absolute Error (MAE) and R2 Score for both predictors are as follows: 
- The Model Type 8 Ultimate Tensile Strength predictor has a MAE of 62.05MPa with a R2 Score of 0.72, indicating that the average prediction error of the model is around 62.05MPa with 72% of the variance explained by the model. 
- The Model Type 8 Liquidus Temperature predictor has a MAE of 2.04°C and R2 Score of 0.99 indicates an average prediction error around 2.04°C with 99% of the variance explained by the model.

Though the prediction error of the Model Type 8 UTS predictor is still rather high, its real-world performance metric is competitive with those reported in literature. Additionally, the Model Type 8 LT predictor yields results accurate enough to be utilized in real-world applications. 

These results prove that it is possible to predict the UTS and LT using a model trained explicitly on elemental composition—the initial goal for this study.  Furthermore, the extent to which processing characteristics can be overlooked is dependent on the target. For the LT, processing characteristics can be completely ignored with extremely accurate results. As for UTS, the high MSE may be attributed to the fact that the model is missing additional context about the sample that it needs to further reduce the prediction error, indicating that though processing characteristics can be ignored, there will always be an amount of error that could be fixed if it was not ignored.

When considering the performance of the UTS prediction model compared to those reported in literature, there is a considerable caveat to such performance even though it appears to perform better: the dataset and model do not account for processing characteristics. The result is a model that can accurately predict within its dataset, but generalizing to new steel samples would be completely dependent on whether the samples had post processing characteristics identical to the samples used to train and validate the models. The lab-tested results denoted in the [<u>final_tests.ipynb</u>](https://github.com/Jaeden-Rossner/ENGR-418-Group-1/blob/main/2-Notebooks/final_tests.ipynb) notebook highlight this limitation well.   

Future work aims to further improve the UTS ML prediction models by introducing a dataset which considers some important processing characteristics, such as heat treatment parameters and strain-hardening methods. Capturing this additional context could produce ML models capable of generalizing better to samples from different processing backgrounds, allowing for potential use in industry. As for the LT ML prediction models, their low MSE and high R2 Score indicate future work may not be necessary as they can accurately predict the LT. 

# AI Usage Declaration
The entire Repo, including the README, every written piece of code, every implemented algorithm, and the thoughtful design of each model, was <font color = "#ffc0cb">**handmade with love by humans. <3**</font>