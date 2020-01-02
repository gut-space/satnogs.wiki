This page explains some implementation details of the web interface. For the architecture overview, see the final report.

Here are the major points.

1. there is a new public server set up at https://satnogs.klub.com.pl (we may pick a better domain, but this one will do for now)
2. You can log into that server using ssh to account satnogs. Or you can log in into PI and then use satnogs command there. Take a look at the .ssh keys. You can copy those keys to your dev machine. Be careful not to reveal the .pub key!
3. There is a Postgres database (db/user name: satnogs). The schema is very simple for now and has only 2 tables: satellites and observations. Right now only the observations is really used. The schema is defined in [tools/database-init.psql](https://gitlab.klub.com.pl:30000/astro/satnog-gdn/blob/master/tools/database-init.psql)
4. There is a tool called [submit-obs](https://gitlab.klub.com.pl:30000/astro/satnog-gdn/blob/master/tools/submit-obs.py). It is supposed to be called on PI to upload the results to the web-server, but you can use it anywhere to upload data, as long as you have ssh keys configured.
5. There is an example script in `captures/upload.sh`. It's an example that shows how to upload data. Make sure you run it from the top level directory:
```
$ bash captures/upload.sh
```


NOTE:
If you can't resolve satnogs.klub.com.pl (it takes couple hours before the DNS info propagates), you can add this line:

```
51.38.133.223 satnogs.klub.com.pl
```

to your /etc/hosts (Linux, mac) or c:\windows\hosts (windows) file.