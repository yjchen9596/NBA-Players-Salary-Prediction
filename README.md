# NBA Player Salary Prediction 🏀

A regression analysis project to determine the most influential factors in predicting an NBA player's salary. This project was completed for the STAT-615 Regression course at American University in the Spring 2022 semester.

## Table of Contents
- [Problem Statement](#problem-statement)
- [Data](#data)
- [Methodology](#methodology)
- [Results](#results)
- [How to Run the Analysis](#how-to-run-the-analysis)
- [File Structure](#file-structure)
- [Authors](#authors)
- [License](#license)

## Problem Statement
NBA players are among the highest-paid athletes in the world. While it's often assumed that their salaries are directly tied to their on-court performance, this project aims to quantify that relationship. The primary goals are:
1.  Discover which performance metrics (e.g., points, rebounds, assists) are most critical in determining a player's salary.
2.  Build a multiple regression model to predict a player's salary based on their season statistics.
3.  Examine the difference between the model's predicted salaries and the actual salaries.

The analysis uses player performance data from the 2016-2017 season to build the model and then tests its predictive accuracy on data from the 2017-2018 season.

## Data
The datasets were collected from [Basketball-Reference.com](https://www.basketball-reference.com/). The project combines three main datasets:
- NBA player salaries from 1985-2018.
- Player performance statistics for the 2016-2017 season.
- Player performance statistics for the 2017-2018 season.

The key data files used in the analysis are:
- `data/NBA.csv`: The cleaned and merged dataset for the 2016-2017 season, used for training the model.
- `data/player17_18.csv`: The dataset for the 2017-2018 season, used for evaluating the model's predictive performance.

## Methodology
The analysis was conducted in R and follows a standard data science workflow:

1.  **Data Cleaning & Feature Selection**: The initial dataset contained 34 variables. This was reduced by removing redundant or irrelevant variables. Players who were traded mid-season were also handled appropriately.
2.  **Exploratory Data Analysis**: The relationships between variables were explored. The target variable, salary, was found to be right-skewed and was log-transformed to better fit the assumptions of linear regression.
3.  **Model Building**: Several multiple linear regression models were constructed.
    - An initial model included all promising continuous variables.
    - `All Subsets Regression` was used to identify the optimal combination of predictor variables based on metrics like Adjusted R², Mallow's Cp, and AIC.
    - Categorical variables, such as player position (`pos`) and whether a player was traded (`trans_team`), were converted into dummy variables and included in the model.
4.  **Handling Heteroskedasticity**: Diagnostic plots revealed that the assumption of constant variance (homoskedasticity) was violated. To address this, **Weighted Least Squares (WLS)** was used to build the final model, which gives more weight to observations with smaller variance.
5.  **Model Evaluation**: The final WLS model was evaluated on its ability to predict salaries for the 2017-2018 season. The Mean Absolute Deviation (MAD) and Mean Squared Error (MSE) between predicted and actual salaries were calculated to measure forecast accuracy.

## Results
The final model, which uses Weighted Least Squares (WLS), achieved an **Adjusted R² of 0.437**. This means that approximately 44% of the variability observed in the log of player salaries can be explained by the predictor variables in the model.

The key findings indicate that a combination of performance statistics and categorical variables (like position) are significant predictors of a player's salary. The model's forecasts on the 2017-2018 data were reasonably accurate, with low MAD and MSE values, suggesting the model works well.

## How to Run the Analysis

### Prerequisites
- R
- RStudio (Recommended)

### Dependencies
You will need to install the following R packages. You can do this by running the following command in your R console:
```R
install.packages(c("tidyverse", "broom", "GGally", "lbutils", "olsrr", "fastDummies", "lattice", "ggfortify", "car", "lmtest"))
```

### Steps to Reproduce
1.  Clone or download this repository.
2.  Open the `archieve/V4_Clean_Model_Building.Rmd` file in RStudio.
3.  Ensure the working directory is set to the project's root folder so the script can find the data files (e.g., `data/NBA.csv`).
4.  Run the code chunks sequentially within the R Markdown file to see the full analysis, from data loading to final model evaluation.

## File Structure
```
.
├── data/                  # Contains the raw and cleaned datasets
│   ├── NBA.csv            # Training data (2016-17)
│   └── player17_18.csv    # Test data (2017-18)
├── archieve/              # Contains analysis scripts and outputs
│   └── V4_Clean_Model_Building.Rmd  # Main R Markdown file with the analysis
├── Presentation/          # Project presentation slides
├── Proposal/              # Project proposal documents
└── README.md              # This file
```

## Authors
- **Yuka Chen** ([GitHub](https://github.com/yjchen9596))
- **Adela Yang** ([GitHub](https://github.com/adelayang1997))
- **Jacque Lo** ([GitHub](https://github.com/chunyulo0214))

## License
This project is licensed under the terms of the [LICENSE](LICENSE) file.
