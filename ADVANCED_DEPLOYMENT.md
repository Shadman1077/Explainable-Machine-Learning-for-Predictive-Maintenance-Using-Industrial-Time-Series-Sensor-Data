# Advanced Usage & Deployment Guide

## 🚀 Production Deployment Checklist

### Before Deploying to Production:

- [ ] Model performance validated on test set (R² > 0.95)
- [ ] SHAP analysis completed (interpretability confirmed)
- [ ] Cross-validation performed on all datasets
- [ ] Residual analysis shows no systematic bias
- [ ] Model retraining schedule defined (every 100 engines or quarterly)
- [ ] Monitoring dashboards set up
- [ ] Fallback procedures defined
- [ ] Documentation completed
- [ ] Team trained on model usage

---

## 💻 Model Serving Examples

### Example 1: Real-time Prediction for Single Engine

```python
import numpy as np
import pandas as pd
import xgboost as xgb

# Load trained model
xgb_model = xgb.XGBRegressor()
xgb_model.load_model('xgboost_rul_model.json')

def predict_rul_for_engine(sensor_data_df):
    """
    Input: DataFrame with 21 sensor columns and multiple cycles
    Output: Predicted RUL in cycles
    """
    # Create features from sensor data
    features = create_ml_features(sensor_data_df, window_sizes=[5, 10, 20])
    
    # Get latest features (most recent cycle)
    latest_features = features.iloc[-1].values.reshape(1, -1)
    
    # Predict
    rul_prediction = xgb_model.predict(latest_features)[0]
    
    # Add confidence interval (based on MAE)
    mae = 10.33
    confidence_interval = (rul_prediction - mae, rul_prediction + mae)
    
    return {
        'predicted_rul': rul_prediction,
        'predicted_rul_cycles': int(np.ceil(rul_prediction)),
        'confidence_lower': confidence_interval[0],
        'confidence_upper': confidence_interval[1],
        'maintenance_recommended': rul_prediction < 20,
        'urgent_action_needed': rul_prediction < 5
    }

# Example usage
sensor_data = pd.read_csv('engine_123_sensors.csv')
result = predict_rul_for_engine(sensor_data)

print(f"Engine Predicted RUL: {result['predicted_rul_cycles']} cycles")
print(f"Confidence Range: {result['confidence_lower']:.1f} - {result['confidence_upper']:.1f}")
print(f"Maintenance Recommended: {result['maintenance_recommended']}")
```

### Example 2: Batch Prediction for Fleet

```python
def batch_predict_fleet(fleet_sensor_data):
    """
    Predict RUL for multiple engines
    Input: Dict of engine_id -> sensor_dataframe
    Output: DataFrame with predictions for all engines
    """
    results = []
    
    for engine_id, sensor_df in fleet_sensor_data.items():
        try:
            prediction = predict_rul_for_engine(sensor_df)
            prediction['engine_id'] = engine_id
            results.append(prediction)
        except Exception as e:
            print(f"Error predicting Engine {engine_id}: {e}")
            results.append({'engine_id': engine_id, 'error': str(e)})
    
    return pd.DataFrame(results).sort_values('predicted_rul_cycles')

# Example usage
fleet_data = {
    'ENGINE_001': pd.read_csv('engine_001.csv'),
    'ENGINE_002': pd.read_csv('engine_002.csv'),
    'ENGINE_003': pd.read_csv('engine_003.csv'),
}

fleet_predictions = batch_predict_fleet(fleet_data)

# Priority maintenance list
print("\n=== PRIORITY MAINTENANCE SCHEDULE ===")
for idx, row in fleet_predictions.head(5).iterrows():
    print(f"{row['engine_id']}: RUL = {row['predicted_rul_cycles']} cycles "
          f"(Action Level: {'URGENT' if row['urgent_action_needed'] else 'PLANNED'})")
```

### Example 3: Explain Individual Prediction with SHAP

