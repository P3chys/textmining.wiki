## Function: `preprocess_dataframe()`

### Purpose
Applies the complete text preprocessing pipeline to an entire DataFrame column, efficiently processing multiple reviews at once while preserving the original data structure.

### Syntax
```python
preprocess_dataframe(df, text_column='review_body', new_column='processed_text',
                    remove_stops=True, stem=False, lemmatize=True,
                    extra_stopwords=None, keep_sentiment_words=True)
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `df` | pandas.DataFrame | Required | DataFrame containing review data |
| `text_column` | str | 'review_body' | Name of column containing raw text to process |
| `new_column` | str | 'processed_text' | Name for new column storing processed tokens |
| `remove_stops` | bool | True | Whether to remove stopwords |
| `stem` | bool | False | Whether to apply stemming |
| `lemmatize` | bool | True | Whether to apply lemmatization |
| `extra_stopwords` | list/set or None | None | Additional custom stopwords |
| `keep_sentiment_words` | bool | True | Whether to preserve sentiment-bearing stopwords |

### Returns
- **Type**: pandas.DataFrame
- **Content**: Copy of original DataFrame with two new columns:
  - `new_column`: List of processed tokens for each review
  - `'processed_text_string'`: Space-joined string version of tokens

### Processing Workflow

1. **DataFrame Duplication**: Creates copy to preserve original data
2. **Batch Processing**: Applies `preprocess_text()` to each row via `.apply()`
3. **Token Storage**: Stores processed tokens as lists in new column
4. **String Conversion**: Creates readable string version for easy inspection

### Data Structure Output

**Original DataFrame:**
```
| review_id | review_body                  | star_rating |
|-----------|------------------------------|-------------|
| 1         | "This product is amazing!"   | 5           |
| 2         | "Not worth the money"        | 2           |
```

**After Processing:**
```
| review_id | review_body              | star_rating | processed_text           | processed_text_string        |
|-----------|--------------------------|-------------|--------------------------|------------------------------|
| 1         | "This product is amazing!" | 5           | ['product', 'amazing']   | "product amazing"            |
| 2         | "Not worth the money"      | 2           | ['not', 'worth', 'money'] | "not worth money"           |
```

### Usage Examples

```python
# Basic usage on standard column
df_processed = preprocess_dataframe(df)

# Custom column names
df_processed = preprocess_dataframe(
    df, 
    text_column='review_headline', 
    new_column='processed_headline'
)

# Domain-specific preprocessing
ecommerce_stops = ['amazon', 'product', 'item', 'seller', 'purchase']
df_processed = preprocess_dataframe(
    df,
    extra_stopwords=ecommerce_stops,
    keep_sentiment_words=True
)

# Speed-optimized processing
df_processed = preprocess_dataframe(
    df,
    stem=True,
    lemmatize=False,
    remove_stops=True
)

# Minimal preprocessing for special analysis
df_processed = preprocess_dataframe(
    df,
    remove_stops=False,
    lemmatize=False,
    new_column='minimal_processed'
)
```

### Memory and Performance Considerations

**Memory Usage:**
- Creates full copy of DataFrame
- Stores both token lists and string versions
- Memory requirements: ~3x original DataFrame size

**Processing Time:**
- Linear with DataFrame size
- Each row processed independently
- Time complexity: O(n) where n = number of rows

**Optimization Strategies:**
```python
# Process in chunks for large datasets
def process_large_dataframe(df, chunk_size=1000):
    processed_chunks = []
    for i in range(0, len(df), chunk_size):
        chunk = df.iloc[i:i+chunk_size]
        processed_chunk = preprocess_dataframe(chunk)
        processed_chunks.append(processed_chunk)
    return pd.concat(processed_chunks, ignore_index=True)
