Sniff on a difference interface than eth0 for Snort and p0f

## For p0f

Add this:
```
sed -i 's/INTERFACE=eth0/INTERFACE=venet0/' /opt/p0f/p0f_wrapper.sh
```
Right before this line: 
```
supervisorctl update
```

## For Snort

Change this line in the deploy script:
```
INTERFACE=eth0
```
to this:
```
INTERFACE=venet0
```

Or edit this file: `/etc/supervisor/conf.d/snort.conf`and change `eth0` as needed.
