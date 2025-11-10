# 🚀 Quick Start Guide - GeoSense

Get your ML-powered urban zone classifier up and running in 5 minutes!

---

## ⚡ Fast Track

### Step 1: Open the Notebook

```bash
# Open VS Code and navigate to:
t:\katathon_proj\k_means.ipynb
```

### Step 2: Run All Cells

Press `Ctrl+Shift+P` → "Run All Cells"

That's it! The notebook will:

1. ✅ Fetch POI data from TomTom
2. ✅ Collect traffic information
3. ✅ Train the Random Forest model
4. ✅ Generate visualizations
5. ✅ Save trained models
6. ✅ Create interactive map

---

## 📊 What You'll Get

### Outputs

- 📈 **Feature importance charts**
- 🎯 **Confusion matrix**
- 🗺️ **Interactive map** (`ml_zones_map.html`)
- 🤖 **Trained model** (`zone_classifier_rf.pkl`)
- 📊 **Performance metrics**
- 🔍 **Cluster visualizations**

### Model Files

```
zone_classifier_rf.pkl    # Main Random Forest model
feature_scaler.pkl         # Feature standardization
kmeans_model.pkl          # K-Means clustering model
feature_columns.pkl       # Column names reference
```

---

## 🎯 Predict New Locations

### Quick Prediction

```python
# Copy this cell to the bottom of k_means.ipynb

# Predict zone for Mumbai Bandra
result = predict_zone_type(
    lat=19.0596,
    lon=72.8295,
    area_name="Bandra Mumbai"
)

print(f"Zone Type: {result['prediction']}")
print(f"Confidence: {max(result['probabilities'].values()):.1%}")
```

### Batch Predictions

```python
# Analyze multiple areas
new_locations = [
    {"name": "Delhi Connaught Place", "lat": 28.6304, "lon": 77.2177},
    {"name": "Bangalore Indiranagar", "lat": 12.9716, "lon": 77.6412},
    {"name": "Chennai T Nagar", "lat": 13.0418, "lon": 80.2341},
]

results = []
for loc in new_locations:
    result = predict_zone_type(loc['lat'], loc['lon'], loc['name'])
    results.append(result)
```

---

## 🗺️ View Your Maps

### Open Interactive Maps

```bash
# DBSCAN clustering results
start zones_map.html

# ML predictions with confidence scores
start ml_zones_map.html
```

### Map Features

- 🔵 **Blue markers**: Office zones
- 🟢 **Green markers**: Residential zones
- 🔴 **Red markers**: Leisure zones
- 📍 **Click markers**: See detailed statistics
- 🗺️ **Hover**: Quick zone info

---

## 🔄 Retrain with Your Data

### Add New Training Areas

```python
# Edit this in k_means.ipynb, cell 3

TRAINING_AREAS = [
    # Add your areas here
    {"name": "Your Area", "lat": 12.34, "lon": 56.78, "expected_type": "Office"},
    {"name": "Another Area", "lat": 23.45, "lon": 67.89, "expected_type": "Leisure"},
]
```

### Adjust Parameters

```python
# Cell 3: Change search radius
SEARCH_RADIUS_METERS = 2000  # 2 km instead of 1 km

# Cell 9: Random Forest hyperparameters
rf_model = RandomForestClassifier(
    n_estimators=200,      # More trees
    max_depth=15,          # Deeper trees
    random_state=42
)
```

---

## 🐛 Troubleshooting

### Problem: API Rate Limit

**Solution**: Add delays between requests

```python
import time
time.sleep(1)  # Wait 1 second between API calls
```

### Problem: Not Enough Data

**Solution**: Increase search radius or add more areas

```python
SEARCH_RADIUS_METERS = 3000  # 3 km
```

### Problem: Low Accuracy

**Solution**:

1. Add more diverse training areas (10+)
2. Check if areas are correctly labeled
3. Increase model complexity

### Problem: Missing Packages

**Solution**: Install dependencies

```bash
pip install -r requirements.txt
```

---

## 📖 Understanding the Output

### Classification Report

```
              precision    recall  f1-score   support
Office            0.85      0.90      0.87        10
Residential       0.80      0.75      0.77         8
Leisure           0.90      0.85      0.87        12
```

- **Precision**: How many predicted zones were correct?
- **Recall**: How many actual zones were found?
- **F1-score**: Balance between precision and recall

### Feature Importance

```
office_ratio       0.28  ← Most important
leisure_count      0.22
traffic_ratio      0.18
diversity_score    0.12
```

Higher values = more important for predictions

### Confidence Scores

```
Office: 75%        ← Model is 75% confident
Residential: 15%
Leisure: 10%
```

---

## 🎨 Customize Visualizations

### Change Map Colors

```python
# In the map creation cell
zone_colors = {
    'Office': 'purple',      # Change to purple
    'Residential': 'orange', # Change to orange
    'Leisure': 'yellow'      # Change to yellow
}
```

### Adjust Marker Size

```python
folium.CircleMarker(
    radius=20,  # Larger markers
    ...
)
```

