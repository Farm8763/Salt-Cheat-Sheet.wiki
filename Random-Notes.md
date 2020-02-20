# Remote Master job cache using syslog
Seems like for the [syslog returner](https://github.com/saltstack/salt/blob/master/salt/returners/syslog_return.py) they use [python syslog](https://docs.python.org/3.3/library/syslog.html) which doesn't seem to support remote syslogging. Options: Roll my own, forward master local syslog to syslog server

So, after some investigation you can't currently use `master_job_cache: syslog` due to required methods for a master job returner not being implemented. This guy tried to use it [Salt Issue](https://github.com/saltstack/salt/issues/37781) , but it looks like they never implemented.

# Custom returner experiment
Created a 'csyslog' module in `/srv/salt/_returners/csyslog.py` that is basically the syslog returner.
In the master config add/uncomment:
```
module_dirs:
  - /srv/salt/
```
```
master_job_cache: csyslog
```