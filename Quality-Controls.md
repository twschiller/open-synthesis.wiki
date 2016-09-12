# Goals

- Enable contributors to be immediately productive
- Reduce unnecessary effort when reviewing contributions
- Promote the stability (i.e. of functionality) and security of the software

# Code Style (Linting)

Python contributions should follow the [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guidelines, with the following modifications:

- Maximum line length is 119 characters.

We use the [pep8](https://pypi.python.org/pypi/pep8) and [Pylint](https://www.pylint.org/) tools to enforce the style guidelines. Currently we aren't enforcing code style within testing modules.

## PEP 8

The `pep8` configuration for the project is maintained in the [tox.ini](https://github.com/twschiller/open-synthesis/blob/master/tox.ini) file.

## Pylint

The `Pylint` configuration for the project is maintained in the [pylintrc](https://github.com/twschiller/open-synthesis/blob/master/pylintrc) file. We use the default configuration along with some adjustments to account for the Django framework's behavior. For example, Django's ORM adds an `objects` member to each model.

If you use `# pylint: disable=`, you should include a comment explaining why the check should be disabled. For example:

    def __str__(self):
        # NOTE: Django's ORM automatically generates a get_xxx_display() member variable
        return self.get_value_display()  # pylint: disable=no-member

## Code Climate

[Code Climate](https://codeclimate.com/) is used to run the following quality checks on each commit:

- `pep8` (see above)
- `radon` for limiting [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity)
- `duplication` for detecting [code clones](https://en.wikipedia.org/wiki/Duplicate_code)

The configuration is maintained in the [.codeclimate.yml](https://github.com/twschiller/open-synthesis/blob/master/.codeclimate.yml) file.

# Testing

All new code should include tests that:

- Exercise each new line of code
- Have a reasonable set of test oracles (assertions) to determine whether or not the test passed
- If you use `#pragma: no cover`, you should include a comment explaining why the code should be excluded from coverage reporting.

The code coverage configuration is maintained in the [.coveragerc](https://github.com/twschiller/open-synthesis/blob/master/.coveragerc) file.

# Security Scanning

See: https://github.com/twschiller/open-synthesis/issues/63