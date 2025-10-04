# LLM Function Call Validator

This project validates function calls made by a Large Language Model (LLM) against predefined function schemas. It checks for required parameters, correct parameter types, and proper email formats, generating a comprehensive report of valid and invalid function calls.

---

## Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Usage](#usage)
- [Validation Logic](#validation-logic)
- [Output](#output)
- [License](#license)

---

## Features

- Validate function calls against JSON-based schemas.
- Check for:
  - Missing required parameters.
  - Parameter type mismatches (string, integer, dictionary, email).
- Generate a summary report with:
  - Total calls
  - Valid calls
  - Invalid calls
  - Success rate
- Save detailed validation results to a JSON file.

---

## Project Structure

