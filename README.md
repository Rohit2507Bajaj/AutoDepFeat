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

## 8. Implementation

AutoDepFeat is implemented in Python using Jupyter Notebook and data-processing libraries.

The principal software functions include:

- `extract_behavioral_triggers()`
- `dfa_transition()`
- `generate_dfa_path()`
- `extract_dfa_features()`
- `run_dfa_feature_extraction()`

Installation instructions, exact dependencies, and an executable demonstration will be finalized alongside the verified software release.

## 9. Output

The evaluated implementation produces an enhanced CSV dataset containing 27,901 records and 27 columns, including nine DFA-related columns.

The output supports subsequent machine learning experiments involving conventional classifiers and ensemble models.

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
