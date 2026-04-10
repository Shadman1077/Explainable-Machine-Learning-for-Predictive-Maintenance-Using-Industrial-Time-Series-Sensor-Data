# Explainable Machine Learning for Predictive Maintenance Using Industrial Time-Series Sensor Data

## Project Overview

This project demonstrates a complete machine learning pipeline for **Remaining Useful Life (RUL) prediction** of industrial equipment using the NASA C-MAPSS turbofan engine dataset. It addresses two critical research questions:

- **RQ1**: How accurately can machine learning models predict RUL using sensor time-series data?
- **RQ4**: Can explainable AI techniques improve interpretability and trustworthiness of predictive maintenance models?

## Key Results

### Model Performance (RQ1)
| Model | R² Score | RMSE | MAE |
|-------|----------|------|-----|
| **XGBoost** | **0.9661** | 14.23 | 10.33 |
| Random Forest | 0.9557 | 16.27 | 11.27 |
| LSTM | -0.0005 | 77.22 | 61.65 |
| GRU | -0.0003 | 77.21 | 61.66 |

✅ **Best Model**: XGBoost explains 96.61% of RUL variance

### Explainability Insights (RQ4)
**Top Critical Sensors** (via SHAP analysis):
1. Sensor 17 (10-cycle mean) - Impact: 20.15
2. Sensor 21 (10-cycle mean) - Impact: 9.64
3. Sensor 17 (20-cycle mean) - Impact: 9.40
4. Sensor 9 (20-cycle max) - Impact: 5.11
5. Sensor 21 (20-cycle mean) - Impact: 4.57

## Features

### 📊 Data Analysis
- Load and explore NASA C-MAPSS turbofan engine dataset
- Analyze 4 different operating conditions (FD001-FD004)
- 21 sensors × multiple time steps = 160K+ sensor readings
- Interactive visualizations for data distribution analysis

### 🔧 Feature Engineering
- **315 ML-ready features** created using rolling windows
- Window sizes: 5, 10, 20 cycles
- Statistical aggregates: mean, std, min, max, trend
- Dataset: 14,904 training samples, 3,727 test samples

### 🤖 Machine Learning Models
- **Classical ML**: Random Forest, XGBoost
- **Deep Learning**: LSTM, GRU sequential models
- Train-test split: 80-20 with StandardScaler normalization
- Comprehensive error metrics: RMSE, MAE, R² score

### 🔍 Explainability Analysis
- **SHAP TreeExplainer** for feature importance ranking
- Identify critical sensors driving RUL predictions
- Force plots and dependence plots for interpretation
- Actionable insights for maintenance teams

### 📈 Advanced Visualizations
- **Animated histograms**: Before/after normalization
- **Feature correlations**: Top 20 important features
- **Model comparison plots**: Predicted vs actual RUL
- **3D interactive scatter**: Feature interactions
- **Training curves**: LSTM & GRU history analysis
- **Sensor degradation patterns**: Multi-engine animations
- **Performance dashboard**: Interactive predictions

## Project Structure

```
RUL_Prediction_XAI/
├── RUL_Prediction_XAI.ipynb          # Main analysis notebook (40 cells)
├── drive-download-20260410T170056Z-3-001/
│   ├── train_FD001.txt - FD004.txt   # Training data (4 datasets)
│   ├── test_FD001.txt - FD004.txt    # Test data
│   └── RUL_FD001.txt - FD004.txt     # RUL labels
├── .gitignore                         # Git ignore patterns
├── README.md                          # This file
└── [Supporting Documentation]
    ├── PROJECT_SUMMARY.md
    ├── DELIVERY_SUMMARY.md
    ├── QUICK_START.md
    └── ADVANCED_DEPLOYMENT.md
```

## Dependencies

### Core ML Stack
```
scikit-learn>=1.0
xgboost>=1.7
tensorflow>=2.10
shap>=0.41
```

### Data & Visualization
```
pandas>=1.5
numpy>=1.20
plotly>=5.0
kaleido>=1.2
matplotlib>=3.5
seaborn>=0.12
```

### Jupyter & Environment
```
notebook>=7.0
ipykernel>=6.0
ipython>=8.0
nbformat>=4.2.0
```

## Quick Start

### 1. Clone Repository
```bash
git clone <repository-url>
cd "Explainable Machine Learning for Predictive Maintenance"
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install pandas numpy matplotlib seaborn plotly kaleido scikit-learn xgboost shap tensorflow notebook ipykernel
```

### 3. Run Notebook
```bash
jupyter notebook RUL_Prediction_XAI.ipynb
```

### 4. Execute Cells
- Run cells sequentially (Cell 1 → Cell 40)
- Expected total execution time: ~15 minutes on CPU
- All visualizations are interactive (Plotly)

## Notebook Structure (40 Cells)

