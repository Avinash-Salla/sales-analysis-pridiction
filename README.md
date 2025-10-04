📊 Tech Stack: Python, Pandas, Scikit-learn, Matplotlib, Power BI

📝 Steps: Data Cleaning → EDA → Hypothesis Testing → Predictive Models → Dashboard

Solving Process Summary
The task involved several steps to enhance a data analysis pipeline for sales data. This included adding visualizations, improving model evaluation, performing feature engineering, automating reporting, and preparing data for dashboard integration.

The solving process addressed each of these requirements sequentially:

Add visualizations (EDA plots): Modified the perform_eda function to include plots for sales over time, top 10 products, correlation heatmap, and sales distribution using Matplotlib and Seaborn.
Evaluate models properly: Enhanced the run_regression function to include R² score and a predicted vs. actual sales plot, and the run_classification function to include a confusion matrix and display precision, recall, and F1-score via the classification report.
Feature engineering: Updated the load_and_clean_data function to create new columns for Month, Quarter, Year from the 'Date' column, calculate 'Profit Margin', and categorize 'Discount Rate' into buckets.
Automate reporting: Developed a generate_report function to summarize the key findings from EDA and the performance metrics of both regression and classification models. The analysis functions were updated to return their results for reporting.
Dashboard integration: Added a export_data_for_dashboard function to save the cleaned data and model predictions (actual vs. predicted) to CSV files, suitable for import into dashboard tools.
Refine and integrate: Consolidated all the functions into a single script and integrated them within the main function for sequential execution. Added error handling for file loading and checks for sufficient data for modeling.
Data Analysis Key Findings
The code for performing EDA with visualizations was successfully implemented, including plots for top 10 products, sales over time, correlation heatmap, and sales distribution.
Model evaluation was enhanced with the addition of R² score and predicted vs. actual plot for regression, and confusion matrix, precision, recall, and F1-score for classification.
Feature engineering steps to extract temporal features, calculate profit margin, and bucket discount rates were successfully incorporated into the data loading and cleaning process.
A function to generate a comprehensive report summarizing EDA and model performance metrics was developed.
Functionality to export cleaned data and model predictions to CSV files for dashboard integration was added.