```python
import shap

def explain_prediction_shap(sensor_data_df):
    """
    Provide SHAP-based explanation for a single prediction
    Shows which sensors most influenced the RUL prediction
    """
    # Create features
    features = create_ml_features(sensor_data_df, window_sizes=[5, 10, 20])
    latest_features = features.iloc[-1].values.reshape(1, -1)
    
    # Create SHAP explainer
    explainer = shap.TreeExplainer(xgb_model)
    shap_values = explainer.shap_values(latest_features)
    
    # Get top influential features
    top_features_idx = np.argsort(np.abs(shap_values[0]))[-5:][::-1]
    
    explanation = []
    for idx in top_features_idx:
        feature_name = X_train_ml.columns[idx]
        contribution = shap_values[0][idx]
        direction = "increases" if contribution > 0 else "decreases"
        
        explanation.append({
            'feature': feature_name,
            'impact': abs(contribution),
            'direction': direction,
            'effect': f"{direction} predicted RUL by {abs(contribution):.2f} cycles"
        })
    
    return pd.DataFrame(explanation)

# Example usage
sensor_data = pd.read_csv('engine_123_sensors.csv')
explanation = explain_prediction_shap(sensor_data)

print("=== WHY DID THE MODEL PREDICT THIS RUL? ===")
for idx, row in explanation.iterrows():
    print(f"{idx+1}. {row['feature']}: {row['effect']}")
```

---

## 📊 Monitoring & Model Drift Detection

### Example: Continuous Model Performance Monitoring

```python
class RULModelMonitor:
    """Monitor model performance and detect drift"""
    
    def __init__(self, baseline_model, baseline_mae=10.33):
        self.model = baseline_model
        self.baseline_mae = baseline_mae
        self.prediction_history = []
        self.error_history = []
    
    def add_prediction(self, true_rul, predicted_rul):
        """Track prediction and error for monitoring"""
        error = abs(true_rul - predicted_rul)
        self.error_history.append(error)
        self.prediction_history.append({
            'true_rul': true_rul,
            'predicted_rul': predicted_rul,
            'error': error,
            'timestamp': pd.Timestamp.now()
        })
    
    def check_model_drift(self, window_size=100):
        """Check if model performance has degraded"""
        if len(self.error_history) < window_size:
            return None
        
        recent_mae = np.mean(self.error_history[-window_size:])
        mae_increase = (recent_mae - self.baseline_mae) / self.baseline_mae * 100
        
        return {
            'recent_mae': recent_mae,
            'baseline_mae': self.baseline_mae,
            'percent_increase': mae_increase,
            'drift_detected': mae_increase > 10,  # 10% threshold
            'action_required': mae_increase > 20   # 20% threshold
        }
    
    def get_performance_report(self):
        """Generate monitoring report"""
        if not self.error_history:
            return None
        
        errors = np.array(self.error_history)
        
        return {
            'total_predictions': len(errors),
            'mean_error': np.mean(errors),
            'std_error': np.std(errors),
            'min_error': np.min(errors),
            'max_error': np.max(errors),
            'within_mae': (errors <= self.baseline_mae).sum(),
            'accuracy_percentage': (errors <= self.baseline_mae).sum() / len(errors) * 100
        }

# Example usage
monitor = RULModelMonitor(xgb_model, baseline_mae=10.33)

# Simulate some predictions
for true, pred in zip([45, 23, 156, 89, 12], [42, 25, 150, 92, 8]):
    monitor.add_prediction(true, pred)

#Check for drift
drift_report = monitor.check_model_drift()
print("Model Drift Status:", drift_report)

# Get performance report
perf_report = monitor.get_performance_report()
print("Performance Report:", perf_report)
```

---

## 🔄 Retraining Pipeline

### Example: Automated Model Retraining

