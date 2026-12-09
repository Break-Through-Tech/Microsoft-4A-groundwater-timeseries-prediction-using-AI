
# AI-Powered Groundwater Forecasting | Microsoft 4A

**Industry Partner:** Microsoft  
**Program:** Break Through Tech AI Studio | Fall 2026  
**Challenge:** Seven-Day Groundwater Level Forecasting

**Best recorded result:** 0.6342 m test RMSE, a 26.77% reduction relative to persistence in a selected single-well experiment.

[Latest Notebook (V2)](notebooks/Microsoft_4A_V2.ipynb) · [Results](#results-and-key-findings) · [Setup](#setup-and-installation)

---

## Team Members

| Name | GitHub Handle | Project Contributions |
|---|---|---|
| Ashton Shen | [@xxashtonshen](https://github.com/xxashtonshen) | Environmental feature selection, correlation analysis, feature integration, and visualization. |
| Sahara Smith | [@saharadoesdev](https://github.com/saharadoesdev) | Exploratory data analysis, autocorrelation and lag analysis, temporal dependency analysis, and feature selection. |
| Aanya Bharti | [@aanyabharti101](https://github.com/aanyabharti101) | Regional and temporal EDA, 30- and 90-day rolling statistics, LSTM and XGBoost implementation, persistence baseline, change-based forecasting, multi-well evaluation, results visualization, and project documentation. |
| Hafsa Akhter | [@hafsaakhter-creator](https://github.com/hafsaakhter-creator) | Additional LSTM model development, training, hyperparameter tuning, and model performance optimization. |

## Project Highlights

- Developed and compared persistence, LSTM, and XGBoost approaches to forecast daily groundwater elevations seven days ahead.
- Achieved a test RMSE of **0.6342 m** and MAE of **0.2730 m** with a feature-enhanced, change-based LSTM, corresponding to a **26.77% reduction in RMSE** relative to persistence in the selected single-well experiment.
- Reduced XGBoost test RMSE from **2.4070 m to 0.7938 m** by reformulating the prediction target as groundwater-level changes.
- Analyzed data from 53 Slovenian wells and selected environmental and trailing rolling features using training-period correlations and redundancy filtering.
- Investigated forecasting robustness across three wells, 14-, 30-, and 90-day historical windows, and selected months in 2023.

---

## Table of Contents

- [Setup and Installation](#setup-and-installation)
- [Project Overview](#project-overview)
- [Data Exploration](#data-exploration)
- [Model Development](#model-development)
- [Code Highlights](#code-highlights)
- [Results and Key Findings](#results-and-key-findings)
- [Discussion and Reflection](#discussion-and-reflection)
- [Next Steps](#next-steps)
- [License and Data Usage](#license-and-data-usage)
- [References](#references)
- [Acknowledgements](#acknowledgements)

---

## Setup and Installation

### Repository Structure

```text
Microsoft-4A-groundwater-timeseries-prediction-using-AI/
├── data/
│   ├── .gitkeep
│   ├── nld_regional_105_wells_2012_2022.csv
│   ├── svn_regional_53_wells_daily_2019_2023.csv
│   └── preprocessed_daily_dataset.csv
├── notebooks/
│   ├── Microsoft_4A_V1.ipynb
│   └── Microsoft_4A_V2.ipynb
├── .gitignore
├── Challenge-Project-Overview.md
├── Getting-Started-for-Fellows.md
├── requirements.txt
└── README.md
```

### Project Notebooks

| Notebook | Description |
|---|---|
| [Microsoft_4A_V1.ipynb](notebooks/Microsoft_4A_V1.ipynb) | Earlier project version documenting the development process and initial forecasting experiments. |
| [Microsoft_4A_V2.ipynb](notebooks/Microsoft_4A_V2.ipynb) | Latest working notebook containing preprocessing, temporal analysis, model training, multi-well evaluation, feature selection, and post-feature-integration results. |

**Start with V2** for the most recent implementation and results. Both notebooks are retained to document the project's progression.

### Option 1: Google Colab (Recommended)

The latest notebook was developed using Google Colab and contains Colab-specific dataset paths.

1. Open [Google Colab](https://colab.research.google.com/) and sign in.
2. Select **File → Open notebook → GitHub** and enter the [project repository URL](https://github.com/Break-Through-Tech/Microsoft-4A-groundwater-timeseries-prediction-using-AI).
3. Select `notebooks/Microsoft_4A_V2.ipynb`. Alternatively, download the notebook from GitHub and upload it directly to Colab.
4. Connect to a Python runtime.
5. Execute the notebook's repository-cloning cell. The expected repository directory is:

   ```text
   /content/Microsoft-4A-groundwater-timeseries-prediction-using-AI/
   ```

   If repository access is restricted or cloning fails, download an authorized copy of the repository and upload/extract it into `/content/`, preserving the repository directory name. If the repository already exists in the runtime, skip the cloning cell.

6. Before executing the import cell, install any missing dependencies in a new code cell:

   ```python
   %pip install -r /content/Microsoft-4A-groundwater-timeseries-prediction-using-AI/requirements.txt statsmodels
   ```

7. Execute the notebook cells sequentially, skipping the cloning cell if it has already been completed.
8. Review the generated plots, evaluation tables, and forecasting results. Model training time depends on the selected runtime and hardware.

### Option 2: Local Jupyter Notebook

#### Step 1: Install Prerequisites

Ensure Git and a Python version compatible with TensorFlow are installed. Python 3.11 is a reasonable starting point.

#### Step 2: Clone the Repository

```bash
git clone https://github.com/Break-Through-Tech/Microsoft-4A-groundwater-timeseries-prediction-using-AI.git
cd Microsoft-4A-groundwater-timeseries-prediction-using-AI
```

#### Step 3: Create a Virtual Environment

For macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

For Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

#### Step 4: Install Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt statsmodels notebook
```

The `statsmodels` package supplements the existing requirements file because the notebook uses autocorrelation and partial autocorrelation plotting functions.

#### Step 5: Launch Jupyter Notebook

```bash
python -m notebook
```

Open:

```text
notebooks/Microsoft_4A_V2.ipynb
```

Select the Python environment created above.

Before running the notebook:

- Skip the Colab-specific `!git clone` cell.
- Replace every hard-coded `/content/Microsoft-4A-groundwater-timeseries-prediction-using-AI` path with the absolute path to your local repository, including paths in the multi-well evaluation section.
- Update the initial `monthly_filename` and `daily_filename` definitions to reference the corresponding files in `data/`.
- Execute the cells sequentially to reproduce the exploratory analysis and forecasting experiments.

Library versions are not pinned, so retraining results may vary across environments. Saved notebook outputs provide a reference for the reported experiments.

Additional onboarding information is available in [Getting-Started-for-Fellows.md](Getting-Started-for-Fellows.md).

### Tools and Libraries

| Tool / Library | Purpose |
|---|---|
| Python | Primary programming language |
| NumPy and Pandas | Numerical processing, data cleaning, time-series analysis, and feature engineering |
| Matplotlib and Seaborn | Exploratory analysis and model evaluation visualizations |
| Statsmodels | Autocorrelation and partial autocorrelation analysis |
| Scikit-learn | Data scaling, multi-output regression, and evaluation metrics |
| XGBoost | Gradient-boosted regression |
| TensorFlow / Keras | LSTM neural network development and training |
| Google Colab | Notebook development and execution |
| GitHub | Collaborative development, version control, and documentation |

---

## Project Overview

Groundwater is an essential natural resource supporting drinking water supplies, agriculture, industry, and ecosystems. Predicting groundwater-level fluctuations is challenging because measurements vary across time, geographic locations, and environmental conditions.

Through Microsoft's Break Through Tech AI Studio challenge, our team investigated whether machine learning could improve seven-day groundwater elevation forecasts relative to a simple persistence baseline.

Using regional subsets of the GROW groundwater dataset, we developed and evaluated Long Short-Term Memory (LSTM) neural networks and XGBoost regression models. The project progressed from groundwater-history-only models to change-based forecasting, environmental feature integration, and evaluation across multiple wells and temporal configurations.

### Project Objective

The primary objective is to develop and evaluate machine learning approaches capable of predicting groundwater elevations for the next seven days using historical groundwater measurements and available environmental information.

| Component | Description |
|---|---|
| Input | Historical groundwater measurements, initially using a 30-day window, with selected environmental and rolling features in later experiments |
| Output | Seven daily groundwater elevation predictions, expressed in meters above sea level |
| Forecast Horizon | Seven days |
| Baseline | Persistence forecasting |
| Evaluation | Chronological validation and test sets, RMSE, MAE, and improvement relative to persistence |

### Business and Industry Relevance

This project demonstrates an application of artificial intelligence to environmental sustainability and water-resource monitoring, aligning with Microsoft's work on data-driven environmental solutions.

More reliable short-term groundwater forecasts could help environmental researchers, water-resource managers, and other stakeholders:

- Anticipate changes in groundwater conditions.
- Identify unusual fluctuations that may require additional monitoring.
- Support more informed water-resource planning.
- Prioritize monitoring resources and further investigation.

Our work represents an experimental forecasting prototype rather than a validated operational decision-support system.

See the [original Microsoft challenge description](Challenge-Project-Overview.md) for additional context.

---

## Data Exploration

### Dataset Description

We used regional subsets of the [GROW groundwater dataset](https://zenodo.org/records/15149480), which contains groundwater time-series measurements, environmental variables, and well-level metadata.

Each observation is associated with a groundwater well and a timestamp.

| Dataset | Number of Wells | Time Period | Frequency | Original Dimensions |
|---|---:|---|---|---:|
| Netherlands regional subset | 105 | 2012–2022 | Monthly | 13,860 rows × 64 columns |
| Slovenia regional subset | 53 | 2019–2023 | Daily | 96,778 rows × 65 columns |

The Slovenian daily dataset served as the primary dataset for seven-day forecasting because its temporal resolution supports daily prediction targets.

### Repository Data Files

| File | Description |
|---|---|
| `nld_regional_105_wells_2012_2022.csv` | Monthly groundwater observations and environmental information from 105 wells in the Netherlands. |
| `svn_regional_53_wells_daily_2019_2023.csv` | Daily groundwater observations and environmental information from 53 wells in Slovenia. |
| `preprocessed_daily_dataset.csv` | Prepared daily dataset used for further analysis and feature development. |

### Key Variables

- `GROW_ID`: Unique groundwater well identifier.
- `date`: Timestamp associated with each observation.
- `groundwater_water_level_elevation_m_asl`: Groundwater elevation in meters above sea level and the primary prediction target.
- Precipitation and potential evapotranspiration.
- Temperature and vegetation indices.
- Land-use characteristics, soil properties, and groundwater withdrawal information.

### Data Cleaning and Preprocessing

Our preprocessing workflow included the following steps:

- Inspected missing values, data types, unique values, and feature distributions.
- Removed entirely missing, constant, and redundant columns.
- Converted dates to datetime format and sorted observations by well and date.
- Applied within-well linear interpolation to internal gaps in NDVI and groundwater elevation during exploratory preprocessing. The notebook reports 1,114 missing NDVI values and five missing groundwater values before interpolation.
- Forward-filled selected land-use and withdrawal variables within wells.
- Represented unknown soil texture as a separate category and one-hot encoded selected soil-texture features.
- Removed dataset-wide groundwater summary statistics and other flags that could introduce information leakage.
- Reloaded original groundwater observations for initial forecasting experiments rather than training on interpolated target values, excluding windows containing missing groundwater readings.
- Constructed trailing rolling features and chronological forecasting windows.
- Fitted model scalers using training observations only and restricted feature-selection calculations to the training period.

Retrospective interpolation and environmental feature availability require additional auditing before operational deployment because interpolation may use later observations, and some environmental inputs may not be available in real time.

### Exploratory Data Analysis


#### Figure 1: Groundwater Temporal Trends
Our exploratory data analysis focused on understanding groundwater behavior, temporal dependencies, missingness, regional differences, and potential environmental predictors.

<img width="1118" height="444" alt="image" src="https://github.com/user-attachments/assets/7d8084eb-a21e-4e80-b5b3-2b4fbf54dabe" />

**Interpretation:** The 30-day rolling mean captures shorter-term fluctuations, while the 90-day rolling mean reveals longer-term trends. The increase in groundwater elevation during 2023 motivated further investigation of forecasting performance.


#### Figure 2: Groundwater Variability

<img width="1040" height="448" alt="image" src="https://github.com/user-attachments/assets/5af3c686-9134-483c-9cb1-baacd3c70c1b" />

**Interpretation:** The 30-day rolling standard deviation reveals periods of increased groundwater variability, motivating the incorporation of rolling statistics as forecasting features.


### Temporal Trends and Rolling Statistics

Three representative wells were selected based on observation availability:

- `GROW-18108201772`
- `GROW-18108286252`
- `GROW-18108328402`

#### Groundwater Levels Across Wells

The temporal-trend plots in [Microsoft_4A_V2.ipynb](notebooks/Microsoft_4A_V2.ipynb) visualize groundwater elevation over time across the three selected wells.

**Key insight:** Daily groundwater elevations fluctuate across wells, with differences in magnitude and temporal behavior. A noticeable increase during 2023 motivated careful chronological evaluation and examination of model performance beyond the initial well.

The observed patterns also suggest that forecasting models trained on earlier groundwater conditions may struggle when later observations exhibit different distributions. The raw plots alone do not establish consistent seasonality.

#### Trailing Rolling Statistics

We examined 30-day and 90-day rolling statistics to characterize groundwater behavior at different temporal scales.

- Rolling means smooth short-term fluctuations and reveal longer-term trends.
- Rolling standard deviations characterize changes in variability.
- Rolling minimums and maximums describe recent groundwater ranges.
- Rolling slopes capture the direction and magnitude of recent changes.

**Key insight:** Different historical windows capture different aspects of groundwater behavior. These observations motivated the feature-engineering experiments and subsequent evaluation of 14-, 30-, and 90-day forecasting input windows.

The original rolling-statistics visualizations are available in the **Temporal Trends** section of [Microsoft_4A_V2.ipynb](notebooks/Microsoft_4A_V2.ipynb).

### Additional EDA Insights

- Autocorrelation (ACF) and partial autocorrelation (PACF) analysis were used to investigate temporal dependencies and potentially informative historical lags.
- Monthly comparisons were used to explore possible seasonal differences in groundwater behavior and forecasting difficulty.
- Environmental correlation analysis identified precipitation, potential evapotranspiration, and vegetation indices as candidate predictors alongside trailing groundwater statistics.
- Differences across wells motivated location-specific evaluation rather than relying exclusively on a single-well experiment.

Additional plots and exploratory results are available in the **Temporal Trends**, **Autocorrelation Plots**, and **Feature Selection** sections of [Microsoft_4A_V2.ipynb](notebooks/Microsoft_4A_V2.ipynb).

---

## Model Development

### Forecasting Pipeline


```mermaid
flowchart TD
    A["Groundwater and Environmental Data"]
    B["Preprocessing and EDA"]
    C["Chronological Data Splits"]
    D["Phase 1: History-Only Models"]
    E["Feature Engineering and Selection"]
    F["Phase 2: Feature-Enhanced Models"]
    G["Seven-Day Groundwater Forecasts"]
    H["RMSE, MAE and Baseline Evaluation"]

    A --> B --> C
    C --> D
    C --> E
    D --> F
    E --> F
    D --> G
    F --> G
    G --> H
```


### Two-Phase Model Development

Our forecasting approach evolved through two major experimental phases.

#### Phase 1: History-Only Forecasting

We initially used historical groundwater elevations as the sole model input to establish a controlled benchmark. We compared persistence, LSTM, and XGBoost models, investigating both absolute-elevation and change-based prediction targets.

These experiments demonstrated that historical groundwater measurements provide a strong forecasting foundation, but more complex models do not necessarily outperform persistence.

#### Phase 2: Environmental and Temporal Feature Integration

Building on the history-only experiments, we investigated whether additional environmental information and engineered groundwater statistics could improve forecasting performance.

Candidate variables included precipitation, temperature, evapotranspiration, vegetation indices, and geographic and site characteristics. Correlation analysis, lag analysis, and redundancy filtering guided the selection of additional predictors.

The final integrated models combined historical groundwater measurements with selected environmental predictors and rolling groundwater statistics.

This transition from history-only to multivariate forecasting produced our strongest experimental result: a test RMSE of **0.6342 m**, representing a **26.77% reduction relative to persistence** in the selected single-well experiment.


### Model Selection and Justification

We selected three forecasting approaches to compare simple statistical assumptions, nonlinear regression, and sequence-based neural networks.

#### Persistence Baseline

The persistence baseline assumes that the most recently observed groundwater elevation remains unchanged throughout the next seven days.

For a forecast origin at time `t`:

```text
Prediction(t + h) = Groundwater(t), for h = 1, ..., 7
```

Persistence is an important reference because groundwater levels can exhibit strong temporal dependence and relatively gradual changes. More complex models should demonstrate measurable improvements over this baseline to justify their additional complexity.

#### XGBoost

XGBoost is a gradient-boosted decision tree algorithm capable of capturing nonlinear relationships between predictors and groundwater elevations.

Historical groundwater observations are flattened into feature vectors, and a `MultiOutputRegressor` trains one XGBoost regressor for each of the seven forecast days.

XGBoost was selected because of its ability to model nonlinear relationships, incorporate engineered features, and provide feature-importance information.

#### Long Short-Term Memory (LSTM)

LSTM neural networks are designed to learn dependencies within sequential data.

The initial architecture uses:

- An LSTM layer containing 32 units.
- A dense layer containing 16 units with ReLU activation.
- An output layer producing seven daily predictions.

LSTM was selected to investigate whether recurrent neural networks could learn useful temporal relationships directly from historical groundwater sequences.

### Prediction Target Formulation

We investigated two prediction strategies.

#### Absolute-Elevation Forecasting

The initial models directly predict future groundwater elevations.

#### Change-Based Forecasting

The change-based models instead predict the difference between future groundwater elevations and the latest observed elevation.

```text
Target Change(t + h) = Groundwater(t + h) - Groundwater(t)

Predicted Groundwater(t + h) =
    Groundwater(t) + Predicted Change(t + h)
```

This formulation allows the model to focus on relative groundwater changes rather than absolute elevation levels, which may shift over time.

The change-based approach was particularly valuable when evaluating forecasts during periods with groundwater elevations different from those observed during training.

### Feature Engineering and Selection

The initial forecasting models used groundwater history as their primary input. Later experiments incorporated environmental observations and engineered temporal features.

Feature engineering included:

- Historical groundwater observations.
- 7-, 30-, and 90-day rolling means and standard deviations.
- 30- and 90-day rolling minimums and maximums.
- Trailing groundwater slopes.
- Deviations from rolling groundwater statistics.
- Lagged environmental observations.

The feature-selection pipeline evaluated within-well Pearson correlations with the change-based target, examined environmental lags, summarized absolute correlations across wells, and removed redundant predictors using a correlation threshold of 0.9.

Feature selection was restricted to training-period data to reduce information leakage risks.


### Environmental Feature Exploration

Beyond historical groundwater measurements, we investigated environmental and geographic variables available in the GROW dataset, including:

- **Meteorological conditions:** Precipitation and temperature.
- **Evapotranspiration:** Potential and actual evapotranspiration.
- **Vegetation conditions:** NDVI and leaf area index (LAI).
- **Geographic and site characteristics:** Well identifiers and regional information.
- **Land and soil characteristics:** Land use, soil texture, and groundwater withdrawal information.

Correlation analysis, lag analysis, and redundancy filtering were used to screen candidate predictors. The final integrated feature set combined six engineered groundwater statistics with four environmental predictors representing precipitation, potential evapotranspiration, and vegetation conditions.

Not all available or investigated variables were retained in the final forecasting models.


### Final Selected Features

The shared feature-selection process identified ten predictors for subsequent feature-integration experiments.

| Selected Feature | Lag (Days) |
|---|---:|
| Deviation from 7-day rolling mean | 0 |
| Deviation from 30-day rolling mean | 0 |
| Deviation from 30-day rolling maximum | 0 |
| MSWEP precipitation | 0 |
| ERA5 potential evapotranspiration | 0 |
| Deviation from 30-day rolling minimum | 0 |
| NDVI | 0 |
| 7-day rolling standard deviation | 0 |
| 30-day rolling slope | 0 |
| Low-vegetation leaf area index (LAI) | 90 |

For feature-enhanced XGBoost, selected features were appended to flattened historical groundwater inputs.

For feature-enhanced LSTM, selected features were concatenated with the LSTM representation of the historical groundwater sequence before the dense layers.

Although feature selection incorporated information across wells, the reported post-feature-integration model comparison was conducted on the selected single well.


### Training Configuration

The initial forecasting windows contained 30 historical days followed by seven prediction days.

Forecasting examples were split chronologically into approximately:

| Dataset Split | Proportion |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

Gaps were maintained between splits to prevent overlapping forecast targets. Model scalers were fitted on training data only.

The later feature-enhanced comparisons preserved the original forecasting windows and core model hyperparameters for comparability.

### Model Hyperparameters

| Parameter | LSTM | XGBoost |
|---|---|---|
| Historical input window | 30 days | 30 days |
| Forecast horizon | 7 days | 7 days |
| Architecture | LSTM(32) → Dense(16, ReLU) → Dense(7) | Seven regressors, 200 trees each |
| Optimization | Adam optimizer | Gradient boosting |
| Loss / objective | Mean squared error | Squared-error objective |
| Learning rate | Adam configuration | 0.05 |
| Batch size | 32 | Not applicable |
| Maximum epochs | 40 | Not applicable |
| Early stopping | Patience of 6 | Not applicable |
| Maximum tree depth | Not applicable | 3 |
| Row subsampling | Not applicable | 0.9 |
| Column subsampling | Not applicable | 0.9 |
| Random seed | 42 | 42 |

These configurations represent the project's experimental settings rather than the results of an exhaustive hyperparameter search.

### Evaluation Metrics

We evaluated forecasting performance using the following metrics:

**Root Mean Squared Error (RMSE)**

Measures the magnitude of forecasting errors while penalizing larger deviations more heavily.

**Mean Absolute Error (MAE)**

Measures the average absolute difference between predicted and observed groundwater elevations.

Both RMSE and MAE are expressed in meters. Lower values indicate better forecasting performance.

**Skill Relative to Persistence**

```text
Skill = 1 - (RMSE_model / RMSE_persistence)
```

- Positive skill indicates improvement over persistence.
- Zero skill indicates performance equivalent to persistence.
- Negative skill indicates worse performance than persistence.

For presentation purposes, skill values are expressed as percentages.

Additional evaluation included actual-versus-predicted groundwater plots, training and validation loss, historical-window comparisons, and XGBoost feature importance.

---

## Code Highlights

### Key Repository Files

| File / Directory | Description |
|---|---|
| [Microsoft_4A_V1.ipynb](notebooks/Microsoft_4A_V1.ipynb) | Earlier implementation and experimental development. |
| [Microsoft_4A_V2.ipynb](notebooks/Microsoft_4A_V2.ipynb) | Latest preprocessing, exploratory analysis, forecasting, feature integration, and evaluation workflow. |
| [data/](data/) | Original regional datasets and prepared daily dataset. |
| [requirements.txt](requirements.txt) | Core Python dependencies, supplemented by `statsmodels` during installation. |
| [Challenge-Project-Overview.md](Challenge-Project-Overview.md) | Original Microsoft challenge objectives and project context. |
| [Getting-Started-for-Fellows.md](Getting-Started-for-Fellows.md) | Initial project onboarding and collaboration guidance. |

### Key Functions

The following functions in V2 support the preprocessing, feature-engineering, forecasting, and evaluation workflows.

| Function | Description |
|---|---|
| `missing_summary(df)` | Summarizes missingness and characteristics of incomplete variables. |
| `plot_interp(...)` | Visualizes original and interpolated values around missing observations. |
| `rolling_slope(s, w)` | Calculates a least-squares slope over a trailing historical window. |
| `build_rolling_features(s)` | Constructs trailing groundwater statistics for feature analysis. |
| `make_windows(series)` | Generates historical and future sequences for multi-well forecasting. |
| `scores(...)` | Computes forecasting error metrics for observed and predicted groundwater elevations. |
| `build_exog(well_id, origins, feature_list)` | Aligns selected lagged features with forecast origins. |
| `make_xgb_feat()` | Creates the multi-output XGBoost configuration used in feature-integration experiments. |

The notebook-based organization allows readers to follow the complete experimental workflow, inspect intermediate results, and review the progression from initial models to feature-enhanced forecasting.

---

## Results and Key Findings

### Single-Well Model Comparison

The following recorded results are from the **Model Evaluation Part 2** section of V2 for well `GROW-18108201772`.

These results represent a selected single-well experiment and should not be interpreted as aggregate performance across all groundwater wells.

| Model | Validation RMSE (m) | Test RMSE (m) | Test MAE (m) | Test Skill vs. Persistence |
|---|---:|---:|---:|---:|
| Persistence | 0.3190 | 0.8661 | 0.4239 | 0.00% |
| XGBoost | 0.9197 | 2.4070 | 1.5440 | −177.90% |
| XGBoost + Features | 0.8435 | 2.4812 | 1.5961 | −186.47% |
| XGBoost (Change) | 0.3682 | 0.7938 | 0.3635 | +8.35% |
| XGBoost (Change) + Features | 0.1882 | 0.7208 | 0.3139 | +16.78% |
| LSTM | 0.5227 | 1.4219 | 0.8670 | −64.16% |
| LSTM + Features | 0.5313 | 2.0744 | 1.3855 | −139.50% |
| LSTM (Change) | 0.3166 | 0.8712 | 0.4148 | −0.59% |
| **LSTM (Change) + Features** | **0.1527** | **0.6342** | **0.2730** | **+26.77%** |


<img width="2012" height="1032" alt="image" src="https://github.com/user-attachments/assets/6672d50a-d97f-4391-a701-d8bcda74b154" />

*Figure 3. Validation and test RMSE for the initial single-well forecasting experiments before feature integration. Lower values indicate better performance.*



### Best-Performing Model

The feature-enhanced, change-based LSTM achieved the lowest validation and test RMSE among the recorded configurations.

| Performance Indicator | Result |
|---|---:|
| Persistence Test RMSE | 0.8661 m |
| Best Model Test RMSE | **0.6342 m** |
| Best Model Test MAE | **0.2730 m** |
| RMSE Reduction Relative to Persistence | **26.77%** |

The 26.77% improvement represents a relative reduction in RMSE compared with persistence. It does not represent the percentage of predictions falling within a specified ground-truth tolerance.

### Impact of Change-Based + Feature Integrated Forecasting

| XGBoost Prediction Approach | Test RMSE |
|---|---:|
| Absolute groundwater elevation | 2.4070 m |
| Groundwater-level changes | 0.7938 m |
| Groundwater-level changes + selected features | **0.7208 m** |

Reformulating the prediction target substantially improved XGBoost performance.

Feature integration further reduced the errors of both change-based model families. However, adding features to direct absolute-elevation models worsened their test RMSE, suggesting that feature integration and target formulation should be evaluated together.


### Impact of Feature Integration

The final experiments evaluated whether environmental variables and engineered groundwater features improved forecasting performance.

| Change-Based Model | Without Features | With Features |
|---|---:|---:|
| XGBoost | 0.7938 m | **0.7208 m** |
| LSTM | 0.8712 m | **0.6342 m** |

*All values represent test RMSE for the original single-well experiment. Lower values indicate better performance.*

<img width="1486" height="610" alt="image" src="https://github.com/user-attachments/assets/a0260bab-7433-4081-bfae-445103461e9f" />


*Figure 4. Model performance following environmental and temporal feature integration.*

**Key takeaway:** Feature integration improved both change-based forecasting models, with the largest improvement observed in LSTM. However, adding features to absolute-elevation models increased test RMSE, demonstrating that additional predictors are most effective when combined with an appropriate prediction target.



### Feature Importance Analysis

To better understand the contribution of different predictors, we examined grouped feature importance in the feature-enhanced, change-based XGBoost model.

<img width="754" height="376" alt="image" src="https://github.com/user-attachments/assets/1165274b-d161-4dac-bb93-3ffd59d5245a" />

*Figure 5. Relative feature importance grouped by input category for the change-based XGBoost model with integrated features.*

**Key findings:**

- Historical groundwater levels accounted for 51.9% of model feature importance.
- Engineered rolling statistics contributed 40.9%.
- Environmental predictors collectively contributed 7.2%, including vegetation (3.1%), evapotranspiration (2.1%), and precipitation (2.0%).


Historical groundwater measurements and engineered rolling statistics collectively accounted for 92.8% of grouped XGBoost feature importance, while environmental predictors accounted for the remaining 7.2%. Despite their smaller relative importance,
integrating additional features improved change-based forecasting performance. These results highlight the complementary value of environmental information while emphasizing the dominant role of historical groundwater behavior. Feature importance does not establish causality.






### Multi-Well Evaluation

History-only experiments were repeated across three selected groundwater wells using a fixed 30-day historical window and seven-day forecast horizon.

| Well | Persistence RMSE (m) | Direct XGBoost RMSE (m) | Change-Based XGBoost RMSE (m) |
|---|---:|---:|---:|
| GROW-18108201772 | 0.8661 | 2.4070 | **0.7938** |
| GROW-18108286252 | **0.3831** | 0.5689 | 0.3921 |
| GROW-18108328402 | **0.9089** | 1.0545 | 0.9527 |

**Key finding:** Change-based XGBoost improved upon direct XGBoost across all three wells but outperformed persistence on only one.

These results demonstrate the importance of location-specific evaluation and the limitations of generalizing from the strongest single-well experiment.

### Historical Window Sensitivity

We evaluated whether using different amounts of historical groundwater information influenced forecasting performance.

| Historical Window | Mean Validation RMSE (m), Change-Based XGBoost |
|---|---:|
| 14 days | 0.433 |
| 30 days | 0.459 |
| 90 days | **0.430** |

The 90-day historical window achieved the lowest mean validation RMSE across the three selected wells, followed closely by the 14-day window.

These findings suggest that longer historical sequences do not necessarily produce consistently better forecasts and that window length should be evaluated empirically.

### Forecasting Across Selected Months

Using a fixed 30-day historical window, we compared persistence and change-based XGBoost during March, August, and November 2023.

Both approaches exhibited:

- Their lowest mean RMSE in March.
- Their highest mean RMSE in August.

Change-based XGBoost achieved lower mean RMSE than persistence during all three selected months.

This analysis suggests that forecasting difficulty can vary across time periods. However, because the comparison covers selected months from a single year, it does not establish recurring seasonal effects.

### Model Evaluation Visualizations

Additional experimental visualizations are available in [Microsoft_4A_V2.ipynb](notebooks/Microsoft_4A_V2.ipynb), including:

- Actual-versus-predicted groundwater elevation plots.
- LSTM training and validation loss.
- XGBoost feature-importance plots.
- Model performance comparisons.
- Multi-well forecasting evaluations.
- Historical-window sensitivity analysis.
- Post-feature-integration results.

### Summary of Key Findings

- Persistence was a competitive baseline and outperformed the original absolute-elevation models.
- Predicting groundwater-level changes substantially improved XGBoost forecasting performance.
- Environmental and temporal feature integration was most effective when combined with change-based forecasting.
- The feature-enhanced, change-based LSTM achieved the strongest recorded single-well results.
- Forecasting performance varied across wells, historical windows, and selected time periods, emphasizing the importance of evaluating model robustness.

---

## Discussion and Reflection

### What Worked Well

Establishing persistence as a competitive baseline provided a meaningful reference for evaluating more complex forecasting models.

Reformulating the forecasting problem to predict relative groundwater changes rather than absolute elevations substantially improved XGBoost performance. Combining change-based forecasting with selected environmental and rolling features produced the strongest single-well configuration.

Exploratory data analysis and feature engineering were important in identifying temporal patterns, potential environmental predictors, and historical dependencies.

Chronological data splitting, training-only scaling, and training-period feature selection also reduced several common information leakage risks associated with time-series forecasting.

### What Did Not Work and Why

The initial absolute-elevation LSTM and XGBoost models underperformed the persistence baseline. Adding environmental and temporal features did not improve the test performance of these direct forecasting configurations.

One possible explanation is temporal distribution shift. Models trained on earlier groundwater conditions may struggle when later groundwater elevations differ substantially from those observed during training.

Persistence also remained stronger than change-based XGBoost on two of the three evaluated wells.

These results demonstrate that increased model complexity does not automatically lead to improved forecasting performance. Model formulation, temporal behavior, and feature relevance must be considered together.

### Project Limitations

- **Geographic generalization:** The strongest feature-enhanced model was evaluated on one well, while history-only multi-well experiments covered three wells. These experiments do not establish generalization to unseen locations.
- **Temporal distribution shift:** Changes in groundwater conditions over time may reduce forecasting reliability.
- **Missing observations:** Excluding incomplete forecasting windows reduces the amount of available training data.
- **Potential preprocessing leakage:** Retrospective interpolation may use later observations and should be audited for real-time forecasting.
- **Environmental feature availability:** Some environmental observations may not be obtainable at the time forecasts are generated.
- **Limited seasonal evaluation:** Selected-month comparisons from a single year are insufficient to establish recurring seasonal patterns.
- **Operational readiness:** The notebook provides an experimental forecasting workflow rather than a production-ready system.

### Lessons Learned

This project demonstrated that effective machine learning requires more than selecting a sophisticated algorithm.

Target formulation, feature quality, temporal validation, geographic variability, and meaningful baseline comparisons can be equally important to model architecture.

Our iterative approach helped us identify unsuccessful configurations, investigate potential causes, and improve forecasting performance through more appropriate target formulations and feature integration.

Reporting both successful and unsuccessful experiments provides a more reliable understanding of model behavior and supports more responsible future development.

---

## Next Steps

Future development could focus on improving forecasting accuracy, reliability, geographic generalization, and practical usability.

- **Expand multi-well evaluation:** Evaluate feature-enhanced models across additional wells and geographic regions, including held-out wells and later time periods.
- **Improve preprocessing:** Audit missing-data handling and investigate causal preprocessing strategies that avoid incorporating unavailable future observations.
- **Verify environmental feature availability:** Ensure that environmental predictors are obtainable at the forecast origin in practical applications.
- **Optimize model configurations:** Explore alternative LSTM architectures, XGBoost configurations, shared multi-well models, and validation-based hyperparameter optimization.
- **Extend temporal analysis:** Investigate historical-window sensitivity and seasonal differences across additional years and hydrological conditions.
- **Quantify forecasting uncertainty:** Develop prediction intervals and assess forecast reliability under different groundwater conditions.
- **Evaluate operational success criteria:** Assess predictions against Microsoft's challenge objective using an explicitly defined ground-truth tolerance metric, including the 30% tolerance and 20% stretch goal, rather than equating RMSE reductions with tolerance-based accuracy.
- **Further develop interactive forecasting tools:** Improve the usability of forecasting outputs for environmental researchers and water-resource stakeholders.

Ultimately, these improvements could contribute to a more reliable, transferable, and practical AI-based groundwater forecasting framework.

---

## License and Data Usage

This project was developed for the Fall 2026 Break Through Tech AI Studio challenge with Microsoft.

No open-source software license has been established for this repository. Reuse, redistribution, and external publication permissions should be confirmed with the Challenge Advisor or repository maintainers before external use.

The source dataset remains subject to the licensing and attribution terms provided in the [GROW dataset's Zenodo record](https://zenodo.org/records/15149480) and associated source metadata.

Dataset permissions do not automatically extend to the software developed in this repository.

---

## References

- [GROW Groundwater Dataset](https://zenodo.org/records/15149480)
- [GROW Dataset Research Paper](https://www.nature.com/articles/s41597-026-06966-1)
- [Microsoft Challenge Project Overview](Challenge-Project-Overview.md)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [XGBoost Documentation](https://xgboost.readthedocs.io/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Statsmodels Documentation](https://www.statsmodels.org/)

---

## Acknowledgements

We thank Microsoft and Break Through Tech AI Studio for providing the opportunity to work on this industry-sponsored groundwater forecasting challenge.

Special thanks to our Microsoft Challenge Advisor, **Aarti Dwivedi**, and Break Through Tech AI Coach, **Alexandra Ladyzhensky**, for their guidance, feedback, and support throughout the project.

---

**Microsoft 4A | Break Through Tech AI Studio | Fall 2026**



