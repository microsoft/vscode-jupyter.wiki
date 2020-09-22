### How to run functional tests with Jupyter on CI?

Open the `pr.yml` file and add the string `functional-with-jupyter` to the list of `test-suite`, as follows:
```yml
  tests:
    name: Tests (with Python)
    strategy:
      matrix:
        test-suite: [python-unit, functional, functional-with-jupyter]
```

### How to run functional tests with Jupyter locally?

Launch the debug configuration `Functional Tests (without VS Code, *.functional.test.ts)`
Ensure you update the following environment variables accordingly:
* `VSC_PYTHON_ROLLING` (Remove the `X` prefix)
* `CI_PYTHON_PATH` (Remove the `X` prefix, & set to fully qualified path to python interpreter
* `CI_PYTHON_PATH2` (Remove the `X` prefix, & set to fully qualified path to python interpreter)
    * This is used for 1-2 tests that require two interpreters. Both of which must have Jupyter dependencies installed.
