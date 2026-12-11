# sentry-flow

![CI](https://img.shields.io/github/actions/workflow/status/alekshelbnw/sentry-flow/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/alekshelbnw/sentry-flow?color=blue) ![Version](https://img.shields.io/badge/version-3.8.3-green)

A fast, type-annotated CLI utility built with Click and Rich. sentry-flow automates repetitive text-processing workflows -- read a file, apply transformations (trim, uppercase, enumerate lines), and write results. Configurable via YAML config files with a plugin-ready architecture.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Running Tests](#running-tests)
- [Contributing](#contributing)
- [Changelog](#changelog)
- [License](#license)

## Features

- Pytest test suite with coverage for core processing logic
- Line-by-line text processing with configurable trim, uppercase, and line numbering
- YAML configuration file support for reusable processing pipelines
- Click-based CLI with --input, --output, --config, and --verbose options
- Stdin support for piping: `cat data.txt | sentry-flow --output -`

## Philosophy

sentry-flow was built with the following principles:

- **Simplicity**: Minimal dependencies, clear code, easy to understand and modify
- **Correctness**: Comprehensive tests, type safety, and proper error handling
- **Performance**: Efficient algorithms, minimal overhead, fast startup
- **Maintainability**: Clean structure, documentation, and consistent code style

The goal is to provide a solid foundation that you can build upon, not a black box you have to work around.

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install sentry-flow
# or
pipx install sentry-flow
# or from source
git clone https://github.com/alekshelbnw/sentry-flow.git
cd sentry-flow && pip install -e .
```

## Usage

```bash
# Process a file with default settings
sentry-flow --input data.txt --output result.txt

# Use a YAML config file and verbose logging
sentry-flow --config config.yaml --verbose

# Pipe from stdin
cat data.txt | sentry-flow --output -

# Show help and version
sentry-flow --help
sentry-flow --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
sentry-flow/
├── src/sentry_flow/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 kenji novak.