```

### Error Handling and Robustness

**Input Validation:**
- Handles missing values in text column gracefully
- Converts input to DataFrame format automatically
- Preserves non-text columns unchanged

**Processing Errors:**
- Individual row failures don't crash entire operation
- Invalid text entries return empty token lists
- Maintains DataFrame structure integrity

### Quality Assurance Features

**Preview Functionality:**
```python
# Check preprocessing results
df_sample = df.head(5)
processed_sample = preprocess_dataframe(df_sample)
print(processed_sample[['review_body', 'processed_text_string']])
```

**Validation Methods:**
```python
# Verify processing worked correctly
def validate_preprocessing(df_processed, original_col, processed_col):
    # Check for empty processed texts
    empty_count = df_processed[processed_col].apply(len).eq(0).sum()
    print(f"Empty processed texts: {empty_count}")
    
    # Show sample transformations
    sample = df_processed[[original_col, 'processed_text_string']].head()
    print(sample.to_string())
```

### Integration with Analysis Pipeline

**Common Next Steps:**
```python
# 1. Text analysis
df_processed = preprocess_dataframe(df)

# 2. Feature extraction for ML
from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer()
features = vectorizer.fit_transform(df_processed['processed_text_string'])

# 3. Sentiment analysis
df_processed['sentiment'] = df_processed['processed_text'].apply(sentiment_analyzer)

# 4. Topic modeling
df_processed['topic'] = df_processed['processed_text'].apply(topic_classifier)
```

### Prerequisites
- All requirements from `preprocess_text()` function
- pandas library for DataFrame operations
- Sufficient memory for DataFrame duplication

### Best Practices

**Column Naming:**
- Use descriptive names for processed columns
- Include processing parameters in column names for tracking
- Example: `'processed_text_lemma_no_stops'`

**Parameter Documentation:**
```python
# Document preprocessing parameters used
processing_params = {
    'remove_stops': True,
    'stem': False,
    'lemmatize': True,
    'extra_stopwords': ['amazon', 'product'],
    'keep_sentiment_words': True
}

# Store in DataFrame metadata or separate file for reproducibility
```

---

# Feature Engineering Functions

## Function: `create_binary_sentiment()`

### Purpose
Creates binary sentiment labels from numerical star ratings, converting continuous rating values into categorical sentiment classes for classification tasks.

### Syntax
```python
create_binary_sentiment(df, rating_column='star_rating', threshold_positive=4, threshold_negative=2)
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `df` | pandas.DataFrame | Required | DataFrame containing review data with star ratings |
| `rating_column` | str | 'star_rating' | Name of column containing numerical ratings |
| `threshold_positive` | int | 4 | Minimum rating (inclusive) for positive sentiment |
| `threshold_negative` | int | 2 | Maximum rating (inclusive) for negative sentiment |

### Returns
- **Type**: pandas.DataFrame
- **Content**: Copy of input DataFrame with additional 'sentiment' column

### Classification Logic

The function creates three sentiment categories based on rating thresholds:

**Default Thresholds (1-5 star scale):**
- **Positive**: Ratings ≥ 4 (4-5 stars)
- **Negative**: Ratings ≤ 2 (1-2 stars)  
- **Neutral**: Ratings = 3 (3 stars)

**Sentiment Mapping:**
```python
# Rating → Sentiment
1 star  → 'negative'
2 stars → 'negative'
3 stars → 'neutral'
4 stars → 'positive'
5 stars → 'positive'
```

### Required Import
```python
import numpy as np
```

### Implementation Details

Uses `numpy.select()` for efficient conditional assignment:
1. **Condition Evaluation**: Checks rating thresholds sequentially
2. **Label Assignment**: Applies corresponding sentiment labels
3. **Default Handling**: Assigns 'neutral' to ratings between thresholds

### Usage Examples

```python
# Basic usage with default thresholds
df_with_sentiment = create_binary_sentiment(df)

# Custom thresholds for different rating scales
# Example: 1-10 scale
df_10_scale = create_binary_sentiment(
    df, 
    threshold_positive=7,  # 7-10 = positive
    threshold_negative=4   # 1-4 = negative
)

# Strict positive/negative classification (no neutral)
df_strict = create_binary_sentiment(
    df,
    threshold_positive=4,  # 4-5 = positive
    threshold_negative=3   # 1-3 = negative
)

# Conservative classification (only extreme ratings)
df_conservative = create_binary_sentiment(
    df,
    threshold_positive=5,  # Only 5 = positive
    threshold_negative=1   # Only 1 = negative
)

# Custom rating column
df_headline_sentiment = create_binary_sentiment(
    df,
    rating_column='headline_rating',
    threshold_positive=4,
    threshold_negative=2
)
```

