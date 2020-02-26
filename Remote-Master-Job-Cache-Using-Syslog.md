Seems like for the [syslog returner](https://github.com/saltstack/salt/blob/master/salt/returners/syslog_return.py) they use [python syslog](https://docs.python.org/3.3/library/syslog.html) which doesn't seem to support remote syslogging. Options: Roll my own, forward master local syslog to syslog server

So, after some investigation you can't currently use `master_job_cache: syslog` due to required methods for a master job returner not being implemented. This guy tried to use it [Salt Issue](https://github.com/saltstack/salt/issues/37781) , but it looks like they never implemented.

# Custom returner experiment
Enable custom returners, in the `/etc/salt/master` config add/uncomment:
```
module_dirs:
  - /srv/salt/
```
## Local syslog on the Salt Master
Created a 'csyslog' module in `/srv/salt/_returners/csyslog.py` that is basically the syslog returner.
In the master config add/uncomment:
```
master_job_cache: csyslog
```

Sample output on the masters `/var/log/messages`:
```
Feb 21 00:28:54 centos-s-1vcpu-1gb-tor1-01 /salt-master: {"cmd": "_return", "id": "salt-minion-01", "success": false, 
"return": {"pkg_|-vim_|-vim_|-installed": {"name": "vim", "changes": {}, "result": false, "comment": "The following 
packages failed to install/update: vim", "__sls__": "webserver", "__run_num__": 0, "start_time": "00:28:49.590386", 
"duration": 5362.076, "__id__": "vim"}}, "retcode": 2, "jid": "20200221002836868323", "fun": "state.apply", "fun_args": 
[], "out": "highstate", "_stamp": "2020-02-21T00:28:54.969268"}
```

## Remote syslog from the Master
Created a 'logging' module in `/srv/salt/_returners/logging.py` that is basically the syslog returner but with the logging python library for remote syslog. Needs a bit of work, hardcoded IP for example.

```
master_job_cache: logging
```
Sample output from the remote syslog server `/var/log/messages`:
```
Feb 21 03:37:26 2020-02-21 03: 37:26,656 [Salt-Master   :183 ][CRITICAL][28276] {"cmd": "_return", "id": "salt-minion-01",
 "success": false, "return": {"pkg_|-vim_|-vim_|-installed": {"name": "vim", "changes": {}, "result": false,"comment": 
"The following packages failed to install/update: vim", "__sls__": "webserver", "__run_num__": 0, "start_time": 
"03:37:21.564331", "duration": 5075.743, "__id__": "vim"}}, "retcode": 2, "jid": "20200221033709933998", 
"fun":"state.apply", "fun_args": [], "out": "highstate", "_stamp": "2020-02-21T03:37:26.655055"}
```