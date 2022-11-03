Misc information for SSC Administrators.

Load Admin Tools:
```
source "${SF_BASEDIR:-/sf}/sfbin/funcs_admin.sh"
```

Quick Traffic Rate check:
```
iftop -BnN -f "not host ${SSH_CONNECTION%% *}" # then press 's' and 't'
```

Check CGROUP stats:
```
systemd-cgtop
```
