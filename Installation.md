This guide provides instructions for installing and setting up the PyCardGame
library.

## Requirements

- Python 3.8 or higher
- pip (Python package installer)

## Installation Methods

### Using pip (Recommended)

The simplest way to install PyCardGame is using pip:

```bash
pip install -i https://test.pypi.org/simple/ pycardgame
```

### Installing from Source

If you want to install the latest development version or contribute to the
project, you can install directly from the source:

1. Clone the repository:
   ```bash
   git clone https://github.com/Popa-42/pycardgame.git
   cd pycardgame
   ```

2. Install the package in development mode:
   ```bash
   pip install -e .
   ```

### Virtual Environment (Recommended)

It's recommended to use a virtual environment to isolate the package
dependencies:

1. Create a virtual environment:
   ```bash
   python -m venv venv
   ```

2. Activate the virtual environment:
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On Unix or MacOS:
     ```bash
     source venv/bin/activate
     ```

3. Install the package:
   ```bash
   pip install -i https://test.pypi.org/simple/ pycardgame
   ```

## Verification

To verify the installation, you can run Python and import the package:

```python
from pycardgame import GenericCard, GenericDeck, GenericPlayer, GenericGame
print("PyCardGame installed successfully!")
```

## Troubleshooting

### Common Issues

1. **ImportError: No module named 'pycardgame'**
   - Make sure you've activated your virtual environment (if using one)
   - Try reinstalling the package
   - Check if the installation was successful by running `pip list`

2. **Version Compatibility**
   - Ensure you're using Python 3.8 or higher
   - Check the package version with `pip show pycardgame`

3. **Permission Issues**
   - On Unix-like systems, you might need to use `sudo` for system-wide
     installation
   - Consider using a virtual environment to avoid permission issues

### Getting Help

If you encounter any issues during installation:

1. Check the [GitHub Issues](https://github.com/Popa-42/pycardgame/issues) page
2. Create a new issue with:
   - Your Python version (`python --version`)
   - Your operating system
   - The exact error message
   - Steps to reproduce the issue

## Additional Features

- **Development Installation:**  
  For developers who want to contribute to the project, the source installation
  method provides access to the full codebase and development tools.

- **Virtual Environment Benefits:**  
  Using a virtual environment helps avoid conflicts with other Python packages
  and makes it easier to manage dependencies.

- **Test PyPI:**  
  The package is currently hosted on Test PyPI. Make sure to use the correct
  installation command with the `-i` flag to specify the index URL.
