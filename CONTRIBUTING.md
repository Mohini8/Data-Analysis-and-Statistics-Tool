# Contributing to Data Analysis and Statistics Tool

First off, thank you for considering contributing to the Data Analysis and Statistics Tool! It's people like you that make this such a great tool.

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the [issues list](https://github.com/Mohini8/Data-Analysis-and-Statistics-Tool/issues) as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

* **Use a clear and descriptive title**
* **Describe the exact steps which reproduce the problem**
* **Provide specific examples to demonstrate the steps**
* **Describe the behavior you observed after following the steps**
* **Explain which behavior you expected to see instead and why**
* **Include screenshots and code snippets if possible**
* **Include your Python version, OS, and pandas/numpy versions**

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:

* **Use a clear and descriptive title**
* **Provide a step-by-step description of the suggested enhancement**
* **Provide specific examples to demonstrate the steps**
* **Describe the current behavior and expected behavior**
* **Explain why this enhancement would be useful**

### Pull Requests

* Follow the [Python PEP 8](https://www.python.org/dev/peps/pep-0008/) style guide
* Include appropriate test cases
* Update documentation as needed
* End all files with a newline
* Avoid platform-dependent code
* Add type hints where applicable

## Development Setup

1. **Fork the repository** to your GitHub account
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Data-Analysis-and-Statistics-Tool.git
   cd Data-Analysis-and-Statistics-Tool
   ```
3. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
4. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-dev.txt
   ```
5. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Workflow

1. **Make your changes** in your feature branch
2. **Write tests** for new functionality
3. **Run tests** to ensure everything passes:
   ```bash
   pytest tests/
   ```
4. **Check code quality**:
   ```bash
   flake8 data_analyzer/
   black --check data_analyzer/
   ```
5. **Run type checking**:
   ```bash
   mypy data_analyzer/
   ```
6. **Commit with clear messages**:
   ```bash
   git commit -m "Add: brief description of changes"
   ```
7. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```
8. **Open a Pull Request** with a clear description

## Commit Message Guidelines

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line
- Prefix commits with type: `Add:`, `Fix:`, `Refactor:`, `Docs:`, `Test:`, `Perf:`

Example:
```
Add: implement PCA functionality

- Add PCA analysis method to analyzer
- Include explained variance ratio calculation
- Add unit tests for PCA implementation
- Closes #15
```

## Testing Guidelines

* Write tests for all new features
* Maintain or improve test coverage
* Run tests locally before submitting a PR
* Tests should be in the `tests/` directory
* Use descriptive test names

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=data_analyzer tests/

# Run specific test file
pytest tests/test_analyzer.py

# Run with verbose output
pytest -v
```

## Documentation Guidelines

* Use clear and concise language
* Include code examples where appropriate
* Update README.md for significant changes
* Add docstrings to all functions and classes
* Use Google-style docstrings

Example:
```python
def calculate_correlation(data: pd.DataFrame, columns: list) -> float:
    """Calculate correlation between specified columns.
    
    Args:
        data (pd.DataFrame): Input dataframe
        columns (list): List of two column names to correlate
        
    Returns:
        float: Correlation coefficient between -1 and 1
        
    Raises:
        ValueError: If less than two columns are provided
        KeyError: If specified columns don't exist in dataframe
    """
    pass
```

## Style Guide

We follow PEP 8 with some customizations:

* Line length: 100 characters max
* Use 4 spaces for indentation
* Use type hints for function arguments and returns
* Use docstrings for all public functions and classes
* Use meaningful variable names

## Additional Notes

### Issue and Pull Request Labels

* `bug` - Something isn't working
* `enhancement` - New feature or request
* `documentation` - Improvements or additions to documentation
* `good first issue` - Good for newcomers
* `help wanted` - Extra attention is needed
* `question` - Further information is requested
* `performance` - Performance improvements
* `wontfix` - This will not be worked on

## Recognition

Contributors will be recognized in:
* The README.md file
* Release notes
* GitHub contributors page

## Questions?

Don't hesitate to ask! You can:
* Open a GitHub Discussion
* Create an issue with your question
* Check the documentation and examples

Thank you for contributing! 🎉