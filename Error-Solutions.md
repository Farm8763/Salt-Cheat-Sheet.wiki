###  Problem
Error message when installing/verifying package installation. Eg. Using the state example (https://docs.saltstack.com/en/latest/topics/tutorials/states_pt1.html) to install vim.
```
salt-minion-01:
----------
          ID: vim
    Function: pkg.installed
      Result: False
     Comment: The following packages failed to install/update: vim
     Started: 00:17:35.274356
    Duration: 6570.761 ms
     Changes:
              ----------
              vim-enhanced:
                  ----------
                  new:
                      2:7.4.629-6.el7
                  old:

Summary for salt-minion-01
------------
Succeeded: 0 (changed=1)
Failed:    1
```


### Solution
Yum installs the package, but the name doesn't exactly match the package in the code. In this example the code wants to install 'vim' and the package name is 'vim-enhanced'. Change the package name in the state to match the correct package name.
```
salt-minion-01:
----------
          ID: vim-enhanced
    Function: pkg.installed
      Result: True
     Comment: All specified packages are already installed
     Started: 00:19:37.328467
    Duration: 1147.633 ms
     Changes:

Summary for salt-minion-01
------------
Succeeded: 1
Failed:    0
```

### Problem
Can't find the top.sls state file on the master after running `salt '*' state.apply`. 
```
salt-minion-01:
----------
          ID: states
    Function: no.None
      Result: False
     Comment: No Top file or master_tops data matches found. Please see master log for details.
     Changes:

Summary for salt-minion-01
------------
Succeeded: 0
Failed:    1
```

### Solution
It could be that you didn't restart the salt master service after editing the `/etc/salt/master` file, or in my case I made a typo in my top.sls file so I guess it couldn't be parsed.