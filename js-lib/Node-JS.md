WORK IN PROGRESS

Number of options to use NodeJS...
 
https://stackoverflow.com/questions/33870520/npm-install-cannot-find-module-semver

```sh
$ curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
$ sudo apt-get install -y nodejs
$ sudo apt-get install gcc g++ make
$ curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/yarnkey.gpg >/dev/null
$ echo "deb [signed-by=/usr/share/keyrings/yarnkey.gpg] https://dl.yarnpkg.com/debian stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
$ sudo apt-get update && sudo apt-get install yarn
```

```sh
$ npm -l                # display usage info for all commands
$ npm install package   # also use: add, i, etc
$ npm version
$ npm uninstall package
$ npm update package
$ npm ls                # list all installed packages
$ npm outdated          # check for outdated packages
```

puppeteer freaking sucks, so use playwrite.
https://www.checklyhq.com/learn/headless/basics-local-setup/
