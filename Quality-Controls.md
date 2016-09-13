[![Build Status](https://travis-ci.org/twschiller/open-synthesis.svg?branch=master)](https://travis-ci.org/twschiller/open-synthesis)
[![Coverage Status](https://coveralls.io/repos/github/twschiller/open-synthesis/badge.svg?branch=master)](https://coveralls.io/github/twschiller/open-synthesis?branch=master)
[![Code Climate Status](https://codeclimate.com/github/twschiller/open-synthesis/badges/gpa.svg)](https://codeclimate.com/github/twschiller/open-synthesis)
[![Landscape.io Status](https://landscape.io/github/twschiller/open-synthesis/master/landscape.svg?style=flat)](https://landscape.io/github/twschiller/open-synthesis/master)
[![Codacy Status](https://api.codacy.com/project/badge/Grade/f223127c989847b9b67cb63ace3ab086)](https://www.codacy.com/app/todd-schiller/open-synthesis)

# Goals

The goals of the project's quality standards are to:

- Enable contributors to be immediately productive
- Reduce unnecessary effort when reviewing contributions
- Promote the stability (i.e. of functionality) and security of the software

We use automated tools to enforce the standards. However, automated tools have limitations and can produce false positives. *We should never degrade the quality of the code (e.g., readability) to accommodate the tools.* Instead, in these cases, we should document the limitation and ignore the warning.

# Code Style (Linting)

We use the following tools to enforce style guidelines:
- [pep8](https://pypi.python.org/pypi/pep8): for enforcing PEP 8
- [Pylint](https://www.pylint.org/): for enforcing PEP 8 and other style guidlines
- [radon](https://radon.readthedocs.io/en/latest/intro.html): for limiting [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity)
- [codeclimate-duplication](https://github.com/codeclimate/codeclimate-duplication): for detecting [code clones](https://en.wikipedia.org/wiki/Duplicate_code)

Currently we aren't enforcing style guidelines within the testing modules.

## PEP 8

Python contributions should follow the [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guidelines, with the following modifications:

- Maximum line length is 119 characters.

The `pep8` configuration for the project is maintained in the [tox.ini](https://github.com/twschiller/open-synthesis/blob/master/tox.ini) file.

## Pylint + Codacy

The `Pylint` configuration for the project is maintained in the [pylintrc](https://github.com/twschiller/open-synthesis/blob/master/pylintrc) file. We use the default configuration along with some adjustments to account for the Django framework's behavior. For example, Django's ORM adds an `objects` member to each model.

You can use the `# pylint: disable=` directive to disable one or more checks for a statement/code block. If you disable, however, you should include a comment explaining why the check should be disabled. For example:

    def __str__(self):
        # NOTE: Django's ORM automatically generates a get_xxx_display() member variable
        return self.get_value_display()  # pylint: disable=no-member

[Codacy](https://www.codacy.com/) and [Landscape.io](https://landspace.io) are used to run `Pylint` checks on each commit and PR.

## Cyclomatic Complexity

The project enforces a cyclomatic complexity ceiling of 10 inline with line with the [C4 Software Technology
Reference Guide](https://www.sei.cmu.edu/reports/97hb001.pdf):

| Cyclomatic Complexity | Risk Evaluation |
| --------------------- | --------------- |
| 1-10 | a simple program, without much risk |
| 11-20 | more complex, moderate risk |
| 21-50 | complex, high risk program |
| greater than 50 | untestable program (very high risk) |

## Code Climate

[Code Climate](https://codeclimate.com/) is used to run the `pep8`, `radon`, and `codeclimate-duplication` checks on each commit and PR. The configuration is maintained in the [.codeclimate.yml](https://github.com/twschiller/open-synthesis/blob/master/.codeclimate.yml) file.

## HTML/CSS

We currently are not linting the HTML templates and/or HTML produced by Django. See https://github.com/twschiller/open-synthesis/issues/67.

# Documentation

We use the [PEP 257](https://www.python.org/dev/peps/pep-0257/) docstring conventions.

# Testing

> [T]esting can be used very effectively to show the presence of bugs but never to show their absence. - Edsger W. Dijkstra

All new code should include tests that:
- Exercise each new line of code
- Have a reasonable set of test oracles (assertions) to determine whether or not the test passed
- When fixing a bug, a test should be introduced that reproduces/detects the bug. That is, the test fails for the previous version of the code, but succeeds in the fixed version
- If you use `#pragma: no cover` to exclude a block from coverage reporting, you should include a comment explaining why the code should be excluded

The code coverage configuration is maintained in the [.coveragerc](https://github.com/twschiller/open-synthesis/blob/master/.coveragerc) file. [Travis CI](https://travis-ci.org/) is used to run the test suite for each commit and PR.

# Django Configuration

We use [Django's system check framework](https://docs.djangoproject.com/en/1.10/ref/checks/) to identify common problems. [Travis CI](https://travis-ci.org/) is used to run the system checks for each commit and PR.

To run the system checks locally, use: 

```sh
python manage.py check
```

When deploying to production, uses the `--deploy` flag to run additional checks for deployment environments. For example, making sure that `DEBUG` is `False`:

```sh
python manage.py check --deploy
```

# Performance Profiling

## ORM Access Pattern Profiling

The project uses [nplusone](https://github.com/jmcarp/nplusone) during testing and when running in `DEBUG` mode to detect potential [N+1 access patterns](https://www.xormedia.com/high-performance-web-reducing-database-round-trips/).

# Security Scanning

Aside from the [checks performed by Django's system checks](https://docs.djangoproject.com/en/1.10/ref/checks/#security), we do not currently have any automatic checks for application security. See: https://github.com/twschiller/open-synthesis/issues/63

# Accessibility Scanning

We do not currently have any automatic checks that run for accessibility. See: https://github.com/twschiller/open-synthesis/issues/56