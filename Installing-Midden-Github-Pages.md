# Installing Midden | Github Pages

This is a quick walkthrough for deploying Midden to Github Pages (modified slightly from [here](https://swimburger.net/blog/dotnet/how-to-deploy-aspnet-blazor-webassembly-to-github-pages).

This walkthrough uses the Github website for most of the steps. If you feel comfortable with git then many of these steps can also be done in a local editor and pushing to your remote repo.

## Fork the repo

Go to to the [Midden repository](https://github.com/CafIncubator/Midden) and press “Fork” then choose the account for the fork. You can fork the repo into your personal account, but we recommend creating a free [Github Organization](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/about-organizations) and forking into there.

[[images/installing-midden-github-pages/snip-fork-repo.png]]

## Create a Github Actions workflow

Open your forked repo and click "Actions"

[[images/installing-midden-github-pages/snip-click-actions.png]]

Click "set up a workflow yourself" link

[[images/installing-midden-github-pages/snip-setup-workflow.png]]

You'll see some template code, you'll need to delete it all and replace it. Paste the following in the "Edit new file" input area:

```yml
name: Deploy to GitHub Pages
 
# Run workflow on every push to the master branch
on:
  push:
    branches: [ main ]
 
jobs:
  deploy-to-github-pages:
    # use ubuntu-latest image to run steps on
    runs-on: ubuntu-latest
    steps:
    # uses GitHub's checkout action to checkout code form the master branch
    - uses: actions/checkout@v2
    
    # sets up .NET Core SDK 3.1
    - name: Setup .NET Core SDK
      uses: actions/setup-dotnet@v1
      with:
        dotnet-version: 5.0.x
 
    # publishes Blazor project to the release-folder
    - name: Publish .NET Core Project
      run: dotnet publish Caf.Midden.Wasm/Caf.Midden.Wasm.csproj -c Release -o release --nologo
    
    # changes the base-tag in index.html from '/' to 'Midden' to match GitHub Pages repository subdirectory
    - name: Change base-tag in index.html from / to Midden
      run: sed -i 's/<base href="\/" \/>/<base href="\/Midden\/" \/>/g' release/wwwroot/index.html
    
    # copy index.html to 404.html to serve the same file when a file is not found
    - name: copy index.html to 404.html
      run: cp release/wwwroot/index.html release/wwwroot/404.html
 
    # add .nojekyll file to tell GitHub pages to not treat this as a Jekyll project. (Allow files and folders starting with an underscore)
    - name: Add .nojekyll file
      run: touch release/wwwroot/.nojekyll
      
    - name: Commit wwwroot to GitHub Pages
      uses: JamesIves/github-pages-deploy-action@3.7.1
      with:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        BRANCH: gh-pages
        FOLDER: release/wwwroot
```

Save/commit your actions file

[[images/installing-midden-github-pages/snip-save-commit-actions-file.png]]

Wait for the Github action to finish (the processing icon will turn from orange to a green checkmark)

[[images/installing-midden-github-pages/snip-github-action-in-progress.png]]

[[images/installing-midden-github-pages/snip-github-action-finished.png]]