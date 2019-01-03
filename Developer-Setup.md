## How to set up your dev environment

_This is a comprehensive list of steps needed to setup your development environment to run a local version of Aptitude's website. Since we are using Angular JS, there are some special instructions for installing the Angular CLI (Command Line Interface) so we can run the app. If anything is missing or out of date, feel free to submit an issue tagging me as the assignee._

---

1. Make sure you have git installed. Run this command:

        git --version

    If you get a message saying that the 'git' command is not recognized then use these steps
    to install Git. 

STEPS NEEDED ON HOW TO INSTALL GIT.

---

2. Make sure you have node.js installed. Run this command: 

        node -v

    If your version of node.js is less than 6.09 of if you get a message saying that the 'node' command is not recognized then use these steps
    to install node.js: 

    Run apt-get update:

        sudo apt-get update

    Note: For MAC users:

        brew update

    Install build-essentials:

        sudo apt-get install build-essential libssl-dev

    Download the nvm installation script from the project's GitHub page:

        curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | sh

    This will download the script and execute it. It will install into a subdirectory of your home directory at 
    ~/.nvm. It also adds the essential lines to your ~/.profile file to use the file with bash.

    _I tried using apt-get commands for this but later on found out that the most current version of node I was
    retrieving was 4.3 and the angular cli needs node 6.9 or higher to install correctly so I used a more robust
    aproach of installation._

    Update your current session:

        source ~/.profile

    List available Node.js versions.

    Now that nvm is installed, you can install isolated Node.js versions:

        nvm ls-remote
        . . .
        v6.7.0
        v6.8.0
        v6.8.1
        v6.9.0
        v6.9.1
        v7.0.0
        v7.1.0

    Install the version of Node.js that you want to use.

    In this example, the newest version is v7.1.0. If you wanted to install V7.1.0 you can do so by using the 
    nvm install command. If there is a newer version available, use that version.

        nvm install (latest version from previous output)

    After the command runs, your desired version of Node.js will be installed.

---

3. Install Angular JS Command Line Interface (CLI)

    Check if you have Angular CLI already installed:

        ng -v
    
    If you get message saying the command 'ng' is not recognized do the following:

        npm install -g @angular/cli

---

4. Clone the aptitude-pt repository, branch, and test locally!!!

    Clone the master branch: 

        git clone https://github.com/DevanBarger33/aptitude-pt.git

    Create a branch (branch name should be the issue number and issue title): 

        git checkout -b [branch name]

    Push new branch to GitHub: 

        git push origin [branch name]

    Test the app locally: (host location: localhost:4200

        ng serve

    **If you are using Cloud 9** for development then you need to run this command instead of ng serve: 

        ng serve -host 0.0.0.0 --disableHostCheck

    




