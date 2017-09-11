# Development Environment Instructions


---

1. Make sure you have git installed. Run this command:

        git --version

    If you get a message saying that the 'git' command is not recognized then use these steps
    to install Git. 

---

2. Make sure you have node.js installed. Run this command: 

        node -v

    If your version of node.js is less than 6.09 of if you get a message saying that the 'node' command is not recognized then use these steps
    to install node.js: 

    Run apt-get update:

        sudo apt-get update

    Install build-essentials:

        sudo apt-get install build-essential libssl-dev

    Download the nvm installation script from the project's GitHub page:

        curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | sh

    This will download the script and execute it. It will install into a subdirectory of your home directory at 
    ~/.nvm. It also adds the essential lines to your ~/.profile file to use the file with bash.

    _I tried using apt-get commands for this but later on found out that the most current version of node I was
    retrieving was 4.3 and the angular cli needs node 6.9 or higher to install correctly so I used a more robust
    aproach of installation._
