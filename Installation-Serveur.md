# fil-rouge-aston

### VM's INFORMATIONS
hostname : fil-rouge-aston-5    \
ip : 51.254.227.51              \
user : ubuntu                   \
password : ###############

user : alex - password : ################        \
user : fred - password : ################        \
user : sof  - password : ################

### update apt
`sudo apt update`

### Install packages
`sudo apt install whois` #use for mkpasswd

### Add 3 new users with sudo

`sudo useradd -d /home/alex -s /bin/bash -G sudo -p $(mkpasswd -H md5 ################) -m alex`

`sudo useradd -d /home/fred -s /bin/bash -G sudo -p $(mkpasswd -H md5 ################) -m fred`

`sudo useradd -d /home/sof -s /bin/bash -G sudo -p $(mkpasswd -H md5 #################) -m sof`


### Python version test
`python3 --version`
--> Python 3.8.5

