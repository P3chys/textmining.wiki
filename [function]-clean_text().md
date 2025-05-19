## Function: `clean_text()`

### Purpose
Preprocesses raw text data by removing unwanted elements and standardizing format for text mining analysis.

### Syntax
```python
clean_text(text)
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `text` | str or any | Required | Raw text string to be cleaned |

### Returns
- **Type**: str
- **Content**: Cleaned and standardized text string, or empty string if input is not a string

### Text Processing Operations

1. **Type Validation**: Returns empty string for non-string inputs
2. **Case Normalization**: Converts all text to lowercase using `.lower()`
3. **HTML Tag Removal**: Uses regex `r'<.*?>'` to remove HTML/XML tags
4. **URL Removal**: Uses regex `r'http\S+|www\S+|https\S+` to remove web links
5. **Character Filtering**: Uses regex `r'[^a-zA-Z\']` to keep only:
   - Letters (a-z, A-Z)
   - Apostrophes (for contractions like "don't", "it's")
   - Removes numbers, punctuation, special characters
6. **Whitespace Normalization**: Uses regex `r'\s+'` to replace multiple spaces with single space, then strips leading/trailing whitespace

### Required Import
```python
import re  # Regular expressions module
```

### Character Preservation Logic
- **Kept**: Letters and apostrophes only
- **Removed**: Numbers, punctuation (except apostrophes), special symbols, emojis
- **Why apostrophes?**: Preserves contractions which are important for sentiment analysis

### Usage Examples
```python
# Basic cleaning
raw_text = "This product is AMAZING!!! <br>Check it out: https://example.com"
cleaned = clean_text(raw_text)
# Result: "this product is amazing check it out"

# Handling contractions
contracted_text = "I don't think it's worth the price... Really!"
cleaned = clean_text(contracted_text)
# Result: "i don't think it's worth the price really"

# Non-string input handling
not_a_string = None
cleaned = clean_text(not_a_string)
# Result: ""

# Applying to DataFrame column
df['clean_review_body'] = df['review_body'].apply(clean_text)
```

### Common Use Cases
- **Preprocessing for sentiment analysis**
- **Preparing text for tokenization**
- **Standardizing review text before feature extraction**
- **Cleaning data before topic modeling**

---