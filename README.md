# Unsupervised Customer Segments

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> Machine learning project using unsupervised learning to segment German customers. Implements data cleaning, PCA dimensionality reduction, and K-means clustering to identify target demographics for mail-order marketing campaigns.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Motivation](#project-motivation)
- [Dataset](#dataset)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## 🎯 Overview

This project analyzes demographic data from **Arvato Financial Services** to identify customer segments for a German mail-order sales company. Using unsupervised learning techniques, the analysis compares the general population of Germany with the company's existing customer base to pinpoint which population segments are most likely to become customers.

The project demonstrates practical application of:
- **Data preprocessing** and cleaning strategies for real-world messy data
- **Dimensionality reduction** using Principal Component Analysis (PCA)
- **Clustering algorithms** (K-means) to discover natural groupings in data
- **Statistical analysis** to compare population vs. customer distributions

## 💡 Project Motivation

This project is part of the **Udacity Introduction to Machine Learning Nanodegree**. It addresses a real-world business problem: optimizing marketing campaigns by identifying which segments of the population are most likely to respond to mail-order marketing.

**Business Problem:**
- Mail-order marketing is expensive
- Targeting the wrong demographics wastes resources
- Understanding customer segments improves ROI

**Solution:**
- Analyze 891,211+ demographic records from the general German population
- Compare with 191,652+ existing customer records
- Identify distinguishing characteristics of likely customers
- Enable data-driven targeting for future campaigns

## 📊 Dataset

The project uses proprietary data provided by **Arvato Financial Services** and **Bertelsmann**:

### Files
- **`Udacity_AZDIAS_Subset.csv`** - Demographics data for the general German population
  - 891,211 persons × 85 features
  
- **`Udacity_CUSTOMERS_Subset.csv`** - Demographics data for existing customers
  - 191,652 persons × 85 features

- **`AZDIAS_Feature_Summary.csv`** - Feature metadata
  - Data types, missing value encodings, and feature descriptions

- **`Data_Dictionary.md`** - Detailed documentation of all 85 demographic features

### Feature Categories
Demographics are organized across multiple levels:
- **Person-level:** Age, gender, financial typology, lifestyle preferences
- **Household-level:** Income, family composition, residence duration
- **Building-level:** Building type, construction year, location quality
- **Geographic:** Regional wealth, urbanization, purchasing power

> ⚠️ **Note:** Due to data licensing agreements with Arvato Bertelsmann, the raw datasets are **not** included in this repository and must be removed from local machines after project completion.

## 🚀 Installation

### Prerequisites
- Python 3.x
- Jupyter Notebook
- Anaconda (recommended)

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/gour6380/Unsupervised-Customer-Segments.git
   cd Unsupervised-Customer-Segments
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   conda create -n customer-segments python=3.8
   conda activate customer-segments
   ```

3. **Install required packages:**
   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn
   ```

4. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook Identify_Customer_Segments.ipynb
   ```

### Required Libraries
```python
numpy
pandas
scikit-learn
matplotlib
seaborn
```

## 📁 Project Structure

```
Unsupervised-Customer-Segments/
│
├── Identify_Customer_Segments.ipynb    # Main analysis notebook
├── Identify_Customer_Segments.html     # HTML export of notebook
├── AZDIAS_Feature_Summary.csv          # Feature metadata
├── README.md                            # Project documentation
├── .gitignore                           # Git ignore file
│
└── Data Files (not included in repo):
    ├── Udacity_AZDIAS_Subset.csv      # General population data
    ├── Udacity_CUSTOMERS_Subset.csv   # Customer data
    └── Data_Dictionary.md              # Feature descriptions
```

## 🔬 Methodology

### Step 0: Data Loading
- Load general demographics and customer datasets
- Explore initial data structure and feature distributions
- Review feature metadata and data dictionary

### Step 1: Data Preprocessing
**Challenge:** Real-world data contains missing values, inconsistent encodings, and need careful handling.

**Approach:**
- Assess missing value patterns (both row-level and column-level)
- Identify and re-encode categorical features
- Remove features and observations with excessive missing data
- Handle unknown/special value encodings documented in feature summary
- Create reusable data cleaning pipeline

**Key Decisions:**
- Drop columns with >20% missing values
- Drop rows with >20% missing values
- Convert categorical features to numeric encodings
- Handle unknown values (-1, 0, X, XX) appropriately

### Step 2: Feature Transformation
**Dimensionality Reduction:**
- Apply **StandardScaler** for feature normalization
- Implement **Principal Component Analysis (PCA)**
- Analyze explained variance to select optimal number of components
- Reduce 85 features to ~15-30 principal components (retaining 80-90% variance)

**Benefits:**
- Reduces computational complexity
- Eliminates multicollinearity
- Captures main patterns in data
- Improves clustering performance

### Step 3: Clustering
**K-Means Clustering:**
- Apply clustering to transformed general population data
- Determine optimal number of clusters using:
  - Elbow method (within-cluster sum of squares)
  - Silhouette analysis
- Apply same transformation to customer data
- Compare cluster distributions between populations

**Analysis:**
- Identify over-represented clusters (popular customer segments)
- Identify under-represented clusters (unpopular segments)
- Characterize each cluster using original features
- Generate actionable insights for marketing

### Step 4: Interpretation
- Map principal components back to original features
- Identify which demographic characteristics define each cluster
- Compare customer base vs. general population cluster membership
- Provide business recommendations

## 🔍 Key Findings

> **Note:** Update this section with your actual findings after completing the analysis

### Target Customer Segments
- **Cluster X:** [Description of over-represented demographic]
  - Characteristics: [Key features]
  - Recommendation: [Marketing strategy]

- **Cluster Y:** [Description of another promising segment]
  - Characteristics: [Key features]
  - Recommendation: [Marketing strategy]

### Segments to Avoid
- **Cluster Z:** [Description of under-represented demographic]
  - Characteristics: [Key features]
  - Recommendation: [Avoid targeting]

### Business Impact
- Potential to increase campaign ROI by X%
- Reduce marketing waste by targeting high-propensity segments
- Enable data-driven customer acquisition strategies

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Python 3** | Primary programming language |
| **Jupyter Notebook** | Interactive development environment |
| **NumPy** | Numerical computing and array operations |
| **Pandas** | Data manipulation and analysis |
| **Scikit-learn** | Machine learning algorithms (PCA, K-means, StandardScaler) |
| **Matplotlib** | Data visualization and plotting |
| **Seaborn** | Statistical data visualization |

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

> ⚠️ **Data License:** The datasets used in this project are proprietary and provided under special agreement with Arvato Bertelsmann. They are **NOT** included in this repository and must not be redistributed.

## 🙏 Acknowledgments

- **Udacity** - For providing the project framework and learning platform
- **Arvato Financial Services** - For providing the real-world demographic datasets
- **Bertelsmann** - For partnership and data access
- **AZ Direct** - For mail-order sales domain expertise

---

## 📚 Additional Resources

- [Udacity Machine Learning Nanodegree](https://www.udacity.com/course/intro-to-machine-learning-nanodegree--nd229)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [PCA Tutorial](https://scikit-learn.org/stable/modules/decomposition.html#pca)
- [K-Means Clustering](https://scikit-learn.org/stable/modules/clustering.html#k-means)

---

**Project Author:** [Your Name]  
**GitHub:** [@gour6380](https://github.com/gour6380)  
**Date:** February 2026
