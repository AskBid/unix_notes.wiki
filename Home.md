## Services

```
service --status-all
```

***

## disk space:
```
df -h
```

***

## How To Check if a Port is Free
this find a port by looking at the process name of cardano node, it is from gLiveVIew script
```
sudo netstat -tulnp | grep ssh
```
***
```
cardanoport=$(ps -ef | grep "[c]ardano-node.*.port" | awk -F 'port ' '{print $2}' | awk 'NR==1{print $1}') # example value: 6000
```
```
netstat -a -n -o | find "8080"
```
A list of processes using port 8080 are displayed.  

***

to inspect what's running on port 3000

```
sudo lsof -i -P -n | grep LISTEN
```

```bash
lsof -i :3000  
```
or
```bash
ps aux | grep 3000)
```

```bash
  COMMAND PID USER FD TYPE DEVICE SIZE/OFF NODE NAME 
  ruby 9639 matteo 28u IPv4 0x89939df84558ba7 0t0 TCP localhost:hbci (LISTEN) 
  ruby 9639 matteo 29u IPv6 0x89939dfa2ef1897 0t0 TCP localhost:hbci (LISTEN)
```

Kill the process running by doing kill -9 <PID_HERE>
```bash
kill -9 9639
```

```
pgrep command
```
Looks through the currently running bash processes on Linux and lists the process IDs (PID) on screen.
```
pidof command
``` 
Find the process ID of a running program on Linux or Unix-like system
```
ps command
```
Get information about the currently running Linux or Unix processes, including their process identification numbers (PIDs).

***
get all the commands used in the terminal.
```
$ history 0 | grep rails
```

***

suppress shell/terminal messages for command

To suppress STDOUT:
```
yourcommand  1>/dev/null 
```
To supress STDERR
```
yourcommand  2>/dev/null
```
Since bash 4 you can suppress both:
```
yourcommand &>/dev/null
```