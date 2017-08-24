
Installing node.js
---

Install PPA for the [current version](https://nodejs.org/en/) (eg. 8.x), by adding the APT repository for Node.js Debian-based and the associated PGP key to the APT keychain:

```bash
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
```

Now install Node package

```bash
sudo apt-get install nodejs
```

Update NPM, which tends to be updated more frequently than Node:

```bash
sudo npm install npm@latest -g
```
