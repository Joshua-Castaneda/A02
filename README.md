# A02

Name: Joshua Castaneda  
Course:  IS117-005

Part 1 — How to Use WebStorm with Git (Windows)
Step 1: Install WebStorm

- Go to https://www.jetbrains.com/webstorm/download/
- Download the Windows version and run the installer.
- After it finishes, open WebStorm from the Start Menu.

Step 2: Install Git

- Go to https://git-scm.com/download/win
- Download the Windows Git installer.
- During setup, keep the default options.
- After it installs, open Command Prompt and type:
- git --version
- If it shows a version number, Git is installed.

Step 3: Set Up Git

In Command Prompt, type:

- git config --global user.name "Your Name"
- git config --global user.email "your_email@example.com"

Step 4: Connect Git to WebStorm

- Open WebStorm.
- Go to File -> Settings -> Version Control -> Git.
- Set the path to: C:\Program Files\Git\bin\git.exe
- Click Test to check it works.

Step 5: Start a Project

- Create or open a folder in WebStorm.
- Go to VCS -> Enable Version Control Integration -> Git.


Part 2 — Using Git and GitHub
Step 1: Make a Repository on GitHub

- Log into https://github.com
- Click New Repository.
- Name it A02 (capital A).
- Click Create Repository.

Step 2: Clone the Repository

- On GitHub, click the green Code button and copy the HTTPS link.
- Open Command Prompt, then type:
- cd Desktop
- git clone https://github.com/your-username/A02.git
- cd A02

Step 3: Make Changes and Push

- Open the A02 folder in WebStorm.
- Edit or add files.

In Command Prompt:

- git add .
- git commit -m "Added my first changes"
- git push origin main


Step 4: Update Your Work

= To download changes from GitHub:
= git pull


Part 3 — Submission

- Make sure your repo is named A02.
- README should have your name, course, tutorial, glossary, and references.
- Copy the GitHub link and submit it on Canvas.


Part 4 — Glossary

- Branch — A line of development separate from the main project.
- Clone — A copy of a GitHub Repository on your computer.
- Commit — A saved change with a message.
- Fetch — Downloads changes from GitHub but doesn’t apply them.
- GIT — A program that tracks changes in code.
- Github — A website that hosts Git repositories.
- Merge — Combines two branches into one.
- Merge Conflict — Happens when two people change the same part of a file.
- Push — Uploads your commits to GitHub.
- Pull — Downloads and applies changes from GitHub.
- Remote — The version of your repo stored online (like on GitHub).
- Repository — A project folder tracked by Git.


References

- Git for Windows: https://git-scm.com/download/win
- GitHub Docs: https://docs.github.com
- Pro Git Book: https://git-scm.com/book/en/v2
- WebStorm Download: https://www.jetbrains.com/webstorm/download/
- PowerPoints from class
  
