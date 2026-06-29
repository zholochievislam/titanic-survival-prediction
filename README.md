# Titanic Survival Prediction

Kaggle competition: predicting which passengers survived the Titanic disaster.

## Results
| Model | Validation Accuracy | CV Accuracy (5-fold) |
|---|---|---|
| Baseline (all features) | 82.1% | 79.3% |
| Without FamilySize | 80.4% | — |
| Only strong features | 79.9% | — |

**Best model:** Logistic Regression with all features.

## Project Structure
titanic-project/
    data/
        -> raw CSV files from Kaggle
    notebook/
        -> titanic.ipynb (main analysis)

    plots/
        -> all EDA and result visualizations
    outputs/
        -> submission file

## Steps
1. Data cleaning -> imputed missing Age, Fare, Embarked values
2. Feature engineering -> created Has_Cabin and FamilySize features
3. EDA -> analyzed survival rates by Sex, Pclass, Age, Fare, Embarked
4. Model Building -> Logistic Regression, compared 3 feature sets
5. Evaluation -> accuracy score, confusion matrix, 5-fold cross-validation

## Libraries
- pandas, numpy(data manipulation)
- matplotlib, seaborn(visualization) 
- scikit-learn(modeling and evaluation)

## Key Findings
- Sex was the strongest predictor (females survived at 74% vs males at 19%)
- Passenger class strongly correlated with survival
- Having a cabin record indicated higher survival (proxy for 1st class)