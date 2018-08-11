# Getting Started

### Requirements
Humble Chameleon was written on, and designed specifically for Kali Linux. The installation scripts may work on other Linux distributions but no guarantees. Best to just set up a Kali server.


### Clone the Repository

Create a tools directory or navigate to wherever you'd like to install Humble Chameleon:
```
mkdir tools
cd tools
```

Clone the repository from GitHub and navigate to the project's root directory:
```
git clone https://github.com/claissg/humble_chameleon.git
cd humble_chameleon/
```

### Installation
You're going to need everything up-to-date on Kali. There is a script in the project the automates this process for you. It needs to be run as root:
```
cd setup/
sudo su
./update_kali.sh
```
Accept the default actions for any prompts that pop up. Once everything is up-to-date, you can run the 'setup' script in order to install Node.js, NPM, Certbot, and use NPM to install Node dependencies. This script should not be run as root:
```
exit #to get out of root context for the next command
./setup.sh
```

Once this script is complete, you can start the Node server to ensure everything installed correctly:
```
cd .. #go back to project root
node index.js
```
You should see the Humble Chameleon logo and a message about being connected to the database. To stop the server, you can hit CTRL-C.

### Modify Configs
The 'setup' script will create a default 'admin_config.json' and 'config.json' file in the project root folder. The admin config is used to define a special admin cookie that will allow you to use the admin interfaces of the tool. It also allows you to set a special url that can be used to set this cookie on devices. Think of this as a password that gives you access to the tool. Change the defaults to something long and secure!

The config.json file is used to define the behavior of each of our phishing domains. For now, manually change 'phishing_domain.com' to your first phishing domain and pick a couple random legitimate domains for 'target1.com' and 'target2.com'. This will ensure that you won't get errors when trying to set up your admin cookie and access your admin interfaces.

Check out the next Wiki page on how to set up domains and access the admin interfaces