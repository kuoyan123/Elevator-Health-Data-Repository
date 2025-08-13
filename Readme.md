## Dataset Overview

This dataset contains operational and maintenance records of 100 elevators, designed to support research on elevator health assessment. It includes 22 characteristic variables covering basic equipment information, operating status parameters, and fault records, which were used to validate the Bayesian Fusion for Elevator Health Assessment (BayFuse-EHA) model proposed in the study *"A new method for Elevator Health Evaluation based on a Bayesian Framework"*.

## Data Source

The data was collected from an intelligent elevator operation and maintenance management platform, reflecting real-world operational conditions of elevators in various scenarios (residential buildings, shopping malls, etc.). It has been preprocessed to remove missing values and standardize formats, ensuring reliability for model training and validation.

## Variable Description

The dataset includes 22 variables (Var1 to Var22), with the following key indicators (corresponding to Table 2 in the manuscript):



| Variable Index | Feature Name             | Description                                                  |
| -------------- | ------------------------ | ------------------------------------------------------------ |
| Var1           | Service Life             | Elevator service life (years)                                |
| Var2           | Rated Load Capacity      | Maximum load capacity (kg, range: 400-2000kg)                |
| Var3           | Usage Frequency          | Number of daily operations (times/day, range: 10-500)        |
| Var4           | Rated Speed              | Rated running speed (m/s)                                    |
| Var5           | Manufacturing Standard   | Categorical variable for manufacturing standards (e.g., GB, EN, ISO) |
| Var6           | Number of Floors/Stops   | Total number of floors and stops                             |
| Var7           | Place of Use             | Discrete categories (residential buildings, shopping malls, hospitals, etc.) |
| Var8-Var10     | Environmental Parameters | Indicators for special environments (high temperature, high humidity, etc.) |
| Var11-Var15    | Maintenance Records      | Including maintenance unit credit, overdue maintenance status, etc. |
| Var16-Var21    | Operational Status       | Daily control, inspection records, hidden danger rectification status, etc. |
| Var22          | Number of Faults         | Total faults in the past year (label variable, range: 0-50 times) |

## Data Preprocessing

The dataset has undergone the following preprocessing steps:



1. **Missing Value Handling**: Samples with missing values were removed, retaining 100 valid samples.

2. **Feature Conversion**: Categorical variables (e.g., place of use) were converted to numerical formats for model compatibility.

3. **Standardization**: Continuous features (e.g., rated load capacity, usage frequency) were standardized using Z-score:$  z = \frac{x - \mu}{\sigma}  $

   where $  \mu  $ is the mean and $  \sigma  $ is the standard deviation of the feature.

## Usage Notes



1.  **Application Scenarios**: This dataset can be used for elevator health assessment, fault prediction, and maintenance strategy optimization research. It is particularly suitable for validating methods that integrate expert knowledge and data-driven models.

2.  **Key Labels**: The "Number of Faults" (Var22) is a core indicator reflecting elevator health, which has a significant negative correlation with the health score calculated by the BayFuse-EHA model (Spearman correlation coefficient $  \rho = -0.51  $).

3.  **Limitations**: The dataset mainly covers elevators in specific regions, and the sample size is relatively small (N=100). For research requiring broader generalization, it is recommended to combine with other elevator operation datasets.

## Citation

## 

This dataset is released under the [MIT License](https://opensource.org/licenses/MIT). Users are permitted to use, modify, and redistribute the data, provided that the original authors are credited.

## Contact Information

For questions or suggestions regarding the dataset, please contact:

Email: kangzhenkuo123@outlook.com

