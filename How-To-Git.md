# Installing & Setting Up Git
1. Download git for your operating system: https://git-scm.com/install/
2. Run the git installer. Please ensure you select **nano** as your editor when asked to select an editor. The other default options are good.
3. Open a terminal (you can do this by hitting the Windows key, and typing in "Terminal")
4. Run `git config --global user.name "<YOUR NAME>"`. **NOTE:** Please replace <YOUR NAME> with your name!
5. Run `git config --global user.email "<YOUR EMAIL>"`. **NOTE:** Please replace <YOUR EMAIL> with an email! If you don't want to use a personal email, you can use one provided to you by GitHub in **Settings > Emails**. It will resemble something like **145073726+spencrc@users.noreply.github.com**!
6. Install the GitHub terminal app by running `winget install --id GitHub.cli`.
7. Run `gh auth login`.
8. When prompted, select HTTPS and say `Y` for authenticating with your GitHub credentials. This will open your browser and fetch your GitHub credentials for you.

# Downloading the Project
1. Open a terminal wherever you want the game to be located. You can do this on Windows by right-clicking and selecting **Open in Terminal**.
2. Run `git clone https://github.com/Generically-Named-Games/UBCxUVICGameJam-2026` to create a folder containing all the project files where your terminal is open.

# Adding or Changing Project Files
1. Open a terminal wherever the project is located. You can do this on Windows by navigating to the project folder, then right-clicking and selecting **Open in Terminal**.
2. Run `git add <FILE NAME>` for each of the files you wish to add. If you're unsure of their names, you can run `git status` before this step to list all new files in the project.
3. Run `git commit -m <DESCRIPTIVE MSG>` to create a new version of the project with your added files. Please replace <DESCRIPTIVE MSG> with a message briefly explaining what you're adding/changing/removing.

## Artists
You can now submit your version to the project's GitHub using `git push`.

## Programmers
Changes or additions to code can cause merge conflicts if not handled correctly. You have a few additional steps!
1. If you're on `main`, please create a new branch by running `git checkout -b <FEATURE NAME>`. Please replace <FEATURE NAME> with a description of what you're adding. If you're not on `main`, feel free to skip this step.
2. Run `git push -u origin <FEATURE NAME>`. Ensure <FEATURE NAME> matches the name of your branch to avoid confusion. This will create or update a branch on GitHub.