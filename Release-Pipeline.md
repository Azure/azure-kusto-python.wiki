1. Create a PR called `bump_vX.X.X`
2. Set the correct version in the following files

```shell
.\pyproject.toml
.\uv.lock
.\azure_kusto_data\pyproject.toml
.\azure_kusto_ingest\pyproject.toml
.\quick_start\pyproject.toml
.\quick_start\requirements.txt
```

3. Edit `CHANGELOH.md`
4. Push the PR and complete it
5. Checkout and pull master 
6. Apply a tag named `vX.X.X` to the version bump commit and push it to origin
7. Go to GitHub Actions and make sure the release action runs correctly
8. Check a version was created in [https://pypi.org/](https://pypi.org/)


