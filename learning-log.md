## Day-1 ##
# VSCODE installation
Go to code.visualstudio.com and download the installer.
Run it. On the "Select Additional Tasks" screen, tick "Add to PATH" and "Add 'Open with Code' action" for files and folders.

# Node.js installation
Run the cmd from Cmdprompt to install NodeJS LTS version

winget install OpenJS.NodeJS.LTS

Then check in cmd prompt for the installed version of node & npm

node -v
npm -v

# Install Git

Go to git-scm.com - download 64-bit installer for windows.
Uncheck the checkbox at the bottom - Only show new options
Then click NEXT,   

    1.Choosing the default editor used by Git: pick Visual Studio Code from the dropdown. If it isn't listed, VS Code isn't installed yet, so install it first (from code.visualstudio.com, ticking "Add to PATH" and "Open with Code") and then restart the Git installer.  

    2.Adjusting the name of the initial branch: choose "Override the default branch name for new repositories" and type main.
    Keep the defaults on every other screen and click Install, then Finish.

Run the command and check the version
git --version

Run below commands with your name and email.
git config --global user.name "Mahendiren"
git config --global user.email "goodmahenb4u@gmail.com"

Then run below command
git config --list

# GitHub account and repository

**Create account:**
Go to github.com and click Sign up
Pick a proffesional user name, chosen as Mahendiren-QA-SDET

**Create repo:**
Click the + icon (top right), then New repository.
Fill in:
    Repository name: qa-automation-journey
    Description: "My journey from manual QA to automation with Playwright"
    Public (so you can show it to recruiters later)
    Tick "Add a README file"
    .gitignore: choose Node

Click Create repository.

Four commands: clone, add, commit, push


## Day 2 ##

- Learned the HTML5 skeleton (doctype, html, head, body)
- Learned semantic tags: header, nav, main, section, article, aside, footer
- Built day2-structure.html (learning portal page)
- Used Chrome DevTools to inspect elements and roles

## Day 3 ##

Forms

'for' attribute value in the label used the 'name' attribute value from the corresponding input box.

Form-Validation manual testing test cases:

1. Click Register with everything empty. Which field does the browser complain about first?
2. Type ab in Full name. What message appears?
3. Type abc in Email, then abc@x, then abc@x.com. Which ones are accepted?
4. Type a 7-character password, then 8.
5. Try ages 17, 18, 60 and 61 in the Age field.
6. Click the label text "Online", "Email" and "I accept the terms". Does the control respond? That proves the label link works.
7. Click the radio buttons. Can you select both Online and Classroom? What about both checkboxes?
8. Click Clear. What gets reset?

- Learned form structure: form, label, input types, select, textarea, fieldset
- Learned validation attributes: required, minlength, maxlength, min, max, pattern
- Built day3-forms.html (registration form) and tested it manually
- Wrote test case ideas for a feedback form