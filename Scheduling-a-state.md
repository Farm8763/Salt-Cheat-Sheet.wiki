# Running a state on a minion (on a minion)
## On the minion
1. Edit `/etc/salt/minion.d/<pick-a-name>.conf`
2. Add:
```
schedule:                     #schedule command, don't change
  job1:                       #give it a name
    function: state.sls       #don't change this
    seconds: 10               #frequency
    args:
      - webserver             #state name on the Master
```

## On the master
1. Make sure that the state exists
2. Optionally, [setup a remote job cache](https://github.com/Farm8763/Salt-Cheat-Sheet/wiki/Remote-Master-Job-Cache-Using-Syslog)


# Running a state on a minion (from the master)
## Note: Need to confirm this works, might just be the minion scheduled task
## On the master
1. Edit `/etc/salt/master.d/<pick-a-name>.conf`
2. Add:
```
schedule:                     #schedule command, don't change
  job1:                       #give it a name
    function: state.sls       #don't change this
    seconds: 10               #frequency
    args:
      - webserver             #state name on the Master
```
3. Make sure that the state exists
4. Optionally, [setup a remote job cache](https://github.com/Farm8763/Salt-Cheat-Sheet/wiki/Remote-Master-Job-Cache-Using-Syslog)