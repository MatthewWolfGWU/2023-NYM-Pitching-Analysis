# New York Mets Baseball Analytics Project

A comprehensive Python-based baseball analytics project analyzing the 2023 New York Mets pitching performance using MLB Statcast data, featuring exploratory data analysis, machine learning clustering, and advanced statistical modeling.

## Overview

This project performs in-depth analysis of the New York Mets' 2023 pitching staff using pitch-level data from MLB's Statcast system. The analysis spans multiple deliverables covering descriptive statistics, pitcher comparisons, predictive modeling, and clustering techniques to identify patterns in pitching performance.

## Project Objectives

- Analyze pitch characteristics and performance metrics for NYM pitchers
- Compare individual pitcher profiles (Kodai Senga, Tylor Megill, etc.)
- Identify optimal pitch types and sequencing strategies
- Apply machine learning clustering to discover pitcher archetypes
- Build predictive models for pitch outcomes
- Benchmark NYM pitchers against league-wide trends

## Data Source

**Dataset**: MLB Statcast pitch-level data via `pybaseball` library
- **Season**: 2023 (March 30 - October 2)
- **Team Focus**: New York Mets (NYM)
- **Comparison**: Full MLB dataset for benchmarking
- **Granularity**: Individual pitch observations with 90+ features

**Key Variables**:
- Pitch characteristics: velocity, spin rate, movement, release point
- Batted ball metrics: exit velocity, launch angle, launch speed
- Outcome data: pitch type, result, strike zone location
- Contextual information: count, runners on base, inning

## Analysis Components

### Deliverable 1 & 2: Exploratory Data Analysis

**Pitch Characteristics Analysis**
- Launch angle vs. launch speed relationships
- Release extension vs. effective speed correlations
- Batted ball rate classifications (ground balls, line drives, fly balls)

**Event Type Analysis**
- Strikes, balls, hits, outs distribution
- Pitch type breakdown by pitcher
- Strikeout pitch analysis (putaway pitches)
- Handedness matchups (L/L, L/R, R/L, R/R)

**Individual Pitcher Profiles**
- **Kodai Senga**: Pitch arsenal breakdown and effectiveness
- **Tylor Megill**: Performance metrics and pitch sequencing
- Comparative analysis across NYM pitching staff

**Visualizations**
- Interactive Bokeh plots for pitch movement
- Side-by-side pitch distribution comparisons
- Batted ball outcome heatmaps

### Deliverable 3: Machine Learning & Clustering

**Linear Regression**
- Predictive modeling of pitch outcomes
- Feature importance analysis
- Model validation and performance metrics

**K-Means Clustering Analysis**
- **NYM Cluster Model**: Identifying pitcher types within the Mets organization
- **MLB-wide Cluster Model**: Benchmarking against league patterns
- Optimal cluster determination using elbow method and silhouette scores

**Principal Component Analysis (PCA)**
- Dimensionality reduction on pitch characteristics
- Variance explained analysis
- Visualization of pitcher groupings in reduced feature space
- Interpretation of principal components

**Cluster Insights**
- Power pitcher vs. finesse pitcher archetypes
- Velocity-based segmentation
- Movement profile classifications

### Deliverable 4: Advanced Statistical Analysis

**Distribution Analysis**
- **Exit Velocity Histograms**: NYM vs. MLB comparison
- **Fastball Usage Patterns**: Team and league-wide trends
- Statistical tests for distribution differences

**Pitcher-Specific Deep Dives**
- Kodai Senga advanced metrics
- Tylor Megill performance breakdown
- Pitch sequencing effectiveness

**League Comparison**
- NYM pitching staff benchmarking
- Identification of competitive advantages
- Areas for improvement based on MLB trends

## Technologies Used

- **Python 3**: Primary programming language
- **Jupyter Notebook**: Interactive analysis environment
- **Libraries**:
  - `pybaseball`: MLB Statcast data retrieval
  - `pandas`: Data manipulation and analysis
  - `numpy`: Numerical computing
  - `matplotlib`: Static visualizations
  - `bokeh`: Interactive visualizations
  - `scikit-learn`: Machine learning (clustering, PCA, regression)
  - `scipy`: Statistical analysis

## Key Findings

### Pitching Staff Overview
- Comprehensive pitch count analysis for all NYM pitchers
- Identification of primary pitch types per pitcher
- Handedness matchup effectiveness patterns

### Pitch Effectiveness
- Strikeout pitch identification by pitcher
- Optimal pitch sequencing strategies
- Contact quality metrics (launch angle, exit velocity)

### Clustering Results
- NYM pitchers group into distinct performance archetypes
- League-wide clustering reveals competitive positioning
- PCA highlights key differentiating features

### Comparative Analysis
- NYM exit velocity distributions vs. MLB averages
- Fastball usage patterns relative to league trends
- Competitive advantages in specific pitch types

## Project Structure

```
.
├── All_Deliverable_code.ipynb    # Complete analysis notebook
├── Deliverable 4.pptx             # Final presentation
└── README.md                      # Project documentation
```

## Methodology

1. **Data Acquisition**: Retrieved 2023 Statcast data using pybaseball API
2. **Data Cleaning**: Handled missing values, filtered relevant features
3. **Exploratory Analysis**: Visualized distributions and relationships
4. **Feature Engineering**: Created derived metrics (batted ball rates, pitch effectiveness)
5. **Statistical Modeling**: Linear regression for outcome prediction
6. **Unsupervised Learning**: K-means clustering and PCA for pattern discovery
7. **Validation**: Cross-team comparison with MLB-wide dataset

## Statistical Techniques

- **Descriptive Statistics**: Mean, median, variance analysis
- **Correlation Analysis**: Relationships between pitch characteristics
- **Linear Regression**: Predictive modeling with multiple features
- **K-Means Clustering**: Pitcher archetype identification
- **Principal Component Analysis**: Dimensionality reduction
- **Distribution Comparison**: Histogram analysis, statistical tests

## Insights for Baseball Operations

1. **Pitcher Development**: Identify areas for improvement based on league benchmarks
2. **Game Strategy**: Optimize pitch sequencing based on effectiveness data
3. **Matchup Optimization**: Leverage handedness and pitch type advantages
4. **Talent Evaluation**: Cluster analysis for scouting and acquisition
5. **Performance Monitoring**: Track metrics against historical and league trends

## Visualizations

- Launch angle/speed scatter plots
- Pitch movement charts (horizontal/vertical break)
- Exit velocity distribution histograms
- Cluster visualization in PCA-reduced space
- Pitch type usage by pitcher bar charts
- Interactive Bokeh dashboards

## Future Enhancements

- Real-time data integration for in-season analysis
- Predictive models for injury risk
- Opponent-specific game planning tools
- Integration with player tracking data
- Time series analysis for performance trends

## Academic Context

**Course**: Programming for Analytics
**Institution**: George Washington University
**Deliverables**: 4 comprehensive analysis phases
**Tools**: Python, Jupyter Notebook, MLB Statcast Data

## Data Attribution

Data provided by MLB Advanced Media through the pybaseball library, which accesses Baseball Savant's publicly available Statcast data.

## Contributors

- Matthew Wolf
- Group 4 Team Members

## License

This project was completed as part of academic coursework at George Washington University. Data is sourced from publicly available MLB Statcast information.
