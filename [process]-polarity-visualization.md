## Code: Dual Histogram Visualization

### Purpose
Creates side-by-side histogram plots to visualize the distribution of polarity and subjectivity features from sentiment analysis, providing insights into the emotional characteristics of review text.

### Code Structure
```python
from matplotlib import pyplot as plt

# Create figure with two side-by-side plots
plt.figure(figsize=(12, 5))  # Width x height in inches

# First plot (polarity) - left side
plt.subplot(1, 2, 1)  # 1 row, 2 columns, 1st position
_df_0['polarity'].plot(kind='hist', bins=20, title='Polarity', 
                       color='skyblue', edgecolor='black')
plt.gca().spines[['top', 'right']].set_visible(False)
plt.xlabel('Polarita')
plt.ylabel('Počet recenzí')

# Second plot (subjectivity) - right side
plt.subplot(1, 2, 2)  # 1 row, 2 columns, 2nd position
_df_1['subjectivity'].plot(kind='hist', bins=20, title='Subjectivity', 
                           color='lightgreen', edgecolor='black')
plt.gca().spines[['top', 'right']].set_visible(False)
plt.xlabel('Subjektivita')
plt.ylabel('Počet recenzí')

# Adjust spacing between plots
plt.tight_layout()
plt.show()
```

### Technical Components

#### Figure Configuration
| Parameter | Value | Description |
|-----------|-------|-------------|
| `figsize` | (12, 5) | Total figure dimensions: 12 inches wide, 5 inches tall |
| `subplot` | (1, 2, n) | 1 row, 2 columns layout |

#### Histogram Parameters
| Parameter | Value | Purpose |
|-----------|-------|---------|
| `kind` | 'hist' | Specifies histogram plot type |
| `bins` | 20 | Number of histogram bins for granularity |
| `edgecolor` | 'black' | Bin edge color for clarity |

#### Styling Elements
- **Color scheme**: 'skyblue' for polarity, 'lightgreen' for subjectivity
- **Spine removal**: Eliminates top and right borders for cleaner appearance
- **Labels**: Czech language labels ('Polarita', 'Subjektivita', 'Počet recenzí')

### Data Requirements

#### Input DataFrames
- **`_df_0`**: DataFrame containing 'polarity' column (values: -1 to 1)
- **`_df_1`**: DataFrame containing 'subjectivity' column (values: 0 to 1)

#### Expected Data Types
- **polarity**: Float values representing sentiment direction
- **subjectivity**: Float values representing opinion vs. fact ratio

### Visualization Outputs

#### Polarity Distribution
- **X-axis**: Polarity values from -1 (negative) to +1 (positive)
- **Y-axis**: Count of reviews in each polarity range
- **Interpretation**: Shows sentiment distribution across review corpus

#### Subjectivity Distribution
- **X-axis**: Subjectivity values from 0 (objective) to 1 (subjective)
- **Y-axis**: Count of reviews in each subjectivity range
- **Interpretation**: Reveals balance between factual and opinion-based reviews

### Common Distribution Patterns

#### Polarity Patterns
- **Left-skewed**: More positive reviews (peak near +1)
- **Right-skewed**: More negative reviews (peak near -1)
- **Bimodal**: Polarized opinions (peaks at both extremes)
- **Central**: Neutral sentiment (peak near 0)

#### Subjectivity Patterns
- **Right-skewed**: Mostly opinion-based reviews (peak near 1)
- **Left-skewed**: Mostly factual reviews (peak near 0)
- **Uniform**: Balanced mix of objective and subjective content

### Business Insights

#### From Polarity Distribution
- **Customer satisfaction level**: Right-skewed = generally satisfied
- **Opinion polarization**: Bimodal = love-it-or-hate-it products
- **Neutral responses**: Central peak = lukewarm reception

#### From Subjectivity Distribution
- **Review style**: High subjectivity = emotional, personal reviews
- **Customer engagement**: Low subjectivity = factual, distant feedback
- **Content type**: Distribution shape indicates review authenticity

### Code Limitations

#### DataFrame Dependencies
- Assumes `_df_0` and `_df_1` exist in scope
- No error handling for missing columns
- Manual variable naming suggests data preprocessing context

#### Internationalization
- Czech language labels limit international use
- Hard-coded text prevents easy localization

### Enhancement Recommendations

#### Improved Version
```python
def plot_sentiment_distributions(polarity_data, subjectivity_data, 
                                language='en', figsize=(12, 5)):
    """
    Enhanced version with parameterized inputs and language support
    """
    labels = {
        'en': {'polarity': 'Polarity', 'subjectivity': 'Subjectivity', 
               'count': 'Number of Reviews'},
        'cs': {'polarity': 'Polarita', 'subjectivity': 'Subjektivita', 
               'count': 'Počet recenzí'}
    }
    
    plt.figure(figsize=figsize)
    
    # Polarity plot
    plt.subplot(1, 2, 1)
    polarity_data.plot(kind='hist', bins=20, 
                       title=labels[language]['polarity'],
                       color='skyblue', edgecolor='black')
    plt.gca().spines[['top', 'right']].set_visible(False)
    plt.xlabel(labels[language]['polarity'])
    plt.ylabel(labels[language]['count'])
    
    # Subjectivity plot  
    plt.subplot(1, 2, 2)
    subjectivity_data.plot(kind='hist', bins=20,
                          title=labels[language]['subjectivity'], 
                          color='lightgreen', edgecolor='black')
    plt.gca().spines[['top', 'right']].set_visible(False)
    plt.xlabel(labels[language]['subjectivity'])
    plt.ylabel(labels[language]['count'])
    
    plt.tight_layout()
    plt.show()
```

### Integration Context
- Typically follows `extract_sentiment_features()` function
- Part of exploratory data analysis workflow
- Complements statistical summary with visual insights
- Useful for model validation and feature engineering decisions