```python
def retrain_model_pipeline(new_training_data, old_model_path='xgboost_rul_model.json'):
    """
    Automated retraining pipeline with validation
    """
    print("Starting model retraining pipeline...")
    
    # Step 1: Load new data
    print("1. Loading new training data...")
    X_new, y_new = create_ml_features(new_training_data)
    
    # Step 2: Validate new data
    print("2. Validating data quality...")
    if len(X_new) < 1000:
        raise ValueError("Insufficient training samples")
    if y_new.std() < 5:
        raise ValueError("Insufficient RUL variance in data")
    print(f"   ✓ {len(X_new)} samples, RUL std: {y_new.std():.2f}")
    
    # Step 3: Split data
    print("3. Splitting data...")
    X_train, X_test, y_train, y_test = train_test_split(X_new, y_new, test_size=0.2)
    
    # Step 4: Train new model
    print("4. Training new model...")
    new_model = xgb.XGBRegressor(
        n_estimators=200,
        max_depth=8,
        learning_rate=0.1,
        random_state=42
    )
    new_model.fit(X_train, y_train, verbose=False)
    
    # Step 5: Evaluate new model
    print("5. Evaluating new model...")
    y_pred = new_model.predict(X_test)
    new_rmse = np.sqrt(mean_squared_error(y_test, y_pred))
    new_r2 = r2_score(y_test, y_pred)
    
    # Step 6: Compare with old model
    print("6. Comparing with previous model...")
    old_model = xgb.XGBRegressor()
    old_model.load_model(old_model_path)
    old_pred = old_model.predict(X_test)
    old_rmse = np.sqrt(mean_squared_error(y_test, old_pred))
    old_r2 = r2_score(y_test, old_pred)
    
    print(f"   Old Model - RMSE: {old_rmse:.2f}, R²: {old_r2:.4f}")
    print(f"   New Model - RMSE: {new_rmse:.2f}, R²: {new_r2:.4f}")
    
    # Step 7: Approve or reject
    if new_r2 >= old_r2 - 0.01:  # Allow 1% degradation
        print("7. ✓ New model approved!")
        new_model.save_model('xgboost_rul_model_v2.json')
        print("   Model saved to xgboost_rul_model_v2.json")
        return new_model, True
    else:
        print("7. ✗ New model rejected (performance degradation)")
        return old_model, False

# Example usage
new_data = pd.read_csv('new_engine_data.csv')
trained_model, success = retrain_model_pipeline(new_data)
```

---

## 🎯 Alert & Notification System

### Example: Maintenance Alert System

```python
class MaintenanceAlertSystem:
    """Generate alerts based on RUL predictions"""
    
    ALERT_LEVELS = {
        'SEVERE': {'color': '#FF0000', 'action': 'IMMEDIATE', 'rul_threshold': 5},
        'HIGH': {'color': '#FF6600', 'action': 'URGENT', 'rul_threshold': 15},
        'MEDIUM': {'color': '#FFFF00', 'action': 'PLANNED', 'rul_threshold': 30},
        'LOW': {'color': '#00FF00', 'action': 'ROUTINE', 'rul_threshold': 100}
    }
    
    @staticmethod
    def get_alert_level(predicted_rul):
        """Determine alert level based on predicted RUL"""
        for level, config in MaintenanceAlertSystem.ALERT_LEVELS.items():
            if predicted_rul < config['rul_threshold']:
                return level, config
        return 'OK', {'action': 'MONITORING'}
    
    @staticmethod
    def generate_alert_message(engine_id, predicted_rul, top_failure_sensors):
        """Generate detailed alert message"""
        alert_level, config = MaintenanceAlertSystem.get_alert_level(predicted_rul)
        
        message = {
            'timestamp': pd.Timestamp.now(),
            'engine_id': engine_id,
            'alert_level': alert_level,
            'recommended_action': config['action'],
            'predicted_rul': predicted_rul,
            'failure_risk_sensors': top_failure_sensors,
            'message': f"""
ALERT: Engine {engine_id} - Level {alert_level}
Predicted RUL: {predicted_rul:.0f} cycles
Action Required: {config['action']}
Critical Sensors: {', '.join(top_failure_sensors)}
            """
        }
        return message

# Example usage
engine_id = 'ENGINE_042'
predicted_rul = 8.5
sensors = ['sensor_2', 'sensor_4', 'sensor_7']

alert = MaintenanceAlertSystem.generate_alert_message(engine_id, predicted_rul, sensors)
print(alert['message'])

# In production, this would send email/SMS/dashboard notification
```

---

## 📈 Feature Importance Tracking

### Example: Track Feature Importance Over Time

```python
def track_feature_importance_evolution(model_versions):
    """
    Track how feature importance changes as model is retrained
    Helps identify if sensor criticality shifts toward new failure modes
    """
    importance_evolution = {}
    
    for version, model in model_versions.items():
        explainer = shap.TreeExplainer(model)
        shap_values = explainer.shap_values(X_test)
        
        mean_abs_shap = np.abs(shap_values).mean(axis=0)
        top_features = np.argsort(mean_abs_shap)[-5:][::-1]
        
        importance_evolution[version] = {
            'top_features': [X_train_ml.columns[i] for i in top_features],
            'importance_scores': mean_abs_shap[top_features]
        }
    
    # Visualize evolution
    print("\n=== FEATURE IMPORTANCE EVOLUTION ===")
    for version, data in importance_evolution.items():
        print(f"\nVersion {version}:")
        for feat, score in zip(data['top_features'], data['importance_scores']):
            print(f"  {feat}: {score:.4f}")

# Example: Track models v1.0, v1.1, v1.2
models_to_track = {
    'v1.0': loaded_model_v1,
    'v1.1': loaded_model_v2,
    'v1.2': loaded_model_v3
}
track_feature_importance_evolution(models_to_track)
```

