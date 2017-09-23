You can give `hcitool` capabilities by installing and using the libcap library/commands.

Install `libcap2-bin` on debian-based systems or libcap for Fedora then run:

```ShellSession
$ sudo setcap 'cap_net_raw,cap_net_admin+eip' `which hcitool`
```