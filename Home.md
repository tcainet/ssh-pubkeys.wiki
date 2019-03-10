Welcome to the ssh-pubkeys wiki! [Link](https://docs.google.com/document/d/13OuOUAvPu4IvgdBb5qY9-26vEi1GdSelh7mrEKAknRo/edit)

Summary of steps to enable ‘passwordless logins’ using SSH private/public RSA key pairs

drwx------  2 tca   tca     512 Dec 26 16:07 .ssh

tca@thegate:/home/tca>ls -lf ~/.ssh

total 32
* drwx------  2 tca  tca   512 Dec 26 16:07 .
* drwxr-xr-x  3 tca  tca   512 Dec 25 22:46 ..
* -rw-------  1 tca  tca  2496 Dec 26 13:11 authorized_keys
* -rw-------  1 tca  tca  1831 Dec 25 22:02 thegate-id_rsa
* -rw-r--r--  1 tca  tca   403 Dec 25 22:02 thegate-id_rsa.pub
* -rw-r--r--  1 tca  tca   176 Dec 26 13:19 known_hosts
* -rw-r--r--  1 tca  tca    35 Dec 26 15:36 config

#### - setting permissions - ####
* mkdir ~/.ssh
* cd ~/.ssh
* ssh-keygen -t rsa -b 4096 -N '' -C "example@mail.com" -f ~/.ssh/id_rsa
* chmod 700 ~/.ssh
* chmod 644 ~/.ssh/authorized_keys
* chmod 644 ~/.ssh/known_hosts
* chmod 644 ~/.ssh/config
* chmod 600 ~/.ssh/id_rsa
* chmod 644 ~/.ssh/id_rsa.pub

#### --------- end --------- ####
BSD restart sshd daemon: rcctl restart sshd
Linux systemd restart sshd: 
pi@sparrow:~ $ systemctl list-units --type=service | grep ssh
ssh.serviceloaded active running OpenBSD Secure Shell server  
sudo systemctl reload ssh.service 