### Add Custom Popup Info

```python
popup_html = f"""
    <h4>{row['area_name']}</h4>
    <b>Custom Field:</b> {custom_value}<br>
    <!-- Add your custom HTML here -->
"""
```

---

## 💾 Export Results

### Save Predictions to CSV

```python
# At the end of k_means.ipynb
df_features.to_csv('zone_predictions.csv', index=False)
print("✅ Saved to zone_predictions.csv")
```

### Export to Excel

```python
df_features.to_excel('zone_predictions.xlsx', index=False)
```

### Generate Report

```python
with open('zone_report.txt', 'w') as f:
    f.write(f"Zone Classification Report\n")
    f.write(f"=" * 50 + "\n\n")
    f.write(f"Total Areas Analyzed: {len(df_features)}\n")
    f.write(f"Model Accuracy: {accuracy:.1%}\n\n")
    f.write(summary_df.to_string())
```

---

## 🔧 Advanced Usage

### Load Pre-trained Model

```python
import pickle

# Load saved model
with open('zone_classifier_rf.pkl', 'rb') as f:
    model = pickle.load(f)

with open('feature_scaler.pkl', 'rb') as f:
    scaler = pickle.load(f)

# Use it immediately
prediction = model.predict(scaler.transform(new_features))
```

### Ensemble Predictions

```python
from sklearn.ensemble import GradientBoostingClassifier

# Train multiple models
rf_model = RandomForestClassifier().fit(X_train, y_train)
gb_model = GradientBoostingClassifier().fit(X_train, y_train)

# Combine predictions (voting)
rf_pred = rf_model.predict_proba(X_test)
gb_pred = gb_model.predict_proba(X_test)
ensemble_pred = (rf_pred + gb_pred) / 2
```

### Add New Features

```python
# In extract_features_from_pois function
features.update({
    'weekend_traffic': get_weekend_traffic(lat, lon),
    'nearby_stations': count_transit_stations(lat, lon),
    'average_price': get_average_property_price(lat, lon),
})
```

---

## 📱 Create a Simple Web API

### Flask Example

```python
# Save as app.py
from flask import Flask, request, jsonify
import pickle

app = Flask(__name__)

# Load model
with open('zone_classifier_rf.pkl', 'rb') as f:
    model = pickle.load(f)

@app.route('/predict', methods=['POST'])
def predict():
    data = request.json
    lat = data['lat']
    lon = data['lon']

    result = predict_zone_type(lat, lon)
    return jsonify(result)

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

### Test API

```bash
curl -X POST http://localhost:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"lat": 18.5204, "lon": 73.8567}'
```

---

## 🎓 Learning Resources

### Understanding Random Forest

- Each "tree" makes a prediction
- Forest = many trees voting together
- More trees = more stable predictions
- But also slower training

### Understanding K-Means

- Finds K groups (clusters) in data
- Groups similar areas together
- "k" = number of groups to find
- Use elbow method to find best k

### Understanding Features

- **Counts**: Raw numbers (office_count)
- **Ratios**: Proportions (office_ratio)
- **Scores**: Calculated metrics (diversity_score)
- **All normalized**: Scaled to similar ranges

---

## ⏱️ Performance Tips

### Speed Up Training

```python
# Use fewer estimators
n_estimators=50  # Instead of 100

# Use fewer features
feature_columns = ['office_ratio', 'leisure_ratio', 'traffic_ratio']

# Use smaller radius
SEARCH_RADIUS_METERS = 500  # 500m instead of 1km
```

### Reduce API Calls

```python
# Cache results
import json

# Save POI data
with open('poi_cache.json', 'w') as f:
    json.dump(pois.to_dict(), f)

# Load cached data
with open('poi_cache.json', 'r') as f:
    pois = pd.DataFrame(json.load(f))
```

---

## 🎉 Success Checklist

- [ ] All cells executed without errors
- [ ] Map files generated (zones_map.html, ml_zones_map.html)
- [ ] Model files saved (.pkl files)
- [ ] Classification report shows >70% accuracy
- [ ] Can predict new locations successfully
- [ ] Visualizations display correctly

---

## 🆘 Get Help

### Check Logs

Look for error messages in cell outputs:

- ❌ Red errors = Something went wrong
- ⚠️ Warnings = Usually okay, but check anyway
- ✅ Green checkmarks = Success!

### Common Issues

1. **No POIs found**: Increase search radius
2. **Traffic data unavailable**: Normal for some locations
3. **Low model accuracy**: Need more training data
4. **API errors**: Check API key and rate limits

### Debug Mode

```python
# Add at the top of cells
import logging
logging.basicConfig(level=logging.DEBUG)
```

---

## 🎯 Next Steps

1. ✅ **Run the notebook** and verify all outputs
2. 📊 **Analyze your own areas** with the prediction function
3. 🗺️ **Explore the interactive maps** to understand patterns
4. 🔧 **Customize parameters** to improve accuracy
5. 🚀 **Build something cool** with the trained model!

---

**🎊 You're ready to go! Open `k_means.ipynb` and start exploring!**
