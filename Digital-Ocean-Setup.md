* Create Digital Ocean account
* Spin up two CentOS 7 basic machines ($5/month/each package)
* * Pick Toronto DC (if you want)
* * In additional options select Private networking
* Install CentOS 7 PY3 salt-master on one, minion on the other (https://repo.saltstack.com/#rhel)
* Add the salt-master ip and hostname to /etc/hosts on the minion
* Edit the /etc/minion file on the minion
* * Set the master hostname
* * Set the id of the minion (eg. salt-minion-01)
* Start the minion `systemctl start salt-minion`
* Accept the minion on the salt master (salt-key -A)