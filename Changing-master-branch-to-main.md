On October 7th, the `master` branch was renamed `main`.
If you have a local clone of this repository and want to keep your local branch in sync with this repo, you'll need to do the following in your local clone from your terminal if origin is pointing to the main gammapy repository (change to upstream if needed):

    git fetch --all --prune
    # you can stop here if you don't use your local "master"/"main" branch
    git branch -m master main
    git branch -u origin/main main

Then change the `master` branch name on your fork to `main` via the GitHub web interface.