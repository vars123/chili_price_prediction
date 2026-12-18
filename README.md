# Forecasting Red Bird's Eye Chili Prices in Jakarta Pusat

BMK5202 Python Programming for Business Analytics. Group Vibe Coders.

The project forecasts the next-day retail price of red bird's eye chili in Jakarta Pusat (Info Pangan Jakarta, Rp/kg). Every model is compared with persistence, which assumes that tomorrow's price equals today's price.

## Folder Structure
| Folder | Notebook | Content |
|---|---|---|
| `Project_Vibe_Coders_Report.pdf` | | Final report |
| `data/` | | Datasets used by every notebook |
| `01_data_preparation/` | `01_price_features_all_areas` | Lagged price features for five Jakarta areas |
| `02_descriptive_analysis_and_basket_selection/` | `01_descriptive_analysis` | Behaviour of the price and its daily change |
| | `02_y_descriptive_storybook` | Summary charts and data checks |
| | `03_price_variable_selection` | Price baskets P1, P2 and P3 |
| | `04_local_weather_variables` | Weather basket |
| | `05_other_commodities_basket` | Commodity basket |
| | `06_calendar_variables` | Holiday basket |
| | `07_final_basket_dataset` | Final dataset with 13 predictors |
| `03_part1_models/` | `01` to `05` | Linear regression, Lasso, random forest, gradient boosting and neural network |
| | `06_part1_model_selection` | Model selection on validation error |
| `04_part2_improved_model/` | `01_part2_reasoning` | Design of the improved model |
| | `02_part2_results` | Final Part 2 results |
| | `03_appendix_c_inputs` | Tables C1 to C7 and Figures C1 to C6 of the report |
| `05_further_exploration/` | `01_seven_day_forecast` | Seven-day forecast |
| | `02_pca` | Principal component analysis |
| | `03_prediction_ranges` | 80% prediction ranges for all six models |

Each notebook has an `.html` copy with its code and results. Files in `data/sources/` are reference copies of intermediate data and are not read by any notebook.

## Data

| File | Content |
|---|---|
| `Final_dataset_all_variables.csv` | All variables |
| `Final_dataset_selected_baskets.csv` | 991 days from 15 January 2024 to 15 October 2026, with the price, period label and 13 predictors |
| `Final_basket_definitions.csv` | Variables in each basket |
| `price_features_all_areas.csv` | Price features for all five areas |
| `ipj_cabe_rawit_merah_daily.csv` | Raw IPJ daily prices for the five Jakarta areas |
| `ipj_pusat_market_prices.csv` | IPJ entries for the four Jakarta Pusat markets (Senen, Tanah Abang, Gondangdia, Cempaka Putih) |
| `sources/cianjur_bandung_rainfall_from_2024.csv` | Daily rainfall in Cianjur and Bandung |
| `sources/d1_weather_features.csv` | Jakarta weather features |
| `sources/d1_weather_dictionary.pdf` | Definitions of the weather features |
| `sources/price_features_jakarta_pusat.csv` | Price features for Jakarta Pusat only |
| `sources/red_rawit_commodities_combined.csv` | Price features for all five areas with garlic, shallot and other chili prices |

The training period is 15 January 2024 to 31 December 2025. The validation period is 1 January to 30 June 2026. The test period is 1 July to 15 October 2026.

## Method and Results

**Part 1.** Each model selected its own baskets and predicted the price level. The five models were compared on validation error. All five had larger errors than persistence. The neural network had the lowest error (Rp3,821 compared with Rp3,610) and was selected.

**Part 2.** Four inputs were built from price behaviour: Rise, Fall, Big Fall and Barat vs Normal. All six models used the same inputs and predicted the daily change. They were compared with five rolling cross-validation periods. All six models beat persistence. Median regression performed best, with a 2.9% lower error in cross-validation and a 4.2% lower error in the test period.

**Further exploration.** For the seven-day forecast, all six models beat persistence by 9% to 12%. Lasso performed best. When principal components of the 13 Part 1 candidates were used as inputs, no model beat persistence. The 80% prediction ranges of the six models contained the actual test price on 79% to 83% of days and were about 12% narrower than those of persistence.

**Conclusion.** The choice of inputs mattered more than the choice of model. Inputs based on yesterday's move and the gap to the Barat market improved next-day forecasts. The same inputs gave larger gains for seven-day forecasts.

## How to Run

1. Keep the folder structure. Every notebook reads from `../data/`.
2. Open a notebook in Jupyter or VS Code and run all cells. Outputs are saved in an `outputs/` folder. Figures in the layout printed in the report are saved in `outputs/report_figures/` and `outputs/appendix_c/`.
3. The calendar notebook installs the `holidays` package in its first cells.

Required packages: pandas, numpy, scikit-learn, matplotlib, seaborn and holidays. Random seed 42 is used wherever randomness applies.
