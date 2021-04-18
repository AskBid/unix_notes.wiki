[video](https://youtu.be/fYQBvjYQ63U)
```
  142  vim service-db-sync.sh
  143  chmod +x service-db-sync.sh 
  144  cd /etc/systemd/system
  145  sudo vim db-sync.service
  146  man systemd.service
  147  whereis man
  148  rpm -q man
  149  /usr/local/man systemd.service
  150  sudo vim db-sync.service
```

```
[Service]
ExecStart=/home/sergio/service-db-sync.sh
Restart=on-failure
RestartSec=5s
```