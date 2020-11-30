# Installation

You can install the latest release of [Dorothy](https://pypi.org/project/dorothy/) from [PyPI](https://pypi.org/). Alternatively, to use the latest features, you can clone the [GitHub repo](https://github.com/elastic/dorothy) and run Dorothy as a Python module.

Although not required, consider installing Dorothy in a virtual environment to avoid dependency conflicts with other software.

- [Installing from PyPI](#installing-from-pypi)
- [Installing from GitHub](#installing-from-github)

## Installing from PyPI

```
# Create and activate the virtual environment
$ python3.8 -m virtualenv .venv
$ source .venv/bin/activate

# Install the package from PyPI
(.venv) $ pip install dorothy

# Start Dorothy
(.venv) $ dorothy
```

## Installing from GitHub

```
# Clone the repo
$ git clone https://github.com/elastic/dorothy.git
$ cd dorothy

# Create and activate the virtual environment
$ python3.8 -m virtualenv .venv
$ source .venv/bin/activate

# Install Dorothy's dependencies
(.venv) $ pip install -r requirements.txt

# Start Dorothy
(.venv) $ python -m dorothy
```