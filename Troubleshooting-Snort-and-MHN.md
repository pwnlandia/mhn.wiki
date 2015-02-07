When troubleshooting snort, it is helpful to run these commands/

1. Output of this command (on the snort sensor): ```sudo supervisorctl status```

2. Contents of /var/log/snort.log  (on the snort sensor)
3. Contents of /opt/snort/etc/snort.conf  (on the snort sensor)
4. Output of this command (on the MHN Server):

```
    mongo hpfeeds
    > db.auth_key.find({'publish': ['snort.alerts']})
```
​5. Output of this command (on the MHN Server):

```
    mongo mnemosyne
    > db.session.find({'honeypot': 'snort'})
```