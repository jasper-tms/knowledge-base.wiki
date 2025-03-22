_Originally written for [npimage](https://github.com/jasper-tms/npimage). Adapt the commands for your package name._

### Prerequisites
A `pyproject.toml` file that specifies your package's information. See [PEP621](https://peps.python.org/pep-0621) for a description of how to build a `pyproject.toml`. (If this is your first time doing this, you can get started most easily by copy-pasting the [example `pyproject.toml` file](https://peps.python.org/pep-0621/#example) and editing it.)

<details><summary><i>[Old] Click to expand prerequisites for `setup.py`-based packages, which are no longer recommended – use `pyproject.toml` instead, described just below</i></summary>

- `setup.py`
- If your `setup.py` references `requirements.txt`, you must have a file in the same directory as `setup.py` and `requirements.txt` named `MANIFEST.in` that contains the single line `include requirements.txt`

</details>

### Build and upload
After committing any code changes, update the version number in `setup.py` according to the [semver.org](https://semver.org) guidelines and commit that change. Then:
```
# Activate an environment has updated versions of `build` and `twine`
workon pypi
pip install --upgrade pip build twine

python setup.py sdist bdist_wheel
twine upload -r testpypi dist/*
```
Then make a virtualenv to test the upload
```
mkvirtualenv test-npimage
# Install requirements from standard PyPI
pip install -r requirements.txt
# Install npimage from test PyPI
pip install -i https://test.pypi.org/simple/ numpyimage
```
and test the changes to `npimage`
```python
import npimage
blah = npimage.do_something()
```
After verifying the new package looks good, upload it to standard PyPI
```
twine upload dist/*
```
Finally, mark the release on Github through [New release](https://github.com/jasper-tms/npimage/releases/new)