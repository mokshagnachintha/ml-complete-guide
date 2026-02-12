# ML Complete Guide - 100 Days of Machine Learning

A comprehensive, hands-on learning resource covering machine learning fundamentals, data preprocessing, feature engineering, regression, classification, and ensemble methods. This project contains 68+ interactive Jupyter notebooks with complete implementations and explanations.

## 🎯 Overview

This repository is designed as a structured learning path for machine learning enthusiasts. Each day covers a specific topic with detailed explanations, code examples, and practical datasets. Perfect for beginners to intermediate learners.

## 📚 Topics Covered

### Data Handling & Exploration (Days 15-22)
- Working with CSV, JSON, and SQL files
- API integration for data collection
- Web scraping with pandas
- Exploratory Data Analysis (EDA)
- Descriptive statistics
- Univariate and Bivariate analysis
- Pandas Profiling for automated data profiling

### Data Preprocessing (Days 24-45)
- **Scaling & Normalization**: Standardization, Normalization
- **Encoding**: Ordinal encoding, One-hot encoding
- **Transformations**: Column transformers, Function transformers, Power transformers, Binning
- **Date/Time Handling**: Working with temporal data
- **Missing Values**: Complete case analysis, Imputation strategies, KNN Imputer, Iterative Imputer
- **Outlier Detection**: Z-score method, IQR method, Percentile-based detection
- **Feature Engineering**: Construction, Splitting, PCA

### Regression Models (Days 48-57)
- Simple Linear Regression
- Multiple Linear Regression
- Regression Metrics
- Gradient Descent variants
- Polynomial Regression
- Regularized Models (Ridge, Lasso, ElasticNet)

### Classification & Ensemble Methods (Days 58-68)
- Logistic Regression
- Classification Metrics
- Random Forest
- AdaBoost
- Stacking and Blending
- K-Means Clustering
- Gradient Boosting

## 🚀 Quick Start

### Prerequisites
- Python 3.7+
- Jupyter Notebook or JupyterLab
- pip or conda for package management

### Installation

1. Clone the repository:
```bash
git clone https://github.com/mokshagnachintha/ml-complete-guide.git
cd ml-complete-guide
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Start Jupyter:
```bash
jupyter notebook
```

## 📖 How to Use This Repository

1. **For Beginners**: Start with Day 15 and progress sequentially through the notebooks
2. **By Topic**: Jump to specific days based on your learning goals
3. **For Reference**: Use specific days as implementation guides for your projects
4. **Hands-on Practice**: Each notebook includes code cells you can run and modify

## 🗂️ Project Structure

```
├── day15-working-with-csv-files/      # Data import and CSV handling
├── day16-working-with-json-and-sql/   # JSON and SQL data sources
├── day17-api-to-dataframe/            # API data integration
├── day18-pandas-dataframe-web-scraping/ # Web scraping
├── day19-descriptive-stats/           # Statistical analysis
├── day20-univariate-analysis/         # Single variable analysis
├── day21-bivariate-analysis/          # Relationship analysis
├── day22-pandas-profiling/            # Automated profiling
├── day24-standardization/             # Feature scaling
├── day25-normalization/               # Min-max normalization
├── day26-ordinal-encoding/            # Categorical encoding
├── day27-one-hot-encoding/            # Multi-class encoding
├── day28-column-transformer/          # Feature transformation
├── day29-sklearn-pipelines/           # Model pipelines
├── day30-function-transformer/        # Custom transformations
├── day31-power-transformer/           # Power transformations
├── day32-binning-binarization/        # Binning strategies
├── day33-handling-mixed-variables/    # Mixed data types
├── day34-handling-date-time/          # Temporal data
├── day35-complete-case-analysis/      # Handling missing data
├── day36-imputing-numerical-data/     # Numerical imputation
├── day37-handling-missing-categorical/ # Categorical imputation
├── day38-missing-indicator/           # Missing data indicators
├── day39-knn-imputer/                 # KNN imputation
├── day40-iterative-imputer/           # Iterative imputation
├── day42-outlier-zscore/              # Z-score outlier detection
├── day43-outlier-iqr/                 # IQR outlier detection
├── day44-outlier-percentiles/         # Percentile-based detection
├── day45-feature-engineering/         # Feature construction
├── day47-pca/                         # Principal component analysis
├── day48-simple-linear-regression/    # Basic regression
├── day49-regression-metrics/          # Regression evaluation
├── day50-multiple-linear-regression/  # Multivariate regression
├── day51-gradient-descent/            # Gradient descent basics
├── day52-types-gradient-descent/      # Gradient descent variants
├── day53-polynomial-regression/       # Polynomial models
├── day55-regularized-models/          # Ridge, Lasso, ElasticNet
├── day56-lasso-regression/            # L1 regularization
├── day57-elasticnet-regression/       # L1+L2 regularization
├── day58-logistic-regression/         # Binary classification
├── day59-classification-metrics/      # Classification evaluation
├── day60-logistic-regression-contd/   # Advanced logistic regression
├── day65-random-forest/               # Random forest classifier
├── day66-adaboost/                    # AdaBoost ensemble
├── day68-stacking-blending/           # Advanced ensembles
├── kmeans/                            # K-means clustering
├── gradient-boosting/                 # Gradient boosting
├── requirements.txt                    # Python dependencies
├── LICENSE                             # MIT License
├── README.md                           # This file
└── GETTING_STARTED.md                 # Getting started guide
```

## 📋 Requirements

This project uses popular Python ML libraries:
- **Core**: NumPy, Pandas, Matplotlib, Seaborn
- **ML**: Scikit-learn, XGBoost
- **Data**: Requests, Beautiful Soup
- **Jupyter**: Jupyter Notebook/Lab

See [requirements.txt](requirements.txt) for complete dependencies.

## 💡 Use Cases

This learning resource is perfect for:
- 📚 **Students** learning machine learning fundamentals
- 🔄 **Career switchers** transitioning into data science
- 💼 **Professionals** looking to brush up on ML concepts
- 🎓 **Educators** seeking structured teaching materials
- 🏆 **Competitors** preparing for data science competitions

## 🎓 Learning Path

### Beginner Level (Days 15-30)
Master data handling, exploration, and basic transformations
- Time: 2-3 weeks
- Focus: Data fundamentals

### Intermediate Level (Days 31-60)
Learn feature engineering, regression, and classification
- Time: 4-5 weeks  
- Focus: Core ML algorithms

### Advanced Level (Days 61-68)
Understand ensemble methods and advanced techniques
- Time: 2 weeks
- Focus: Production-ready models

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Adding new notebooks
- Improving existing content
- Fixing bugs or typos
- Suggesting enhancements

## 📝 Getting Started

For a detailed guide on setting up and starting your learning journey, see [GETTING_STARTED.md](GETTING_STARTED.md).

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with Python, Jupyter, Pandas, Scikit-learn, and other amazing open-source libraries
- Inspired by the machine learning community and educational best practices
- Datasets sourced from various public repositories and educational platforms

## 📞 Support

- 📖 Check existing notebooks for examples
- 📝 Review documentation files
- 🐛 Open an issue for bugs or questions
- 💬 Contribute improvements via pull requests

## 🌟 Star History

If you find this resource helpful for your learning journey, please consider giving it a star! Your support motivates continuous improvement.

---

**Happy Learning! 🚀**

Start with [GETTING_STARTED.md](GETTING_STARTED.md) and begin your machine learning journey today.