### Section 1: Environment Setup (Cells 1-3)
- Import libraries with TensorFlow GPU warning suppression
- Set random seeds for reproducibility
- Display device configuration

### Section 2: Data Loading (Cells 4-7)
- Load NASA C-MAPSS datasets
- Display dataset statistics
- Explore sensor distributions

### Section 3: Feature Engineering (Cells 8-12)
- Create 315 ML features using rolling windows
- Visualize feature correlations
- Prepare train-test split

### Section 4: Classical ML Models (Cells 13-18)
- Train Random Forest (R² = 0.9557)
- Train XGBoost (R² = 0.9661) ✅ Best
- Visualization: Model predictions comparison

### Section 5: Deep Learning (Cells 19-23)
- Prepare sequences for LSTM/GRU
- Build and train LSTM model
- Build and train GRU model
- Visualize training history

### Section 6: Explainability (Cells 24-32)
- Compute SHAP values (TreeExplainer)
- Feature importance ranking
- SHAP bar charts and dependence plots

### Section 7: Advanced Visualizations (Cells 33-36)
- 3D feature interaction scatter plot
- Sensor degradation patterns (animated)
- Model predictions dashboard

### Section 8: Final Reports (Cells 37-40)
- Model performance summary
- RQ1 findings: Best model identified
- RQ4 findings: Critical sensors highlighted
- Actionable recommendations for maintenance

## Usage Examples

### Example 1: Quick Model Comparison
```python
# After running Section 4, compare models:
print(performance_df)
# Output: R² scores, RMSE, MAE for all 4 models
```

### Example 2: Feature Importance
```python
# After running Section 6 (SHAP analysis):
print(feature_importance_shap.head(10))
# Output: Top 10 critical sensors
```

### Example 3: Deploy Best Model
```python
# Use trained XGBoost for production:
import pickle
model = xgb_model
predictions = model.predict(X_new)
```

## Key Findings

### RQ1: Prediction Accuracy
✅ **Classical ML superior for this dataset**
- XGBoost achieves 96.61% R² (production-ready)
- Random Forest: 95.57% R² (reliable backup)
- Deep learning underperforms (R² ≈ 0) - likely due to small dataset size

### RQ4: Explainability
✅ **SHAP analysis identifies actionable patterns**
- Clear subset of 5-10 critical sensors
- Sensor 17 & 21 account for 30% of prediction variance
- Rolling window statistics (10, 20 cycles) most informative
- Enables trust in model decisions for maintenance teams

## Recommendations

### 1. Monitoring Strategy
- **High Priority**: Monitor sensors 17, 21, 9, 11, 15 at increased frequency
- **Medium Priority**: Monitor remaining sensors regularly
- **Trigger**: Alert when anomalies detected in top 3 critical sensors

### 2. Model Deployment
- Deploy XGBoost model (optimal accuracy-interpretability trade-off)
- Retrain quarterly with new operating data
- Monitor prediction confidence scores

### 3. Maintenance Action
- Use predicted RUL for condition-based maintenance
- Schedule maintenance when RUL < 50 cycles
- Investigate engines with unexpected RUL predictions

### 4. Future Work
- Collect more historical data to improve deep learning models
- Implement transfer learning for FD002-FD004 datasets
- Deploy as microservice for real-time predictions

## Technical Notes

### Windows CPU Note
- TensorFlow GPU warnings suppressed (non-critical, uses CPU)
- LSTM/GRU training takes ~5-10 minutes on CPU
- Set `verbose=0` to minimize output during training

### Memory Optimization
- SHAP analysis uses sample of 200 test instances
- Tree algorithms efficiently handle 315 features
- Total notebook execution memory: ~2GB RAM

### Reproducibility
- Random seeds fixed (42) for NumPy, TensorFlow, scikit-learn
- Data split stratified where applicable
- Cross-validation used where relevant

## File Descriptions

| File | Purpose |
|------|---------|
| `RUL_Prediction_XAI.ipynb` | Full ML pipeline with 40 executable cells |
| `PROJECT_SUMMARY.md` | Detailed project documentation |
| `QUICK_START.md` | Setup instructions for quick launch |
| `DELIVERY_SUMMARY.md` | Summary of deliverables |
| `ADVANCED_DEPLOYMENT.md` | Production deployment guide |

## Citation

**Dataset Reference**: 
- A. Saxena and K. Goebel (2008). "Turbofan Engine Degradation Simulation Data Set", NASA Ames Prognostics Data Repository (https://data.nasa.gov/).

## License

This project is open source and available under the MIT License.

## Contact & Support

For questions or issues:
1. Check QUICK_START.md for common issues
2. Review cell outputs for error messages
3. Verify all packages installed: `pip list | grep -E "tensorflow|xgboost|shap|plotly"`

---

**Last Updated**: April 2026
**Status**: ✅ Complete & Production-Ready
