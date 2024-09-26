The documentation is hosted at ReadTheDocs and build automatically on every push to GitHub. 

To build the documentation locally:

1. Install the Python packages `sphinx` and `furo`
2. Clone the sugar repository
3. Install sugar, i.e. in editable mode `cd sugar; pip install --no-deps -e .`
4. Change to the `docs` directory
5. Build the documentation `sphinx-build -anE -c . src _build`
6. The documentation is now located in the `docs/_build` directory
