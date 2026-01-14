# Quickstart Guide: Basic Calculator

## Overview
This guide provides instructions for setting up and using the Basic Calculator application. The calculator performs basic arithmetic operations (addition, subtraction, multiplication, division) via a command-line interface.

## Prerequisites
- Python 3.12 or higher
- pip package manager

## Setup

### 1. Clone the repository
```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Set up the virtual environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

## Usage

### Running the calculator
The calculator can be run in two modes:

#### 1. Expression mode
Calculate a single expression directly:
```bash
python -m calculator "5 + 3"
# Output: 8.0
```

#### 2. Interactive mode
Start an interactive calculator session:
```bash
python -m calculator
# This will prompt you for expressions
```

### Supported operations
- Addition: `+`
- Subtraction: `-`
- Multiplication: `*`
- Division: `/`

### Examples
```bash
python -m calculator "10 + 5"     # Output: 15.0
python -m calculator "10 - 5"     # Output: 5.0  
python -m calculator "10 * 5"     # Output: 50.0
python -m calculator "10 / 5"     # Output: 2.0
python -m calculator "10 / 0"     # Output: Error: Division by zero is not allowed
```

## Running Tests
To ensure everything is working correctly, run the tests:
```bash
pytest
```

Or to run with coverage:
```bash
pytest --cov=src
```

## Development
To contribute to the calculator:

1. Create a new branch for your feature
2. Add your tests first (following TDD principles)
3. Implement the functionality
4. Run tests to ensure they pass
5. Submit a pull request

## Error Handling
The calculator handles the following error conditions:
- Division by zero: Returns a clear error message instead of crashing
- Invalid operations: Returns a clear error message for unsupported operations
- Malformed expressions: Returns a clear error message for invalid input formats