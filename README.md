# Automata Visualizer

## Introduction

Automata Visualizer is a Streamlit application for exploring Deterministic Finite Automata (DFAs). It provides a set of predefined regular expressions, displays the corresponding state-transition diagrams, and lets a user test whether an input string is accepted by the selected automaton.

The project makes the transition process visible rather than returning only an accepted or rejected result.

## Overview

The automata are represented in Python dictionaries containing their states, input alphabet, start state, accepting states, and transition table. The application in `app.py` lets the user choose one of the predefined expressions and enter a string for validation.

The utility functions in `utils.py` use Graphviz to draw each DFA. During validation, the program follows the transition table character by character and records the states visited. Streamlit then displays the validation path with a short animation, using different state colours to distinguish the steps.

## Main Functionality

- Select from four predefined regular-expression examples.
- Display the DFA associated with the selected expression.
- Enter a string over the automaton's input alphabet.
- Validate the string by following the DFA transition table.
- Animate the state checks to make the validation path easier to follow.

## Implementation

- **Language:** Python
- **Application interface:** Streamlit
- **Automata visualization:** Graphviz
- **Core representation:** States, alphabet, start state, accepting states, and transition mappings

## Running the Application

Install the required Python packages and make sure the Graphviz executable is available in the environment. Then run:

```bash
streamlit run app.py
```

The application currently works with the four regular expressions defined in `utils.py`; it is not a general-purpose regular-expression-to-DFA compiler.
