Problem:
Error message when installing/verifying package installation. Eg:
`salt-minion-01:`
`----------`
          `ID: vim`
    `Function: pkg.installed`
      `Result: False`
     `Comment: The following packages failed to install/update: vim`
     `Started: 00:17:35.274356`
    `Duration: 6570.761 ms`
     `Changes:`
              `----------`
              `vim-enhanced:`
                  `----------`
                  `new:`
                      `2:7.4.629-6.el7`
                  `old:`

`Summary for salt-minion-01`
`------------`
`Succeeded: 0 (changed=1)`
`Failed:    1`

Solution:
Yum installs the package, but the name doesn't exactly match the package in the code. In this example the code wants to install 'vim' and the package name is 'vim-enhanced'. Change the package name in the state to match the correct package name.

