# SWYNEX Bioinformatics Internship - Task 03
## Visualize Patterns in Gene Expression Data

### 1. Project Overview
This project focuses on visualizing normalized gene expression patterns across control and comparison conditions using a simulated gene expression dataset.

The objective is to explore and compare expression distributions using appropriate plots without making causal or unsupported biological conclusions.

### 2. Dataset Source and Provenance
- Source: Synthetic practice-data.csv supplied by SWYNEX Technologies; normalized output generated during Task 02.
- Dataset type: Synthetic educational dataset.
- Records: 160
- Conditions: Control (85 records) and Comparison (75 records).
- Input used: normalized_gene_expression.csv generated in Task 02.
- No external biological or patient dataset was used.
- Formal licence details were not included in the supplied materials, and redistribution permissions were not independently established.

### 3. Tools and Libraries
- Google Colab
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

### 4. Workflow
1. Loaded the normalized gene expression dataset from Task 02.
2. Inspected dataset dimensions, data types and condition distribution.
3. Checked for missing values and duplicate records.
4. Generated visualizations to compare expression patterns.
5. Performed input validation using normal, empty and missing-column test cases.
6. Saved plots and validation results as project evidence.

### 5. Visualizations
Three plots were generated:

- Boxplot: Compared the distribution and median normalized expression between conditions.
- Violin plot: Displayed the estimated distribution of normalized expression values.
- Barplot: Compared mean normalized expression with standard deviation error bars.

All expression values are reported as CPM (Counts Per Million).

### 6. Results and Interpretation

| Measurement | Control | Comparison |
|---|---:|---:|
| Number of records | 85 | 75 |
| Median CPM | 7,584.48 | 8,791.74 |
| Mean CPM | 10,110.16 | 10,774.07 |
| Minimum CPM | 383.44 | 108.26 |
| Maximum CPM | 43,535.54 | 35,446.56 |

The comparison condition showed a higher median CPM (8,791.74) than the control condition (7,584.48), indicating a slightly higher central expression value. The mean CPM was also higher in the comparison condition (10,774.07) compared with the control condition (10,110.16).

The boxplot showed considerable variation in both groups, with the control condition containing higher extreme expression values. The violin plot provided additional information about the distribution and density of expression values, showing broad distributions across both conditions.

The barplot showed relatively close mean expression values between the groups, with standard deviation error bars indicating considerable variability within each condition.

Overall, the comparison condition showed slightly higher mean and median expression values, while the control condition had a higher maximum CPM. The distributions also showed considerable overlap, suggesting that the differences between the groups were not clearly separated.

These findings represent descriptive patterns in the synthetic dataset and do not establish statistical significance, causality or confirmed biological differences. No differential expression analysis was performed.
### 7. Validation
Three validation cases were performed:

| Test ID | Test case | Result |
|---|---|---|
| T01 | Normal input | PASS |
| T02 | Empty input | PASS |
| T03 | Missing required column | PASS |

All three validation cases produced the expected detection results. Detailed expected and observed outputs are available in Task03_Validation_Results.csv.

### 8. Assumptions and Limitations
- The dataset is synthetic and intended for educational practice.
- Normalized expression values were obtained using CPM normalization in Task 02.
- Boxplots, violin plots and barplots were used for descriptive comparison.
- The barplot error bars represent standard deviation.
- CPM normalization does not correct for gene length, composition bias or batch effects.
- No statistical significance testing or differential expression analysis was performed.
- No causal or clinical conclusions can be drawn from this dataset.

### 9. Project Outputs
- SWYNEX_Task03_Gene_Expression_Visualization.ipynb
- Task03_Boxplot_Expression_by_Condition.png
- Task03_Violin_Expression_by_Condition.png
- Task03_Barplot_Mean_Expression_by_Condition.png
- Task03_Validation_Results.csv

### 10. Reproducibility
The notebook contains the Python code, dataset inspection, visualization steps and validation procedures used in this project.

The workflow can be reproduced using the supplied synthetic practice dataset and the normalized output from Task 02.

---

Project: SWYNEX Bioinformatics Internship - Task 03
Task: Visualize Patterns
Dataset: Synthetic Gene Expression Practice Dataset
