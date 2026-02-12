# Getting Started with ML Complete Guide

Welcome to the **100 Days of Machine Learning** learning resource! This guide will help you get up and running with the project in minutes.

## ⚡ Quick Setup (5 minutes)

### Step 1: Clone the Repository (1 min)

```bash
git clone https://github.com/mokshagnachintha/ml-complete-guide.git
cd ml-complete-guide
```

### Step 2: Create Virtual Environment (1 min)

```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies (2 min)

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter (1 min)

```bash
jupyter notebook
```

Your browser will open automatically. You're ready to start learning!

## 🎯 Your First Lesson

1. Open Jupyter Notebook
2. Navigate to `day15-working-with-csv-files`
3. Open `working-with-csv.ipynb`
4. Read the notebook and run each cell by pressing `Shift+Enter`

## 📚 Learning Recommendations

### Week 1-2: Foundations (Days 15-22)
Learn how to work with data:
- Day 15: CSV files
- Day 16: JSON and SQL
- Day 17: APIs
- Day 18: Web scraping
- Days 19-22: Data exploration and analysis

**Time Commitment**: 5-7 hours

### Week 3-5: Data Preprocessing (Days 24-45)
Master data preparation:
- Days 24-27: Scaling and encoding
- Days 28-30: Transformations
- Days 31-40: Missing values and imputation
- Days 42-45: Outlier detection and feature engineering

**Time Commitment**: 12-15 hours

### Week 6-9: ML Algorithms (Days 48-68)
Learn core algorithms:
- Days 48-57: Regression models
- Days 58-60: Classification models
- Days 61-68: Ensemble methods

**Time Commitment**: 15-20 hours

**Total**: ~4-5 weeks at 5-7 hours/week

## 🔧 How to Use Jupyter Notebooks

### Running Cells
- **Run one cell**: Click the cell and press `Shift+Enter`
- **Run all cells**: Go to Cell menu → Run All
- **Clear output**: Go to Cell menu → All Output → Clear

### Code vs Markdown
- **Code cells**: Contain Python code (grey background)
- **Markdown cells**: Contain explanations and documentation
- You can edit both and re-run as needed

### Tips for Success
1. **Don't just read** - Type out the code yourself
2. **Experiment** - Modify code and see what happens
3. **Take notes** - Create markdown cells with your learning points
4. **Run in order** - Cells often depend on previous cells' outputs

## 💻 Popular Tools & Shortcuts

### Jupyter Shortcuts
| Shortcut | Action |
|----------|--------|
| `Shift+Enter` | Run cell |
| `Ctrl+Enter` | Run cell (stay in place) |
| `Alt+Enter` | Run cell and insert new one |
| `Esc, B` | Create new cell below |
| `Esc, A` | Create new cell above |
| `Esc, M` | Convert to markdown |
| `Esc, Y` | Convert to code |

### Useful Jupyter Commands
```python
# Get help
help(function_name)

# Show variables
%whos

# Time code execution
%timeit sum(range(100))

# Display all dataframe rows
pd.set_option('display.max_rows', None)
```

## 🐛 Troubleshooting

### Problem: Notebook won't start
```bash
# Clear cache and try again
jupyter notebook --no-browser --ip 127.0.0.1
```

### Problem: ModuleNotFoundError
```bash
# Verify virtual environment is activated
# If not, activate it:
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate

# Reinstall packages
pip install -r requirements.txt
```

### Problem: Jupyter kernel not available
```bash
# Add virtual environment to Jupyter
python -m ipykernel install --user --name ml-env --display-name "ML"
# Then select "ML" kernel from Jupyter's kernel menu
```

## 📖 Understanding the Tutorial Structure

Each day's folder contains:

```
day15-working-with-csv-files/
├── working-with-csv.ipynb        # Main tutorial notebook
├── readme.md                      # Topic overview and links
├── *.csv                          # Sample datasets
└── [supporting files]
```

### Inside Each Notebook

```
1. Introduction
   └─ Topic overview and objectives
   
2. Theory & Concepts
   └─ Foundational knowledge
   
3. Code Examples
   └─ Working implementations
   
4. Practice Exercises
   └─ Fill-in-the-blank challenges
   
5. Real-world Application
   └─ Practical use case with dataset
   
6. Key Takeaways
   └─ Summary of learning points
```

## 🎓 Learning Tips

### Read Before You Code
- Understand the theory first
- Check comments in code
- Read docstrings for functions

### Hands-on Learning
- Type code, don't copy-paste
- Experiment with parameters
- Break things intentionally

### Track Your Progress
- Keep a learning journal
- Document what you learn
- File issues for concepts that confuse you

### Join the Community
- Star the repository if you find it helpful
- Share your learning journey
- Contribute improvements

## 🚀 Next Steps

1. ✅ **Setup Complete** - You're all set!
2. 📓 **Pick a starting day** - Begin with Day 15 or your interest area
3. 💾 **Create a fork** - To save your progress and modifications
4. 🤝 **Contribute** - Share your improvements with the community
5. 🎯 **Build projects** - Apply what you learn

## 📝 Project Ideas

After completing each module, apply your knowledge:

### Data Handling Projects
- Scrape a website and analyze the data
- Build a data pipeline from multiple sources
- Clean and profile a real-world dataset

### Modeling Projects
- Predict house prices with linear regression
- Classify iris species with logistic regression
- Build a customer segmentation model with K-means

### Advanced Projects
- Create an ensemble model for competition data
- Deploy a trained model as a web service
- Build a complete ML pipeline with preprocessing

## 🎬 Getting Help

### Resources
- 📚 Check the README.md for more info
- 📖 Read comments and docstrings in code
- 🔍 Search Stack Overflow for specific errors
- 📞 Open an issue on GitHub

### Before Asking for Help
1. Read the error message carefully
2. Google the error message
3. Check if the cell above ran successfully
4. Try restarting the kernel

## 🏆 Milestones

Track your progress:

- [ ] Week 1: Complete Days 15-22 (Data handling)
- [ ] Week 3: Complete Days 24-40 (Preprocessing)
- [ ] Week 5: Complete Days 48-60 (Regression & Classification)
- [ ] Week 7: Complete Days 61-68 (Ensemble Methods)

---

## 📞 Need Help?

- 📖 Full documentation in [README.md](README.md)
- 📋 Contribution guidelines in [CONTRIBUTING.md](CONTRIBUTING.md)
- 🗂️ Browse topic folders for specific notebooks

**Happy Learning! 🎉 You've got this!**