### Data Validation and Quality

**Input Validation:**
```python
# Check rating distribution before processing
print(df['star_rating'].value_counts().sort_index())

# Validate rating range
assert df['star_rating'].min() >= 1
assert df['star_rating'].max() <= 5
```

**Output Analysis:**
```python
# Examine sentiment distribution
sentiment_dist = df_with_sentiment['sentiment'].value_counts()
print(sentiment_dist)
print(f"Positive: {sentiment_dist['positive']}")
print(f"Negative: {sentiment_dist['negative']}")
print(f"Neutral: {sentiment_dist['neutral']}")
```

### Handling Edge Cases

**Missing Ratings:**
```python
# Handle missing ratings before sentiment creation
df_clean = df.dropna(subset=['star_rating'])
df_with_sentiment = create_binary_sentiment(df_clean)
```

**Non-Standard Rating Scales:**
```python
# Convert 0-10 scale to 1-5 scale
df['star_rating_normalized'] = (df['rating_0_10'] / 2) + 0.5
df_with_sentiment = create_binary_sentiment(df)
```

### Business Logic Considerations

**Threshold Selection Strategy:**

**Conservative Approach (Default):**
- Positive: 4-5 stars (clearly satisfied)
- Negative: 1-2 stars (clearly dissatisfied)
- Neutral: 3 stars (ambiguous)

**Aggressive Approach:**
- Positive: 4-5 stars
- Negative: 1-3 stars (treat neutral as negative)
- No neutral category

**Ultra-Conservative Approach:**
- Positive: 5 stars only (only highly satisfied)
- Negative: 1-2 stars (clearly dissatisfied)
- Neutral: 3-4 stars (everything else)

### Integration with Machine Learning

**Preparing for Classification:**
```python
# Create sentiment labels
df_sentiment = create_binary_sentiment(df)

# Filter for binary classification (remove neutral)
df_binary = df_sentiment[df_sentiment['sentiment'] != 'neutral']

# Encode labels for ML algorithms
from sklearn.preprocessing import LabelEncoder
le = LabelEncoder()
df_binary['sentiment_encoded'] = le.fit_transform(df_binary['sentiment'])
# Result: 'positive' → 1, 'negative' → 0
```

**Multi-class Classification:**
```python
# Keep all three categories
X = df_sentiment['processed_text_string']
y = df_sentiment['sentiment']
# Use with algorithms that support multi-class classification
```

### Evaluation and Validation

**Sentiment Distribution Analysis:**
```python
def analyze_sentiment_distribution(df):
    # Overall distribution
    overall = df['sentiment'].value_counts(normalize=True)
    
    # Distribution by rating
    by_rating = df.groupby('star_rating')['sentiment'].value_counts(normalize=True)
    
    return overall, by_rating

# Usage
overall_dist, rating_dist = analyze_sentiment_distribution(df_with_sentiment)
```

**Threshold Sensitivity Analysis:**
```python
def threshold_sensitivity_analysis(df, rating_col='star_rating'):
    results = []
    
    for pos_thresh in [3, 4, 5]:
        for neg_thresh in [1, 2, 3]:
            if pos_thresh <= neg_thresh:
                continue
            
            df_temp = create_binary_sentiment(df, rating_col, pos_thresh, neg_thresh)
            dist = df_temp['sentiment'].value_counts(normalize=True)
            
            results.append({
                'pos_threshold': pos_thresh,
                'neg_threshold': neg_thresh,
                'positive_pct': dist.get('positive', 0),
                'negative_pct': dist.get('negative', 0),
                'neutral_pct': dist.get('neutral', 0)
            })
    
    return pd.DataFrame(results)
```

### Common Use Cases

**Sentiment Analysis Training:**
- Use as ground truth labels for supervised learning
- Train models to predict sentiment from text

**Business Metrics:**
- Calculate customer satisfaction percentages
- Track sentiment trends over time
- Compare sentiment across product categories

**Data Filtering:**
- Focus analysis on clearly positive/negative reviews
- Exclude ambiguous neutral ratings from certain analyses

**A/B Testing:**
- Compare sentiment distributions between different groups
- Measure impact of changes on customer satisfaction