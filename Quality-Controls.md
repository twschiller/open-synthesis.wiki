## Code Style / Linting

Python contributions should follow the [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guidelines, with the following modifications:

- Maximum line length is 119 characters.

We use the [pep8](https://pypi.python.org/pypi/pep8) and [Pylint](https://www.pylint.org/) tools to enforce the style guidelines.

### PEP 8 Configuration

The `pep8` configuration for the project is maintained in the [tox.ini](tox.ini) file.

### Pylint Configuration

The `Pylint` configuration for the project is maintained in the [pylintrc](pylintrc) file. 

## Testing

New code should include tests that:

- Exercise each new line of code
- Have a reasonable set of test oracles (assertions) to determine whether or not the test passed
- If you use `#pragma: no cover`, you should include a comment explaining why the code should be excluded from coverage
reporting.

The code coverage configuration is maintained in the [.coveragerc](.coveragerc) file.
