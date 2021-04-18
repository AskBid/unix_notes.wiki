[video](https://youtu.be/fYQBvjYQ63U)

I have created a `vim ~/.bashrc` command to start cardano-db-sync:
```bash
startdbsync() {
        export PGPASSFILE=/home/sergio/cardano-db-sync/config/pgpass-mainnet
        cmd=(
                /home/sergio/cardano-db-sync/db-sync-node/bin/cardano-db-sync
                --config /home/sergio/cardano-db-sync/config/mainnet-config.yaml
                --socket-path /home/sergio/cardano-node/state-node-mainnet/node.socket
                --state-dir /home/sergio/cardano-db-sync/ledger-state/mainnet
                --schema-dir /home/sergio/cardano-db-sync/schema
        )
        ${cmd[*]}
}

```
`source ~/.bashrc` then created a script for the service `vim service-db-sync.sh`:
```bash
#!/bin/bash
startdbsync
```

then created a service file `vim /etc/systemd/system/db-sync.service`:
```bash
[Service]
ExecStart=/home/sergio/service-db-sync.sh
Restart=on-failure
RestartSec=5s
```
then we start/stop the service:
```bash
sudo systemctl start db-sync
sudo systemctl stop db-sync
```
to verify it is working and other info:
```bash
sudo systemctl status db-sync
```
we can see the output:
```
sudo journalctl -u db-sync -f
```
the `-f` flag is to tail the log in real time.



-----
```bash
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

