#Git / GitHub User Guide
#####Select the Sign In button on the GitHub Home page.
#####Enter your Username / Email Address and Password.

***To begin creating a new repository:*** *Click the 'Create new...' button (looks like a '+' sign at the top left side of the page) and select 'New Repository.'*

* Creating the repository

          1. Add a repository name. Try to keep it relatively short and memorable.

          2. Optional: Add a description of the repository.

          3. Decide whether you want the repository to be public, where everyone can see it, or private, where only certain people can see it.

          4. Decide whether to initialize a README or not. You can skip this step it you are importing an existing repository.

          5. Click the green 'Create repository' button.

* Cloning a repository

          1. Navigate to the repository you want to clone / download by going to "https://github.com/[Repository Owner's username]/[Name of Repository].

          2. Make sure you are on the "<>Code" tab for the repository.

          3. Click the green "Clone or download" button on the left side of the page.

          4. Either copy the HTTPS URL for the repository, or click the "Download ZIP" button.

###Adding or changing repositories and pushing them to GitHub.

* Commands to push an existing repository from the command line.

          git remote add origin https://github.com/[Your Username]/[Name of repository].git
          git push -u origin master

* Commands to change the URL of a cloned / downloaded repository.

          git remote -v (This will show you the current URL destination)
          git remote set-url origin https://github.com/[Your Username]/[Name of Repository].git
          
          This should change the cloned repository's URL to your repository's URL. 
          You can use git remote -v again to check.

          git push -u origin master (This will push the repository to the new URL on github).

###Notes About GitHub.

* GitHub uses a unique version of the Markdown text language.