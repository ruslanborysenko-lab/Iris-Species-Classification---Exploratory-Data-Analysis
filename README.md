# Iris Species Classification - Exploratory Data Analysis

## Project Overview
This project performs comprehensive exploratory data analysis on the Iris flower dataset, examining morphological measurements of three iris species: Iris setosa, Iris versicolor, and Iris virginica. The analysis focuses on identifying patterns, relationships, and distinguishing features across species using statistical methods and data visualization techniques.

## Dataset
The Iris dataset contains 150 samples (50 per species) with 4 features:
- **Sepal Length** (cm)
- **Sepal Width** (cm)
- **Petal Length** (cm)
- **Petal Width** (cm)
- **Species** (class label)

## Analysis Components

### 1. Data Overview
- Dataset structure and data type validation
- Statistical summary (count, mean, std, quartiles)
- Class distribution verification

### 2. Missing Value Analysis
- Comprehensive check for null values
- Data integrity validation

### 3. Univariate Analysis
- Distribution analysis for each feature
- Histogram visualization
- Identification of potential outliers

### 4. Data Transformation
- Column renaming for easier manipulation
- Duplicate detection

### 5. Relationship Analysis Between Variables
- Groupby operations by species
- Statistical aggregation (mean, median)
- Correlation analysis within species
- Scatter plot visualization
- Comparative bar chart analysis

## Key Findings
- **Petal dimensions** (length and width) are the most discriminative features for species classification
- **Iris-setosa** has the smallest petals, **Iris-versicolor** medium-sized, and **Iris-virginica** the largest
- **Sepal dimensions** show more overlap across species
- Strong positive correlation (r=0.75) between sepal length and width in Iris-setosa
- Dataset is balanced and complete with no missing values or duplicates

## Technologies Used
- **Python**: Core programming language
- **pandas**: Data manipulation and analysis
- **matplotlib**: Data visualization
- **Jupyter Notebook**: Interactive development environment

## Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Setup
```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd Irisy

# Install required packages
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook iris.ipynb
```

## Project Structure
```
Irisy/
├── iris.ipynb              # Main analysis notebook
├── 25__iris.csv            # Dataset
├── requirements.txt        # Python dependencies
└── README.md              # Project documentation
```

## Usage
1. Open `iris.ipynb` in Jupyter Notebook
2. Run cells sequentially to reproduce the analysis
3. Explore visualizations and statistical insights

## Future Enhancements
- Implement machine learning classification models (Logistic Regression, Decision Trees, SVM)
- Apply feature engineering techniques
- Cross-validation and model performance evaluation
- Interactive visualizations using seaborn or plotly

## Author
Junior Data Scientist

## License
This project is available for educational and portfolio purposes.
