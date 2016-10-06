#Git / GitHub User Guide
#####Select the 'Sign In' button on the GitHub Home page.
#####Enter your Username / Email Address and Password.

***To begin creating a new repository:*** *Click the 'Create new...' button (looks like a '+' sign at the top left side of the page) and select 'New Repository.'*

* Creating the repository

          1. Add a repository name. Try to keep it relatively short and memorable.

          2. Optional: Add a description of the repository.

          3. Decide whether you want the repository to be public or private.

          4. Decide whether to initialize a README or not. 
          You can skip this step it you are importing an existing repository.

          5. Click the green 'Create repository' button.

* Cloning a repository

          1. Navigate to the repository you want to clone / download. You can do this by 
          going to "https://github.com/[Repository Owner's username]/[Name of Repository].

          2. Make sure you are on the '<>Code' tab for the repository.

          3. Click the green 'Clone or download' button on the left side of the page.

          4. Either copy the HTTPS URL for the repository, or click the "Download ZIP" button.

###Downloading git.

          1. Download git from [https://git-scm.com](https://git-scm.com).

          2. Run the downloaded '.exe' file once it has finished downloading.

          3. Follow the setup guide to choose the destination folder, components, 
          State Menu shortcut, PATH environment, terminal emulator, and extra options.

          NOTE: It is recommended that preset options be chosen unless you are aware 
          of the implications of each option.

          4. Click 'Install' and wait got the program to be set up.

###Adding or changing repositories and pushing them to GitHub.

*Make sure you have downloaded git and navigate to your project directory before using these commands.*

* Commands to create and push a repository from the command line.

          git config --global user.name "[Your Name]"

          git config --global user.email "[YourEmail]@[YourEmail.com]"

          touch README.md (This will create a README.md file)

          git init (This will initial the repository)

          git add README.md

          git commit -m "[Describe your comments or changes]"

          git remote add origin https://github.com/[Your Username]/[Name of Repository].git

          git push -u origin master 

* Commands to push an existing repository from the command line.

          git remote add origin https://github.com/[Your Username]/[Name of Repository].git

          git push -u origin master

* Commands to add changes to a repository and commit them from the Command Line.

          Option 1: git add [File] (Stage all changes in file for the next commit.)

          Option 2: git add [Directory] (Stage all changes in directory for the next commit.)

          Option 3: git add -p (This is an interactive staging session that lets you choose 
          parts of a file to add to the next commit. It will present you with chunks of changes 
          and prompt you for a command. Use 'y' to stage the chunk, 'n' to ignore the chunk,
          's' to split it into smaller chunks, 'e' to manually edit the chunk, 
          and 'q' to exit.)

          Option 4: git add -A or git add --all (This will stage all changes made)

          git commit -m "[insert message about your commit]"

          git push -u origin master

* Commands to change the URL of a cloned / downloaded repository.

          git remote -v (This will show you the current URL destination)

          git remote set-url origin https://github.com/[Your Username]/[Name of Repository].git
          
          This should change the cloned repository's URL to your repository's URL. 
          You can use git remote -v again to check.

          git push -u origin master (This will push the repository to the new URL on github).

###Deleting an existing repository.

***Note:*** *This action cannot be undone.*

          1. Navigate into the repository that you want to delete.

          2. Click the 'settings' tab and scroll all the way down to the 'danger zone.'

          3. Click the 'Delete this repository,' enter the name of the repository.

          4. Now you can confirm that you understand the consequences of deleting 
          the repository and it will then be deleted.