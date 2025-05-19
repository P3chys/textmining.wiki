### Function: `get_class_specific_features()`

#### Purpose
Identifies most characteristic features for each class/category.

#### Syntax
```python
get_class_specific_features(df, feature_names, vectorizer, class_column,
                           class_values, top_n=20)
```

#### Returns
- **Dict**: Maps class values to lists of (feature, count) tuples

---

