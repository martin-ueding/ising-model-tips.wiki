The Git repository should only contain the files that cannot be re-generated quickly. This means that the following should *not* be included in your repository:

- Compiled program
- Generated plots
- Generated data files

If you have checked these files into your git repository, you can remove them again by doing the following:

    git rm --cached FILENAME

Then in order to prevent git from suggesting you to add these files later on, you can create a file called `.gitignore` and list those files there. Then you need to add the `.gitignore` into your repository.