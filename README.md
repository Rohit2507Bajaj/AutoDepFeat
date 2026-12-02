# AutoDepFeat

**A Deterministic Finite Automata-Based Software Framework for Behavioural Feature Extraction in Student Depression Prediction**

## 1. Overview

AutoDepFeat is a Python-based software framework that applies Deterministic Finite Automata (DFA) to behavioural feature engineering. The software processes structured student records, identifies predefined behavioural triggers, generates deterministic state sequences, and extracts additional attributes for machine learning experiments.

The framework supports transparent, rule-based feature generation and reproducible data processing.

## 2. Main Features

- Behavioural trigger extraction using predefined conditions.
- DFA-based state transition processing.
- Generation of state paths and numerical features.
- Configurable DFA states and transition rules.
- Output consistency and reproducibility checks.
- Export of enhanced datasets in CSV format.

## 3. Behavioural Attributes

AutoDepFeat processes the following attributes:

- Academic Pressure
- Work Pressure
- Financial Stress
- Study Satisfaction
- Sleep Duration

These variables generate behavioural triggers according to predefined computational rules.

## 4. DFA State Model

The framework defines five conceptual states:

1. Normal (initial state)
2. Stressed
3. Depressed
4. Severe Depressed
5. Recovering

The currently evaluated dataset activates primarily the Normal and Stressed states. The remaining states require additional behavioural triggers.

The generated state sequences represent rule-based computational processing rather than actual longitudinal changes in psychological condition.

## 5. DFA-Derived Features

The software generates nine additional columns:

| Feature | Description |
|---|---|
| `DFA_Triggers` | Extracted behavioural triggers |
| `DFA_Trigger_Count` | Number of identified triggers |
| `DFA_State_Path` | Sequence of DFA states |
| `DFA_Final_State` | Final state after processing |
| `DFA_Path_Length` | Total number of states in the path |
| `DFA_Transition_Count` | Number of state changes |
| `DFA_Unique_States` | Number of distinct states visited |
| `DFA_Risk_State_Indicator` | Indicator derived from predefined risk states |
| `DFA_State_Path_Text` | Text representation of the state path |

## 6. Dataset

The software is demonstrated using the public Student Depression Dataset.

The evaluated input contains:

- 27,901 records
- 18 original columns
- 1 target attribute named `Depression`

The feature extraction process does not use the `Depression` target to construct behavioural triggers or DFA state sequences.

## 7. Software Workflow

1. Load the structured input dataset.
2. Identify behavioural triggers.
3. Process triggers through the DFA transition function.
4. Generate state-based features.
5. Validate generated attributes.
6. Export the enhanced dataset.

## 8. Installation

Download or clone the AutoDepFeat repository.

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

### Running AutoDepFeat

1. Obtain the Student Depression Dataset from its original source.
2. Place `student_depression_dataset.csv` in the same directory as the notebook.
3. Open `AutoDepFeat_Feature_Extraction.ipynb` in Jupyter Notebook.
4. Select **Kernel → Restart & Run All**.
5. Execute the complete feature extraction and validation workflow.

The notebook generates:

- `SoftwareX_DFA_Enhanced_Dataset.csv`: Enhanced dataset containing the original attributes and nine DFA-related columns.
- `dfa_config.json`: Exported DFA state and transition configuration.
- `AutoDepFeat_Validation_Report.csv`: Results of four software validation checks.

The JSON configuration records the transition rules used by the notebook. The current implementation defines and executes these rules within Python rather than loading them dynamically from the JSON file.

## 9. Expected Output

For the evaluated dataset, the feature extraction process generates 27,901 records with 27 columns, including nine DFA-related attributes.

The generated state distribution contains 23,245 records assigned to the Stressed state and 4,656 assigned to the Normal state.

The state labels represent deterministic computational outcomes rather than clinical diagnoses.
## 10. Validation

AutoDepFeat includes checks for:

- Consistency of DFA state-path lengths.
- Validity of state-transition counts.
- Consistency of unique-state counts.
- Output dataset structure.
- Reproducibility of feature extraction.

Executable validation examples will accompany the software release.

## 11. Limitations

The behavioural thresholds are predefined computational rules and are not clinically validated. The evaluated dataset does not provide longitudinal behavioural observations, and only two conceptual DFA states are reached through the available triggers.

AutoDepFeat is intended for research-oriented feature engineering and is not a clinical diagnostic tool.

## 12. License

This project is distributed under the MIT License. See the `LICENSE` file for details.
