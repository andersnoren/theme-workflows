# Theme workflows

The shared GitHub Actions workflow for [my WordPress themes](https://andersnoren.se/teman/).

## Release

Creates a GitHub release when a version tag, like `v1.0.2`, is pushed to a theme’s repo. The release notes are the changelog for that version in `readme.txt`, with installation steps below it, and the theme’s zip is attached.

### Add it to a theme

1. Add `.github/workflows/release.yml`:

   ```yaml
   # Creates a GitHub release when a version tag, like v1.0.2, is pushed.
   # The steps are in https://github.com/andersnoren/theme-workflows.

   name: Release

   on:
     push:
       tags:
         - 'v*'

   jobs:
     release:
       permissions:
         contents: write
       uses: andersnoren/theme-workflows/.github/workflows/release.yml@main
   ```

2. Add `.gitattributes`:

   ```
   # Left out of the release zip (git archive).
   .gitattributes export-ignore
   .github export-ignore
   .gitignore export-ignore
   README.md export-ignore
   blueprints export-ignore
   ```

3. Commit both before tagging the version. The workflow only runs for tags on commits that include it, so older versions don’t get releases.
4. The first time, push the branch before the tag. If both are in the same push, GitHub may not start the workflow.

### What the theme needs

- `Version`, `Theme Name` and `Text Domain` in `style.css`. The tag is `v` and the version, and the text domain is the folder name in the zip.
- A changelog in `readme.txt` with this format:

  ```
  Version 1.0.2 (2027-01-01)
  -------------------------
  - Fixed: …
  ```

The workflow stops without creating a release if the tag and the version don’t match, if the changelog is missing or has no date, or if files that should be left out are in the zip.

The first release in a repo gets a short introduction above the changelog, if the changelog has more than one version.

### If it stops

Correct the theme, commit, and move the tag to the new commit:

```
git tag -f v1.0.2
git push origin main
git push -f origin v1.0.2
```

If the problem is in this repo, fix it here. Then open the run in the theme’s Actions tab and choose “Re-run all jobs”. “Re-run failed jobs” would use the old version of the workflow.
