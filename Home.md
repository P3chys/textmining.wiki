# Technical Documentation - Data Loading Function

## Function: `load_data()`

### Purpose
Loads Amazon reviews dataset from a CSV file with tab-separated values and performs initial data cleaning.

### Syntax
```python
load_data(file_path, sample_size=None)
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `file_path` | str | Required | Path to the CSV file containing Amazon reviews data |
| `sample_size` | int or None | None | Number of rows to randomly sample from the dataset. If None, loads entire dataset |

### Returns
- **Type**: pandas.DataFrame
- **Content**: Cleaned dataset with 15 columns and processed star ratings

### Column Structure
The function expects data with these 15 columns (tab-separated):
1. `marketplace` - Amazon marketplace identifier
2. `customer_id` - Unique customer identifier  
3. `review_id` - Unique review identifier
4. `product_id` - Product identifier
5. `product_parent` - Parent product identifier
6. `product_title` - Product name/title
7. `product_category` - Product category
8. `star_rating` - Rating (1-5 stars)
9. `helpful_votes` - Number of helpful votes
10. `total_votes` - Total votes received
11. `vine` - Vine program participation flag
12. `verified_purchase` - Purchase verification status
13. `review_headline` - Review title/headline
14. `review_body` - Full review text
15. `review_date` - Date of review

### Data Cleaning Operations
1. **Rating Conversion**: Converts `star_rating` to numeric format using `pd.to_numeric()` with `errors='coerce'`
2. **Missing Data Handling**: Drops rows where star rating conversion failed (NaN values)
3. **Type Casting**: Converts cleaned star ratings to integer type
4. **Sampling**: If `sample_size` specified, randomly samples data with `random_state=42` for reproducibility

### Error Handling
- Non-numeric values in `star_rating` column are converted to NaN, then rows are dropped
- Missing or malformed ratings are automatically removed from dataset

### Usage Example
```python
# Load entire dataset
full_data = load_data('amazon_reviews.csv')

# Load sample of 10,000 reviews
sample_data = load_data('amazon_reviews.csv', sample_size=10000)
```

---

## Function: `explore_data()`

### Purpose
Performs comprehensive exploratory data analysis on Amazon reviews dataset and calculates key statistics for initial understanding.

### Syntax
```python
explore_data(df)
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `df` | pandas.DataFrame | Required | DataFrame containing Amazon reviews data (output from `load_data()`) |

### Returns
- **Type**: dict
- **Content**: Dictionary containing various exploratory statistics and metrics

### Return Dictionary Keys

| Key | Type | Description |
|-----|------|-------------|
| `'shape'` | tuple | Dataset dimensions (rows, columns) |
| `'missing_values'` | pandas.Series | Count of missing values per column |
| `'review_length_stats'` | pandas.Series | Descriptive statistics of review length in words |
| `'verified_purchase_dist'` | pandas.Series | Distribution of verified vs unverified purchases |

### Data Processing Operations
1. **Shape Analysis**: Determines dataset size (rows × columns)
2. **Missing Value Detection**: Counts null/NaN values in each column
3. **Text Length Calculation**: 
   - Creates new column `review_length` 
   - Counts words in each review using `len(str(x).split())`
   - Generates descriptive statistics (mean, std, min, max, quartiles)
4. **Purchase Verification Analysis**: Counts verified vs unverified purchase reviews

### Side Effects
- **Modifies DataFrame**: Adds `review_length` column to input DataFrame
- This column persists after function execution

### Statistical Output Details
- **review_length_stats**: Includes count, mean, std, min, 25%, 50%, 75%, max
- **verified_purchase_dist**: Shows counts for 'Y' (verified) and 'N' (unverified)

### Usage Example
```python
# Load and explore data
df = load_data('amazon_reviews.csv', sample_size=5000)
exploration_results = explore_data(df)

# Access specific statistics
print(f"Dataset shape: {exploration_results['shape']}")
print(f"Average review length: {exploration_results['review_length_stats']['mean']:.2f} words")
print(f"Missing values:\n{exploration_results['missing_values']}")
```