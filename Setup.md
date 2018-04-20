# Intro

I wanted to list all of the steps required to configure the development environment required for this course.  At this moment (through Section 2) I found these resources are needed:

# Need to install
* Metamask browser plugin
* node.js
  * web3 (need to install python v2 beforehand)
  * mocha
  * ganache-cli
  * truffle
* Code editor, like Atom, or VS Code

# Have to create accounts
* Infura.io

# Step-by-step for Digital Ocean
New development platform on digital ocean should make it easier to install all the packages

Instructions for the first-time setup are:
* Log into the dev computer via ssh
* Clone the repository using `git clone https://github.com/shkeletor/EthereumCourse.git`
* Change to your desired folder, and remove old node items if needed
* initialize the package by using `npm init`
* install packages using `npm install --save mocha ganache-cli solc web3`
* test installation by `npm run test`
* success!

# Other websites need to use
* https://rinkeby.etherscan.io/
* http://www.rinkeby-faucet.com/
* http://remix.ethereum.org/

# Problems encountered
* If have python3, but not python2, web3 will fail to install, with error message about python version.  Solution, install python2 from anaconda on top of python3.
* npm sometimes fails to install, with error message mentioning priviledge level.  Solution: use "sudo npm install ..." to run as root.