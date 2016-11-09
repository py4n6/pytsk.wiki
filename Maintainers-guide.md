To update the SleuthKit source and versions run:
```
python setup.py update
```

### PyPI

Set up `.pypirc` to have both `pypitest` and `pypi`. Also see: [How to submit a package to PyPI](http://peterdowns.com/posts/first-time-with-pypi.html)

To register a project or update its metadata run:
```
python setup.py register -r pypi
```

To upload a new release:
```
python setup.py sdist upload -r pypi
```
