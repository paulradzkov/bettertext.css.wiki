Welcome to the bettertext.css wiki!

## Updating release checklist

1. Search for current git-tag in source code and docs and update version number everywhere, except package.json
2. Commit changes
3. Run `npm version 1.0.X` with updated version
4. Push changes to GitHub
5. Create git-tag with changelog
6. run `npm publish` to update package