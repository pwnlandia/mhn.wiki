This is a work in progress.

# nmemosyne database

This mongo database is populated by [ThreatStream's fork of mnemosyne](https://github.com/threatstream/mnemosyne).  Here are the collections it uses.

## counts

Precomputed summaries of counts over time ranges designed to speed up some aggregation queries.

## daily_stats

Daily summaries stats across various dimensions of the data.

## dork

Searches, file paths, and associated metadata collected from various honeypots, usually as it relates to web application honeypots.

## file

Files and associated metadata collected from various honeypots.

## hpfeed

The raw message sent back from a honeypot stored in whatever form it was sent in (usually JSON).

## metadata

Meta stored around IP addresses.  This is used as a pre-computed collection of observations around an attacker IP.  Mainly used for p0f data.

## session

A normalized 5-tuple like record that summaries a honeypot interaction.

## url

URLs and associated metadata collected from various honeypots.

# hpfeeds database

This database is used by the hpfeeds broker.  

## auth_key

This collection is populated as new hpfeeds users are added using this script: https://github.com/threatstream/hpfeeds/blob/master/broker/add_user.py.

Example record:

```
{
  "identifier": "dionaea-sensor-0001",
  "secret": "XXXXXX",
  "publish": [
    "mwbinary.dionaea.sensorunique",
    "dionaea.capture",
    "dionaea.capture.anon",
    "dionaea.caputres",
    "dionaea.connections",
    "dionaea.shellcodeprofiles",
    "dionaea.dcerpcrequests"
  ],
  "subscribe": []
}
```