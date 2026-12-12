# Website Repository (`acu-mri.us`)

Welcome to our website repository! This project hosts our live website at **[https://acu-mri.us](https://acu-mri.us)**.

---

## What You Need

1. **A GitHub Account:** Make sure you have been added as a collaborator to this repository.
2. **An IDE:** Make sure you have an application for programming installed on your computer. [VS Code](https://code.visualstudio.com/download) is a good option.
3. **Git Command Line Tool:** Download and install [Git](https://git-scm.com/). It lets you clone, push, and pull a GitHub repo from your computer's terminal.

---

## 1: Cloning the Repo (One-Time Setup)

Cloning simply means downloading a working copy of the website onto your computer.

1. Open an empty VS Code window on your computer, or any IDE you have.
2. Open a new terminal - you can navigate to that through the **Terminal** top bar.
3. Run this command: `mkdir Conrad && cd Conrad` this creates a folder and enters it. (or just run `cd folder_name` into an existing folder)
4. Run this command: `git clone https://github.com/legenddw/acu-mri-website.git` it clones the repo.
5. In VS Code, open the folder Git has created - the project's location should be something like `Conrad/acu-mri-website`

---

## 2: Pulling Latest Changes (Do This Every Time Before Editing)

Before making any edits, always download the newest version of the website so you don't accidentally overwrite existing work.

1. In VS Code terminal, run `git status`, it checks if you're on the `main` branch and whether you have any unsaved conflicting edits.
2. Run `git pull origin main `.
3. If there's any error, send the error message to AI.

---

## 3: Making Edits

Preferably, we would preview AI's code locally before pushing it to our repo. You can ask AI to generate complete files first, then go into the details for each webpage. Simply drag the AI's files into the project in VS Code or paste in code directly. 
You can preview the webpage by clicking the "Open in integrated browser" button that looks like a globe. It should be somewhere near the top bar. 

---

## 4: Pushing Changes to the Live Website

Once your local preview looks good, push your changes back to GitHub.

Run the following code
```
git add .
git commit -m "BRIEF MESSAGE DESCRIBING YOUR EDITS, don't forget the brackets around this message"
git push
```
Your changes should be up-to-date in 1-2 minutes. If not, clear your browser cache.

---

## Important (Please Read!)

* **NEVER delete or rename the `CNAME` file:** There is a file named `CNAME` in the main folder containing `acu-mri.us`. Deleting it will disconnect the domain.
* **Keep `index.html` in the root folder:** Do not move or rename `index.html`—it is the main homepage file browsers look for.
