
Example bash script to run swatchdog as a daemon and watch JBOSS logs

<pre>
#!/bin/sh

JBOSS_LOG=/var/opt/jboss/standalone/log/server.log
PID_FILE=~/swatchdog-3.2.4/swatchdog_pid.txt
export PID_FILE
export JBOSS_LOG


if [ -f $PID_FILE ]; then
    echo 'killing process ' `cat $PID_FILE`
    kill -9 `cat $PID_FILE`
fi

~/swatchdog-3.2.4/swatchdog --tail-file=$JBOSS_LOG --daemon --pid-file $PID_FILE
</pre>