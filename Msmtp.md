See an example with [msmtp](http://msmtp.sourceforge.org) in a complete setup in
[[Complete gmail configuration#Configuring-msmtp]].

## msmtpq
Using plain msmtp has one drawback: sup waits for msmtp to complete sending the mail
before returning to work.

msmtpq is a set of bash scripts supplied with the source code of msmtp implementing a mail send queue.

They come in two flavours, the original [msmtpqueue](http://sourceforge.net/p/msmtp/code/ci/master/tree/scripts/msmtpqueue/README) by Martin Lambers and [msmtpq](http://sourceforge.net/p/msmtp/code/ci/master/tree/scripts/msmtpq/README.msmtpq) by Chris Gianniotis I am using here.

After putting msmtpq and msmtp-queue in a directory on your path and making them executable (chmod +x)
change the sendmail lines in your config.yaml to
```yaml
file: $XDG_CONFIG_HOME/sup/config.yaml
  :sendmail: msmtpq --account=account_name -t
```
and msmtpq will queue the mail for you.

To flush the queue to your provider, invoke `msmtp-queue -r` by your favorite tools like cron, at, in your start scripts, .bashrc...

I'm using it with [incron](http://incron.sourceforge.net) and a short wrapper script:
```sh
file: incrontab
/home/me/.msmtp.queue IN_CLOSE_WRITE /path/to/msmtp_wrapper.sh $@/$#
```

```sh
file: msmtpq_wrapper.sh
#!/bin/bash
# wrapper around msmtp-queue -r for use with incron.
# otherwise first call to msmtpq fails due to missing *.msmtp file,
# second call fails due to still existing lock file of first call

ls ${1%msmtp}mail 2>&1 > /dev/null && /home/ruthard/bin/msmtp-queue -r
```

## See also

* [[Securely Store Password]] - never store password clear text.
* [Archlinux's wiki page for msmtp](https://wiki.archlinux.org/index.php/Msmtp)
