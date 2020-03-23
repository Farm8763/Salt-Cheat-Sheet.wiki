Salt install on CentOS 7
* [https://repo.saltstack.com/#rhel](https://repo.saltstack.com/#rhel)

Start/Stop/Restart Minion
* `systemctl <command> salt-minion`

#Debug the minion (Can't have minion running at same time)
* `salt-minion -l debug`

#Debug the salt master (Can't have another master running at same time)
* `salt-master -l debug`

#Beacon directory options (on minion)
* `/etc/salt/beacons.d`
* `/etc/salt/minion.d`

#Develop branch http beacon
* https://docs.saltstack.com/en/develop/ref/beacons/all/salt.beacons.http_status.html

#Basic http query on a minion from master
* `salt '*' http.query https://example.com`

#Kill Salt Master process
* `pkill salt-master`

#Start Salt Master process
* `salt-master -d`

#Disable scheduled job
* `salt '*' schedule.disable_job job1`
