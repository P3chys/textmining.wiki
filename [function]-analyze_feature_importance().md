## Function: `analyze_feature_importance()`

### Purpose
Analyzes and displays the most important features from trained machine learning models, helping to understand which words or phrases most strongly influence sentiment classification.

### Syntax
```python
analyze_feature_importance(model, vectorizer, top_n=20)
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `model` | sklearn model | Required | Trained machine learning model (linear or tree-based) |
| `vectorizer` | sklearn vectorizer | Required | Fitted vectorizer (CountVectorizer or TfidfVectorizer) |
| `top_n` | int | 20 | Number of top features to display |

### Supported Model Types

#### Linear Models (with `coef_` attribute)
- LogisticRegression
- LinearSVC
- SGDClassifier
- Ridge/Lasso classifiers

**For Binary Classification:**
- Displays top positive and negative features
- Positive coefficients indicate words associated with positive sentiment
- Negative coefficients indicate words associated with negative sentiment

**For Multi-class Classification:**
- Calculates feature importance as difference between positive and negative class coefficients
- Handles multiple sentiment classes automatically

#### Tree-based Models (with `feature_importances_` attribute)
- RandomForestClassifier
- GradientBoostingClassifier
- XGBoostClassifier
- DecisionTreeClassifier

**Feature Importance:**
- Shows features that contribute most to classification decisions
- Based on information gain or impurity reduction
- All values are positive (no directional interpretation)

### Output Format

#### Linear Models Output:
```
Top Positive Features:
excellent: 0.8234
amazing: 0.7891
fantastic: 0.7456
...

Top Negative Features:
terrible: -0.9123
awful: -0.8567
disappointing: -0.8234
...
```

#### Tree-based Models Output:
```
Top Important Features:
great: 0.0456
good: 0.0389
bad: 0.0234
...
```

### Algorithm Details

1. **Feature Name Extraction**: Uses `vectorizer.get_feature_names_out()` to map indices to words
2. **Linear Model Processing**:
   - For binary: Uses coefficient array directly
   - For multi-class: Calculates difference between positive and negative class coefficients
   - Sorts by coefficient magnitude
3. **Tree Model Processing**:
   - Uses `feature_importances_` attribute directly
   - Sorts by importance value in descending order

### Error Handling
- Function assumes model has either `coef_` or `feature_importances_` attribute
- No explicit error handling for unsupported model types
- Caller responsible for ensuring model-vectorizer compatibility

---

## Function: `nacti_model()`

### Purpose
Czech language function for loading pickled machine learning models and vectorizers from disk storage.

### Syntax
```python
nacti_model(cesta_k_souboru='best_sentiment_model.pkl')
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `cesta_k_souboru` | str | 'best_sentiment_model.pkl' | File path to the .pkl file containing the saved model |

### Returns
- **Success**: Loaded model/vectorizer object
- **Failure**: None

### Error Handling

#### FileNotFoundError
- Triggered when specified file doesn't exist
- Prints Czech error message: "Chyba: Soubor {filename} nebyl nalezen."

#### General Exception
- Catches all other loading errors (corruption, permission issues, etc.)
- Prints Czech error message: "Došlo k chybě při načítání modelu: {error}"

### Success Output
- Prints Czech confirmation: "Model byl úspěšně načten ze souboru: {filename}"

### Dependencies
```python
import pickle
```

### File Format Requirements
- Must be a valid pickle file (.pkl)
- Should contain a single serialized object (model or vectorizer)
- Compatible with Python pickle protocol

---

## Usage Example

### Complete Feature Analysis Workflow
```python
# Load saved model and vectorizer
best_model = nacti_model(cesta_k_souboru='best_sentiment_model.pkl')
best_vectorizer = nacti_model(cesta_k_souboru='best_vectorizer.pkl')

# Analyze feature importance
if best_model and best_vectorizer:
    analyze_feature_importance(best_model, best_vectorizer, top_n=30)
else:
    print("Error: Could not load model or vectorizer")
```

### Expected Output Flow
```
Model byl úspěšně načten ze souboru: best_sentiment_model.pkl
Model byl úspěšně načten ze souboru: best_vectorizer.pkl

Top Positive Features:
excellent: 0.8234
amazing: 0.7891
love: 0.7456
...

Top Negative Features:
terrible: -0.9123
awful: -0.8567
hate: -0.8234
...
```

### Integration Notes
- **Model Persistence**: Assumes models were saved using `pickle.dump()`
- **Vectorizer Compatibility**: Vectorizer must be the same one used during model training
- **Multilingual**: `nacti_model()` uses Czech language for user feedback
- **Analysis Ready**: Output from `analyze_feature_importance()` is immediately interpretable for business insights

### Business Applications
- **Model Interpretation**: Understand which words drive sentiment predictions
- **Feature Engineering**: Identify important terms for vocabulary refinement
- **Model Validation**: Verify that important features align with domain knowledge
- **Bias Detection**: Check for unexpected or biased feature importance patterns