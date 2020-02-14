1. * Create Digital Ocean account
2. * Spin up two CentOS 7 basic machines ($5/month/each package)
3. * Pick Toronto DC (if you want)
* * In additional options select Private networking
4. * Install CentOS 7 PY3 salt-master on one, minion on the other (https://repo.saltstack.com/#rhel)
5. * Add the salt-master ip and hostname to /etc/hosts on the minion
6. * Edit the /etc/minion file on the minion
* * Set the master hostname
* * Set the id of the minion (eg. salt-minion-01)
7. * Start the minion `systemctl start salt-minion`
8. * Accept the minion on the salt master (salt-key -A)