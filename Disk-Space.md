to see how much space you have left on your drives:
```
df -h
```
the -h flag is to get GB rather than bytes

installing this app was essential for you to understand where all the space was gone when you had a problem on the server running the db-sync app
```
sudo apt install ncdu
ncdu
```
run `ncdu` from the root directory `/` to see all hard drive.