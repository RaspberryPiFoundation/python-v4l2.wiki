Uploading to PyPI:

1. Ensure the package version is bumped up as appropriate.
1. Build: `python setup.py sdist bdist_wheel` (you may need to `pip install wheel` first)
1. Test the build: `python3 -m twine check dist/*`
1. Upload to PyPI Test: `python3 -m twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
1. Upload to PyPI: `python3 -m twine upload dist/*`

When uploading to PyPI you'll need to supply the credentials for the relevant user (in future you'll need to supply an API token instead).