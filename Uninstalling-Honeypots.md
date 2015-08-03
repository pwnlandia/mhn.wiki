## Uninstalling Dionaea

```
if [[ `lsb_release -cs` == "trusty" ]] ; then apt-get remove -y dionaea-phibo; else apt-get remove -y dionaea ; fi
rm -rf /var/dionaea/wwwroot /var/dionaea/binaries /var/dionaea/log /etc/dionaea/dionaea.conf /etc/supervisor/conf.d/dionaea.conf
supervisorctl update
```

Others will be added as time permits
