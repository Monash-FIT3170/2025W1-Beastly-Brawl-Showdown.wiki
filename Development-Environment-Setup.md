# Overview
Development work was carried out on WSL (Windows Subsystem for Linux), utilizing the default virtual machine, Ubuntu. NVM (Node Version Manager) was employed to address Node.js installation issues. Additionally, VSCode was recommended as the preferred editor, although this choice is left to user preference.

# Setup Instructions
## WSL
Note: skip if on a Linux/iOS system
### Install WSL
Run the following in PowerShell, the default should be Ubuntu (https://learn.microsoft.com/en-us/windows/wsl/install)
```powershell
wsl --install
```

### Verify Install
Now you should be prompted to create your user details (https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
Then exit the VM with:
```sh
exit
```

In a new PowerShell terminal check that WSL is running the right version and selecting the correct VM(https://learn.microsoft.com/en-us/windows/wsl/install#check-which-version-of-wsl-you-are-running):
```powershell
> wsl -l -v
```

``` powershell
  NAME      STATE           VERSION
* Ubuntu    Running         2
```

### Update Ubuntu
Now enter the VM:
```powershell
wsl ~
```
```sh
sudo apt update && sudo apt upgrade
```
## JS Environment
See: https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-wsl#install-nvm-nodejs-and-npm
### Install NVM (Node Version Manager)
When in WSL download (https://github.com/nvm-sh/nvm?tab=readme-ov-file#install--update-script)
```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash
```
Exit the shell now
```sh
exit
```
Now check that it installed correctly (https://github.com/nvm-sh/nvm?tab=readme-ov-file#verify-installation)
```sh
command -v nvm
```

### Install NPM
Get the stable LTS (22.14.0 as of 23/02/2025)
```sh
nvm install --lts
```
## Meteor
Install Meteor
```sh
npx meteor
```

> If the above doesn't work:
```sh
curl https://install.meteor.com/ | sh
```
# Quick Resources
- Basic Commands: https://learn.microsoft.com/en-us/windows/wsl/basic-commands
- Forgot Your Password? https://learn.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-username-and-password
- Open VSCode in WSL `code .`