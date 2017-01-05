## Installation and configuration

### 1.1. Set "Run command as a login shell"

Terminal -> Edit -> Profile preferences -> Commands -> Check "Run command as a login shell"

### 1.2. Update information about packages in reps

Open terminal and run:

`sudo apt update`

### 1.3. Install RMV according to [original instruction](https://rvm.io/rvm/install)

* Install gpg public key: 

`gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3`

* To show a progress bar when downloading RVM / Rubies:

`echo progress-bar >> ~/.curlrc`

* Install stable version of RVM:

`\curl -sSL https://get.rvm.io | bash -s stable`

* Restart terminal and check if RVM ok.

`rvm - v`

You should get something like that: `rvm 1.28.0 (latest) by Wayne E. Seguin <wayneeseguin@gmail.com>, Michal Papis <mpapis@gmail.com> [https://rvm.io/]`

RVM is installed, congrats!