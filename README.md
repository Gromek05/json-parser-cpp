# JSON Parser in C++

## Overview

An academic C++ project implementing a basic lexer and parser for a limited subset of JSON.

The project demonstrates lexical analysis, tokenization, object-oriented programming and the practical use of C++ Standard Library data structures.

## Implemented Features

- Lexical analysis and token generation
- Basic parsing of JSON objects
- Processing of string values
- Processing of non-negative integers
- Basic handling of boolean values
- Processing of flat arrays
- Storage of parsed values using std::map and std::vector
- Console output of parsed data

## Architecture

| Component | Responsibility |
|---|---|
| TokenType | Defines available token types |
| Token | Stores token type and literal value |
| Lexer | Converts input text into tokens |
| Parser | Processes tokens and extracts values |
| Json | Represents scalar values and arrays |
| main() | Demonstrates parsing and displays results |

## Technologies

- C++11
- C++ Standard Library (STL)
- GCC-compatible C++ compiler

## Build and Run

Compile the program:

```bash
g++ -std=c++11 -Wall -Wextra 1.cpp -o json_parser
```

Run the program on macOS or Linux:

```bash
./json_parser
```

The program uses a predefined JSON string in the main function. To experiment with different inputs, modify the data1 variable.

## Example Input

```json
{
  "Name": "Adrian",
  "Age": 21,
  "Scores": [1, 2, 3],
  "Active": true
}
```

## Current Limitations

This educational implementation does not provide full JSON specification compliance.

- Nested objects and arrays are not correctly supported.
- Negative and floating-point numbers are not correctly handled.
- JSON null and boolean literals are not strictly validated.
- Escaped characters in strings are not correctly processed.
- Syntax validation and error reporting are incomplete.
- Scalar values are stored as strings.
- No automated test suite is included.

## Future Improvements

- Recursive parsing of nested structures
- Complete JSON data type support
- Improved token validation
- Structured error handling
- Automated unit tests
- Separation of lexer and parser into dedicated files
- Modern C++ practices

## Project Status

Academic learning project.

The repository preserves the original implementation as a foundation for future improvements.

## Author

Adrian Gromski

Computational Mathematics Student at Jagiellonian University.

[LinkedIn](https://www.linkedin.com/in/adriangromski)
