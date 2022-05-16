## Linked In Clone Web
Below are the steps to cut the release.

1. Draft the Release Notes
2. Raise PR (main to release) and update the release notes
2. Once its Merged, Create a Release Tag
3. Update the Release Notes in Tag.

If there is no release branch exist, then try to create a branch.

```
git checkout -b release <initial-commit-id>
```