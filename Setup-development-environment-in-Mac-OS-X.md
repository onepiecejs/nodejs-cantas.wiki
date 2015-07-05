# Prerequisites

You need to ensure following tools are installed in your system.

* Vagrant

  Download and install Vagrant from https://www.vagrantup.com/downloads.html

* VirtualBox

  Download and install VirtualBox from https://www.virtualbox.org/wiki/Downloads

# Get the code

* First, it's recommended to clone Cantas from the official repository https://github.com/onepiecejs/nodejs-cantas

* Then, clone your just forked repository to your local location.

# Launch development machine

Go to the root directory of nodejs-cantas, then issue command

```
vagrant up
```

Now, you have a break to have a cup of coffee to wait for the provisioning finishes.

# Begin to hack

Login to the development machine

```
vagrant ssh
```

then, go to `/project/src`. You have everything you need to hack on Cantas.

# Launch the server

```
vagrant ssh
cd /project/src
node app.js
```