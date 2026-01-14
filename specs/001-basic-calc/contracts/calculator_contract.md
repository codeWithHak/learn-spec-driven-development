# Calculator API Contract

## Overview
This document specifies the functional API for the basic calculator operations. Since this is a command-line application without a traditional API, this contract describes the expected behavior of the core functions.

## Core Calculation Functions

### add(operand1: float, operand2: float) -> float
**Description**: Performs addition of two operands
**Preconditions**: 
- Both operands are valid float numbers
**Postconditions**: 
- Returns the sum of the two operands
- Result is accurate to at least 9 significant digits
**Error conditions**: None for addition operation

### subtract(operand1: float, operand2: float) -> float
**Description**: Performs subtraction of the second operand from the first
**Preconditions**: 
- Both operands are valid float numbers
**Postconditions**: 
- Returns the difference (operand1 - operand2)
- Result is accurate to at least 9 significant digits
**Error conditions**: None for subtraction operation

### multiply(operand1: float, operand2: float) -> float
**Description**: Performs multiplication of two operands
**Preconditions**: 
- Both operands are valid float numbers
**Postconditions**: 
- Returns the product of the two operands
- Result is accurate to at least 9 significant digits
**Error conditions**: None for multiplication operation

### divide(operand1: float, operand2: float) -> float
**Description**: Performs division of the first operand by the second
**Preconditions**: 
- Both operands are valid float numbers
- The second operand (divisor) is not zero
**Postconditions**: 
- Returns the quotient (operand1 / operand2)
- Result is accurate to at least 9 significant digits
**Error conditions**: 
- When operand2 is 0, raises CalculationError with message "Division by zero is not allowed"

## CLI Interface

### calculate(input_string: str) -> CalculationResult
**Description**: Parses a string input and performs the calculation
**Preconditions**:
- input_string is in the format "number operator number" (e.g., "5 + 3")
- operator is one of: +, -, *, /
**Postconditions**:
- Returns a CalculationResult object with success=True and the result value if operation is valid
- Returns a CalculationResult object with success=False and appropriate error message if operation is invalid
**Examples**:
- calculate("2 + 3") → CalculationResult(success=True, result=5.0, ...)
- calculate("10 / 2") → CalculationResult(success=True, result=5.0, ...)
- calculate("5 / 0") → CalculationResult(success=False, error_message="Division by zero is not allowed", ...)
- calculate("5 & 3") → CalculationResult(success=False, error_message="Invalid operation: &", ...)