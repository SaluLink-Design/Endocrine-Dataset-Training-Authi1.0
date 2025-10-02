# Authi 1.0: Endocrine & Metabolic Disorders Treatment Mapping AI

Authi 1.0 is an AI model designed to map medical conditions in the Endocrine & Metabolic Disorders dataset to their corresponding diagnostic and ongoing management treatment baskets, ensuring structured treatment information aligned with Prescribed Minimum Benefits (PMB).

## Overview

The model processes two main datasets:

- **Conditions File**: Lists endocrine and metabolic disorders with their ICD codes
- **Treatment File**: Specifies diagnostic and ongoing management baskets for each condition

## Features

- **Condition-Treatment Mapping**: Links each condition to its diagnostic and ongoing management baskets
- **Structured Data Retrieval**: Presents procedures, codes, and coverage numbers clearly separated
- **Query Interface**: User-friendly interface for retrieving treatment information
- **PMB Compliance**: Ensures consistency with Prescribed Minimum Benefits standards

## Available Conditions

The model currently supports the following conditions:

- Addison's Disease
- Diabetes Insipidus
- Diabetes Mellitus Type 1
- Diabetes Mellitus Type 2
- Hypothyroidism

## Installation

1. Ensure you have Python 3.6+ installed
2. Install required dependencies:

   ```bash
   pip install pandas
   ```

## Usage

### Training the Model

To train the model with your data:

```bash
python3 authi_model.py
```

This will:

- Load the condition and treatment CSV files
- Process and map the data
- Save the trained model to `authi_model.json`

### Query Interface

#### Command Line Interface

```bash
# Query a specific condition
python3 authi_interface.py query "addison's disease"

# Get only diagnostic basket
python3 authi_interface.py diagnostic "diabetes mellitus type 1"

# Get only ongoing management basket
python3 authi_interface.py ongoing "hypothyroidism"

# List all available conditions
python3 authi_interface.py list

# Show model information
python3 authi_interface.py info

# Start interactive mode
python3 authi_interface.py interactive
```

#### Interactive Mode

Start interactive mode for a more user-friendly experience:

```bash
python3 authi_interface.py interactive
```

Available commands in interactive mode:

- `query <condition>` - Get full treatment information
- `diagnostic <condition>` - Get only diagnostic basket
- `ongoing <condition>` - Get only ongoing management basket
- `list` - List all available conditions
- `search <term>` - Search for conditions
- `info` - Show model information
- `help` - Show help message
- `quit` - Exit

### Programmatic Usage

```python
from authi_model import AuthiModel

# Initialize and load model
model = AuthiModel()
model.load_model("authi_model.json")

# Query a condition
result = model.query_condition("addison's disease")
print(result)

# Get specific baskets
diagnostic = model.get_diagnostic_basket("diabetes mellitus type 1")
ongoing = model.get_ongoing_management_basket("hypothyroidism")

# List all conditions
conditions = model.list_conditions()
print(conditions)
```

## Data Structure

### Treatment Baskets

Each condition has two treatment baskets:

#### Diagnostic Basket

Contains procedures and tests necessary for confirming diagnosis:

- Procedure/Test Description
- Procedure/Test Code
- Number of times covered

#### Ongoing Management Basket

Contains procedures and tests required for long-term monitoring:

- Procedure/Test Description
- Procedure/Test Code
- Number of times covered
- Specialist coverage (where applicable)

### Example Output

```
=== ADDISON'S DISEASE ===

ICD Codes: E27.1

DIAGNOSTIC BASKET:
  • U & E only (Code: 4171) - Coverage: 1 times
  • Creatinine (Code: 4032 or 4221 or 4223) - Coverage: 1 times
  • Cortisol level (Code: 4499) - Coverage: 1 times
  • ACTH stimulation testing (Code: 4523) - Coverage: 1 times

ONGOING MANAGEMENT BASKET:
  • U & E only (Code: 4171) - Coverage: 3 times, Specialist coverage: 1
  • Creatinine (Code: 4032 or 4221 or 4223) - Coverage: 3 times
```

## Model Statistics

The trained model contains:

- **5 Conditions** mapped
- **34 Diagnostic Items** across all conditions
- **42 Ongoing Management Items** across all conditions

## Files

- `authi_model.py` - Core model implementation
- `authi_interface.py` - User interface and query system
- `authi_model.json` - Trained model data (generated after training)
- `Endocrine & Metabolic Disorders.csv` - Condition data
- `Endocrine & Metabolic Disorders Treatment.csv` - Treatment data

## Technical Details

### Data Processing

- Handles multi-line CSV cells with proper quoting
- Normalizes different apostrophe characters for consistent matching
- Maps conditions to their corresponding treatment baskets

### Matching Logic

- Exact case-insensitive matching
- Partial matching for flexible queries
- Unicode character normalization for consistent results

### Error Handling

- Graceful handling of missing data
- Clear error messages for invalid queries
- Logging for debugging and monitoring

## Future Enhancements

- Support for additional condition types
- Enhanced search capabilities
- API interface for integration
- Machine learning improvements for better matching
- Support for additional data formats

## License

This project is designed for medical information mapping and should be used in accordance with healthcare data privacy regulations.

## Support

For issues or questions, please refer to the code documentation or contact the development team.
