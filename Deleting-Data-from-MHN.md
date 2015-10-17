Run the following from your MHN server.  This should clear out the attacks page and the dashboard.

## BEWARE: THE DATA IS NOT RECOVERABLE AFTER THIS.  USE WITH CAUTION

```
mongo mnemosyne
> db.sessions.remove({})
> db.metadata.remove({})
> db.counts.remove({})
> db.file.remove({})
> db.hpfeed.remove({})
> db.dork.remove({})
> db.url.remove({})
> db.metadata.remove({})
> db.daily_stats.remove({})
```