---

## 🔐 Model Versioning & Audit Trail

### Example: Model Registry with Audit

```python
class ModelRegistry:
    """Maintain audit trail of model versions"""
    
    def __init__(self, registry_file='model_registry.json'):
        self.registry_file = registry_file
        self.models = []
    
    def register_model(self, model, version, performance_metrics, description):
        """Register a new model version with metadata"""
        entry = {
            'version': version,
            'timestamp': pd.Timestamp.now().isoformat(),
            'performance': performance_metrics,
            'description': description,
            'model_path': f'models/xgboost_rul_v{version}.json',
            'approved': False
        }
        self.models.append(entry)
        self._save_registry()
        return entry
    
    def approve_model(self, version):
        """Approve model for production deployment"""
        for model in self.models:
            if model['version'] == version:
                model['approved'] = True
                model['approval_timestamp'] = pd.Timestamp.now().isoformat()
                self._save_registry()
                return f"Model {version} approved for production"
        return f"Model version {version} not found"
    
    def get_production_model(self):
        """Get currently approved production model"""
        approved = [m for m in self.models if m['approved']]
        if approved:
            return approved[-1]
        return None
    
    def _save_registry(self):
        """Persist registry to file"""
        with open(self.registry_file, 'w') as f:
            json.dump(self.models, f, indent=2)

# Example usage
registry = ModelRegistry()

# Register model v2.0
registry.register_model(
    xgb_model,
    version='2.0',
    performance_metrics={'r2': 0.9661, 'rmse': 14.23, 'mae': 10.33},
    description='Improved: added window statistics, 96.61% accuracy'
)

# After validation
registry.approve_model('2.0')
print("Production model:", registry.get_production_model()['version'])
```

---

## 🎓 Transfer Learning Across Datasets

### Example: Transfer Model from FD001 to FD002

```python
def transfer_learning_pipeline(source_model, source_train, target_train, fine_tune=True):
    """
    Transfer learning: Use model trained on FD001 for FD002, etc.
    """
    print("Starting transfer learning...")
    
    # Create features for target dataset
    X_target, y_target = create_ml_features(target_train)
    X_train, X_test, y_train, y_test = train_test_split(X_target, y_target, test_size=0.2)
    
    if not fine_tune:
        # Use source model as-is
        predictions = source_model.predict(X_test)
        rmse = np.sqrt(mean_squared_error(y_test, predictions))
        return source_model, rmse
    
    # Fine-tune on target dataset
    print("Fine-tuning on target dataset...")
    source_model.fit(X_train, y_train, 
                     xgb_model__n_estimators=50,  # Fewer iterations
                     verbose=False)
    
    predictions = source_model.predict(X_test)
    rmse = np.sqrt(mean_squared_error(y_test, predictions))
    r2 = r2_score(y_test, predictions)
    
    print(f"Target dataset performance - RMSE: {rmse:.2f}, R²: {r2:.4f}")
    return source_model, rmse

# Example
fd001_model = xgb.XGBRegressor().load_model('xgboost_rul_model.json')
transfer_model, rmse = transfer_learning_pipeline(
    fd001_model, 
    train_dfs['FD001'],
    train_dfs['FD002'],
    fine_tune=True
)
print(f"✓ Transferred model to FD002 with RMSE: {rmse:.2f}")
```

---

## 📞 Support & Troubleshooting in Production

### Log Template for Production Issues

```python
class ProductionLogger:
    """Log issues and performance for support team"""
    
    @staticmethod
    def log_prediction_issue(engine_id, error, sensor_data=None):
        log_entry = {
            'timestamp': pd.Timestamp.now(),
            'engine_id': engine_id,
            'error_type': type(error).__name__,
            'error_message': str(error),
            'sensor_data_shape': sensor_data.shape if sensor_data is not None else None,
            'resolution': 'Check sensor data format matches training data'
        }
        print(f"[ERROR LOG] {log_entry}")
        # In production: send to logging service
        return log_entry

# Example
try:
    prediction = predict_rul_for_engine(sensor_data)
except Exception as e:
    ProductionLogger.log_prediction_issue('ENGINE_001', e, sensor_data)
```

---

**Production deployment is now ready!** 🚀
