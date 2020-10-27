Difficulty: :star: :star: :star: :star:  (Intermediate-Advanced)
# Guide
## Installing Dependencies
1. Download the Xcode command line tools by either:
Going to Xcode->Preferences->Downloads
or...
Run ```xcode-select --install``` in the terminal app. 
2. Download NVM. Before you do that, go open up Terminal. You can spotlight search Terminal and click enter. (Spotlight search is the :mag: icon at the top).
3. Once you go into the terminal app, type in the following to install NVM:```curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash```
or ```wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash```
4. Run ` export NVM_DIR="$HOME/.nvm"`
5. Run ` [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" `
6. Run ` [ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"`
7. Download Node and NPM using NVM. It's simple, run the following command in your terminal: ```nvm install 8.15.1```
8. Set your default Node to version 8. You won't have to manually type ```nvm use 8.15.1``` every time. Run the following command: ```nvm alias default 8.15.1```
9. Update NPM. 
10. Run: ```npm install -g npm@6.4.1```
## Setting Up Git
1.  Create an account on [GitHub](http://GitHub.com). (You can skip this step if you already have an account)
2. Download Git here: https://sourceforge.net/projects/git-osx-installer/files/git-2.21.0-intel-universal-mavericks.dmg/download?use_mirror=autoselect
3. After downloading Git, set your username: ```git config --global user.name "username"```
4. Confirm it using: ```git config --global user.name```
5. Configure your email address: ```git config --global user.email "email@example.com"```
6. Confirm your email: ```git config --global user.email```
## Downloading Repository and Running the Site
1. Clone CodeCombat Premium: ```git clone https://github.com/chaboi45/codecombat-premium```
2. After cloning, (It takes a while), type in: ```cd codecombat-premium```
3. Then run: ```npm install```
Note: ```npm install``` might take a few minutes so be patient.
4. To run your server, type: ```cd codecombat-premium```
5. Then: ```npm run proxy```
(Optional) Create a new terminal window(Don't close current one) and type in
```cd codecombat-premium```
then 
```npm run webpack -- --watch```

Go to [localhost:3000](http://localhost:3000) and see your very own environment in action!