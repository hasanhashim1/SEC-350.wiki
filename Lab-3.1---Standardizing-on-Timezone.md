# Linux
It was fun playing around with timing in the Linux log. It's important to understanding how time work so you know the timestamps of the log when you have to investigate. to change the time I went to the /etc/rsyslog.conf to comment out one of the lines in there. The line you have to comment out is:
1. $ActionFileDefaultTemplate RSYSLOG_TraditionFileFormat
To comment on the line I used # before the line.
1. Don't forget to restart the service by using the following command: sudo systemctl restart rsyslog
1. TO test it I used the following commands:
* logger -t test whattimeisit
* sudo cat /var/log/syslog | grep whattimeisit
That is it, now it should work!