# auto_backup_gitlab


set PATH in crontab env according to below:
```
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:$HOME/minio-binaries/
```

- example crontab task:
```
5 4 * * * /root/backup_bot.sh
```