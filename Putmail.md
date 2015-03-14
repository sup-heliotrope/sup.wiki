The sendmail line in `$XDG_CONFIG_HOME/sup/config.yaml` should be one of these:

```yaml
:sendmail: /usr/local/bin/putmail.py -t # direct sending
:sendmail: /usr/local/bin/putmail_enqueue.py -t # queue for later
```
